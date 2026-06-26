# BE: HELOC LOS — E-Sign Tab API

**Spec reference:** `products/heloc/journeys/los/08-esign.md`
**Client:** MidWest America FCU
**Engineering Group:** Backend

---

## User Story

As the HELOC LOS backend, I want to expose all E-Sign tab API endpoints — document directory, membership interlock check, envelope creation, DocuSign dispatch, webhook status sync, resend, void, and delete — so that the e-sign pipeline enforces compliance gates and the Active Envelope Ledger reflects live DocuSign state.

---

## Business Context

- **Current pain:** No HELOC LOS e-sign or envelope management API exists in the Algebrik platform for MWAFCU.
- **Post-implementation state:** Backend serves the document directory filtered by application flags, enforces the membership interlock gate, creates and persists envelope records, dispatches envelopes to DocuSign, auto-updates envelope status via DocuSign webhooks, calculates ROR dates on completion, and enforces signing method restrictions for notarized documents.
- **E-sign vendor:** DocuSign (confirmed for MWAFCU).
- **Scope IN:** All 7 endpoints in `08-esign.md` including the DocuSign webhook receiver, membership interlock enforcement, Mortgage/DOT signing method gate, ROR calculation on completion.
- **Scope OUT:** Document PDF generation engine, underwriting decision, any other LOS tab.
- **Impact:** All MWAFCU HELOC applications.

---

## Acceptance Criteria

**AC1: Document directory — GET /api/v1/esign/directory-list?id={applicationId}**

Response:
```json
{
  "hasCoApplicant": "boolean",
  "documents": [
    {
      "documentId": "string",
      "name": "string",
      "mandatory": "boolean",
      "signer": "Primary | Co-Applicant | Both",
      "requiresNotarization": "boolean",
      "condition": "always | debt-protection | guarantor | co-applicant"
    }
  ]
}
```

Returns 4 mandatory documents always. Conditionally includes:
- `Debt Protection Agreement` only if application record has debtProtection = true (OI-5)
- `Guarantee Agreement` only if application record has guarantor = true
- `Notice to Cosigner` only if hasCoApplicant = true
- `hasCoApplicant` drives Signer column visibility on FE

**AC2: Membership interlock check — GET /api/v1/esign/check-membership-status?id={applicationId}**

Response:
```json
{
  "membershipDocsSigned": "boolean",
  "unsignedDocuments": ["string"]
}
```

Queries Membership tab document status. `membershipDocsSigned = false` when any membership document status ≠ "Signed". Used by FE on drawer open and polled on update.

**AC3: Create envelope — POST /api/v1/esign/create-envelope-package**

Request:
```json
{
  "applicationId": "string",
  "envelopeName": "string",
  "signingMethod": "E-Sign | In-Branch | RON",
  "documents": ["documentId"],
  "expiresAt": "ISO 8601"
}
```

Response (success):
```json
{
  "envelopeId": "string",
  "envelopeName": "string",
  "status": "Ready to Send",
  "createdAt": "ISO 8601",
  "expiresAt": "ISO 8601",
  "documents": [{ "documentId": "string", "name": "string", "pdfUrl": "string" }]
}
```

Server-side validation:
1. `membershipDocsSigned` must be true — 400: `"Membership documents must be signed before loan documents can be generated. Please complete membership e-signing first."`
2. `envelopeName` must be non-empty — 400: `"Validation Error: Envelope/Package name identifier cannot be left blank."`
3. At least one documentId must be present — 400
4. If documents list includes Mortgage/Deed of Trust AND signingMethod = "E-Sign" — 400: `"E-Sign is not available for documents requiring notarization. Please select In-Branch or Remote Online Notarization."`

On pass: envelope record persisted with status = "Ready to Send". PDF URLs generated for each document.

**AC4: Dispatch to DocuSign — POST /api/v1/esign/dispatch-vendor-package**

Request: `{ "envelopeId": "string" }`

Response (success):
```json
{
  "envelopeId": "string",
  "docuSignEnvelopeId": "string",
  "sentAt": "ISO 8601"
}
```

Only valid when envelope status = "Ready to Send" — rejects otherwise. Transmits document PDFs to DocuSign. On DocuSign acceptance: persists docuSignEnvelopeId and sentAt. Status transitions to "Sent" via DocuSign webhook (AC6) — not synchronously here. On DocuSign timeout or failure: 502 error returned.

**AC5: Resend signing request — POST /api/v1/esign/resend-envelope**

Request: `{ "envelopeId": "string" }`

Only valid when envelope status = "Sent" or "Partially Signed". Calls DocuSign resend API for the existing docuSignEnvelopeId. Does not create a new envelope. Returns success confirmation.

**AC6: DocuSign webhook receiver — POST /api/v1/esign/webhook**

Receives DocuSign Connect event payloads. Processes the following event types:

| DocuSign Event | Action |
|----------------|--------|
| `envelope-sent` | Update envelope status → "Sent" |
| `recipient-signed` | If not all signers complete → status → "Partially Signed" |
| `envelope-completed` | Status → "Completed"; auto-stamp rorStartDate = event timestamp; calculate rorExpiresAt = rorStartDate + 3 business days (Saturday counts; Sunday and federal holidays do not count — Reg Z §1026.23) |
| `envelope-voided` | Status → "Voided" (sync if voided from DocuSign portal) |

Webhook endpoint must be idempotent — duplicate events must not cause duplicate state transitions.

**AC7: ROR calculation on completion**

Triggered by DocuSign envelope-completed event (AC6):
- `rorStartDate` = event timestamp (ISO 8601, date portion)
- `rorExpiresAt` = rorStartDate + 3 business days
  - Saturday counts as a business day (Reg Z §1026.23)
  - Sunday and US federal public holidays do NOT count
- Persisted against envelopeId
- `safeToFund` = true when today's date > rorExpiresAt; false otherwise

**AC8: Void envelope**

When LO confirms void action on FE:
- PATCH /api/v1/esign/void-envelope `{ "envelopeId": "string" }`
- Calls DocuSign void API for the docuSignEnvelopeId
- On success: status → "Voided"
- Only valid when status ≠ "Voided" or "Completed"

**AC9: Delete envelope — DELETE /api/v1/esign/purge-envelope?envelopeId={id}**

Only valid when status = "Ready to Send" or "Voided". Purges envelope record from the ledger. Returns 400 if status is "Sent", "Partially Signed", or "Completed".

---

## Definition of Done

- [ ] AC1: directory-list returns correct documents filtered by application flags; hasCoApplicant drives Signer visibility
- [ ] AC2: membership status check returns membershipDocsSigned and unsignedDocuments list
- [ ] AC3: envelope creation enforces all 4 server-side validations; persists with status = "Ready to Send"
- [ ] AC4: dispatch transmits to DocuSign; sentAt persisted; DocuSign timeout returns 502
- [ ] AC5: resend calls DocuSign resend API without creating new envelope
- [ ] AC6: webhook receiver processes all 4 event types; idempotent
- [ ] AC7: ROR calculation correct; Saturday counts; Sunday/federal holidays excluded; safeToFund evaluated correctly
- [ ] AC8: void calls DocuSign void API; status → Voided; rejected if Completed
- [ ] AC9: delete only permitted for Ready to Send or Voided status
- [ ] All error responses return exact message text per Error Messages spec
- [ ] Stakeholder validation: full e-sign flow tested end-to-end with DocuSign sandbox

---

## Open Items

| # | Issue | Owner | Status |
|---|-------|-------|--------|
| OI-2 | RON — is Remote Online Notarization enabled for MWAFCU? Which states? RON vendor TBD if different from DocuSign. | Paula Nickell | Confirmation needed |
| OI-5 | Debt Protection — does MWAFCU offer debt protection on HELOCs? Determines whether debtProtection flag check is needed in AC1. | Paula Nickell / Mark Doepner | Confirmation needed |
| OI-6 | DocuSign account credentials and Connect webhook URL — MWAFCU DocuSign account ID and webhook registration needed before AC4 and AC6 can be implemented. | Erin Mason | Values needed |

---

## Audit Trail Events

| Trigger | Event | Audit Tab Message |
|---------|-------|-------------------|
| Envelope created (AC3) | Envelope Created | Document envelope "{{envelopeName}}" created by {{userName}} for application #{{applicationId}} |
| Envelope dispatched to DocuSign (AC4) | Envelope Dispatched | Envelope "{{envelopeName}}" dispatched via DocuSign by {{userName}} for application #{{applicationId}} |
| DocuSign webhook: recipient-signed (AC6) | Partial Signing Received | Envelope "{{envelopeName}}" partially signed for application #{{applicationId}} |
| DocuSign webhook: envelope-completed (AC6) | Envelope Completed | Envelope "{{envelopeName}}" fully signed for application #{{applicationId}} — ROR period started |
| ROR period expires (AC7) | Safe to Fund | Rescission period expired for application #{{applicationId}} — envelope "{{envelopeName}}" cleared for funding |
| Envelope voided (AC8) | Envelope Voided | Envelope "{{envelopeName}}" voided by {{userName}} for application #{{applicationId}} |
| Envelope deleted (AC9) | Envelope Deleted | Envelope "{{envelopeName}}" deleted by {{userName}} for application #{{applicationId}} |

---

## Error Messages

| Error Scenario | User Message |
|----------------|--------------|
| Envelope creation with membership docs unsigned | Membership documents must be signed before loan documents can be generated. Please complete membership e-signing first. |
| Envelope creation with empty name | Validation Error: Envelope/Package name identifier cannot be left blank. |
| Mortgage/DOT in documents with E-Sign method | E-Sign is not available for documents requiring notarization. Please select In-Branch or Remote Online Notarization. |
| DocuSign dispatch timeout or failure | Network Timeout: Failed to establish secure connection with remote e-sign dispatch nodes. Verify folder status parameters and re-transmit envelope file bundle. |
| Delete attempted on non-deletable status | This envelope cannot be deleted while it is active. Void the envelope first before deleting. |
