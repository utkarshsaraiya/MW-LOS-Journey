# FE: HELOC LOS — E-Sign Tab

**Spec reference:** `products/heloc/journeys/los/08-esign.md`
**Client:** MidWest America FCU
**Engineering Group:** Frontend

---

## User Story

As a Loan Officer, I want a fully functional E-Sign tab in the HELOC LOS, so that I can compile document packages, dispatch them to borrowers via DocuSign, and track envelope status and the Reg Z rescission period before funding.

---

## Business Context

- **Current pain:** No HELOC LOS e-sign or document packaging workflow exists on the Algebrik platform for MWAFCU.
- **Post-implementation state:** LOs can search the document directory, select and bundle documents into named envelopes, choose a signing method (E-Sign / In-Branch / RON), dispatch to borrowers via DocuSign, and track per-envelope status (auto-synced from DocuSign) and ROR dates from a single ledger view.
- **Scope IN:** All UI in `08-esign.md` — E-Doc Search Main View, E-Doc Directory Drawer, Document Selection Matrix, Envelope Name + Signing Method inputs, Membership Interlock, Active Envelope Ledger, ROR Tracker.
- **Scope OUT:** Document PDF generation engine, underwriting decision, any other LOS tab.
- **Impact:** MWAFCU Loan Officers.

---

## Acceptance Criteria

**AC1: E-Doc Search Main View — initial empty state**
Given the LO navigates to the E-Sign tab
When no envelope has been created for this application
Then the page shows: "E-Doc" heading (large, bold, left-aligned) and a full-width search input with right-aligned magnifying glass icon. Placeholder: `"Search by document package, document name..."`

**AC2: E-Doc Directory Drawer — opens on search click**
Given the LO clicks inside the search input
Then the E-Doc Directory Drawer slides in from the right edge of the screen
And the background blurs
And the drawer shows: `← E-Doc` back link, drawer-level search input (same placeholder), `View Selected` checkbox, `Clear Filter` link below search

**AC3: Document Selection Matrix — single applicant**
Given no co-applicant is present on the application
When the drawer opens
Then the Document Selection Matrix shows `Directory` and `Selection` columns only
And the `Signer` column is hidden
And the `Notice to Cosigner` row is not present

**AC4: Document Selection Matrix — co-applicant present**
Given a co-applicant exists on the application
When the drawer opens
Then the Document Selection Matrix shows `Directory`, `Signer`, and `Selection` columns
And the `Signer` column values are `Primary` / `Co-Applicant` / `Both`
And the `Notice to Cosigner` row is present (Signer: `Co-Applicant`)

**AC5: Mandatory document rows — always visible**
The following 4 rows are always present:
1. HELOC Agreement / Open-End Credit Agreement — Signer: `Both`
2. Mortgage / Deed of Trust *(notarization required)* — Signer: `Both`
3. Truth in Lending Disclosure (Open-End) — Signer: `Both`
4. Notice of Right to Cancel + Acknowledgment of Receipt *(primary residence only)* — Signer: `Primary` (single applicant); `Both` with individual acknowledgments (co-applicant present)

**AC6: Conditional document rows**
- Debt Protection Agreement: shown only if debt protection was selected on the application (Signer: `Primary`) — OI-5
- Guarantee Agreement: shown only if a guarantor exists on the application (Signer: `Both`)
- Notice to Cosigner: shown only if co-applicant present (Signer: `Co-Applicant`)

**AC7: Envelope Name field**
Mandatory input (red asterisk). Label: `Enter Envelope/Package Name (after selecting documents from above table)*`. Placeholder: `"Type here"`. Submit attempted with empty field → inline validation message beneath field: `"Validation Error: Envelope/Package name identifier cannot be left blank."`

**AC8: Signing Method selector**
Radio/segmented control with 3 options: `E-Sign` / `In-Branch` / `Remote Online Notarization (RON)`. When the `Mortgage / Deed of Trust` checkbox is checked: the `E-Sign` option is disabled and greyed out; LO must select `In-Branch` or `RON` to proceed. (RON availability: OI-2.)

**AC9: Membership Interlock Banner**
Orange-bordered alert card with left-aligned warning triangle icon. Message reads exactly: `"Membership documents must be signed before loan documents can be generated. Please complete membership e-signing first."` Shown when any membership document in the Membership tab is unsigned. Hidden when all membership documents are signed.

**AC10: Send for Signing — disabled state**
Button is grey and non-interactive when ANY of the following is unmet:
1. No document checkbox is checked
2. Envelope Name field is empty
3. One or more membership documents in the Membership tab are unsigned

**AC11: Send for Signing — enabled state**
Button becomes filled/active only when ALL three criteria in AC10 are simultaneously met.

**AC12: Active Envelope Ledger — row creation**
Clicking Send for Signing: closes the drawer and appends a new row to the ledger. Default Status: `Ready to Send`.

**AC13: Ledger Row — Column 1 (Envelope metadata)**
- Bold envelope name (user-entered string)
- `Created — [date/time]` sub-text
- `Sent — —` sub-text (blank dash until dispatched; populates with timestamp on Send)
- `Expires — MM/DD/YYYY` sub-text (text renders in amber when ≤7 days from expiry date)
- **ROR Tracker** (visible only when Status = `Completed`):
  - `ROR Start: MM/DD/YYYY` — auto-stamped from DocuSign envelope-completed event
  - `ROR Expires: MM/DD/YYYY` — ROR Start + 3 business days
  - `Rescission Period Active` amber badge when today ≤ ROR Expires
  - `Safe to Fund` green badge when today > ROR Expires

**AC14: Ledger Row — Column 2 (Document names)**
Vertical stack of blue hyperlinked document names. Each link opens the corresponding PDF in a new browser tab. On PDF retrieval failure: toast notification reads exactly: `"Document Link Unresolved: The requested PDF file artifact could not be retrieved from secure storage vaults. Please refresh parameters and retry link lookup."`

**AC15: Ledger Row — Column 3 (Status)**
Status display is read-only (auto-synced from DocuSign webhooks). Values:
- `Ready to Send` — set on envelope creation
- `Sent` — auto-updated by DocuSign webhook
- `Partially Signed` — auto-updated by DocuSign webhook
- `Completed` — auto-updated by DocuSign webhook
- `Voided` — set by LO Void action

**AC16: Ledger Row — Column 4 (Actions)**
- **Send (paper plane icon)**: Active only when Status = `Ready to Send`. On click: dispatches to DocuSign, records Sent timestamp. Status auto-updates to `Sent` via webhook.
- **Remind (bell icon)**: Active when Status = `Sent` or `Partially Signed`. Resends DocuSign signing request without creating a new envelope.
- **Void (red X icon)**: Always available (except Voided). Confirm prompt reads exactly: `"Are you sure you want to void this envelope? The borrower's signing link will be deactivated."` On confirm: Status → `Voided`.
- **Delete (red trash bin icon)**: Active only when Status = `Ready to Send` or `Voided`. Removes row from ledger.

---

## Definition of Done

- [ ] All 16 ACs implemented and verified
- [ ] Drawer hidden until search click; slides in correctly with all fields
- [ ] Signer column and Notice to Cosigner toggled by co-applicant flag
- [ ] Debt Protection and Guarantee rows conditional on application flags
- [ ] Mortgage/DOT selection disables E-Sign signing method option
- [ ] Membership interlock: orange banner and disabled button together; both resolve when all membership docs signed
- [ ] Ledger row created on Send for Signing with correct initial state
- [ ] Status field read-only; auto-updates on DocuSign webhook events
- [ ] ROR Tracker visible only after DocuSign Completed event; Safe to Fund / Rescission Period Active badge logic correct
- [ ] Expiry date renders amber when ≤7 days from expiry
- [ ] PDF hyperlink failure shows exact toast text
- [ ] Vendor dispatch failure shows exact error text
- [ ] Void confirm prompt matches exact text in spec
- [ ] All error messages match Error Messages spec exactly

---

## Open Items

| # | Issue | Owner | Status |
|---|-------|-------|--------|
| OI-2 | RON — is Remote Online Notarization enabled for MWAFCU? Which states require it for Mortgage/DOT? | Paula Nickell | Confirmation needed |
| OI-5 | Debt Protection — does MWAFCU offer debt protection on HELOCs? Determines whether Debt Protection Agreement row is ever shown. | Paula Nickell / Mark Doepner | Confirmation needed |

---

## Audit Trail Events

| Trigger | Event | Audit Tab Message |
|---------|-------|-------------------|
| LO clicks Send for Signing (envelope created) | Envelope Created | Document envelope "{{envelopeName}}" created by {{userName}} for application #{{applicationId}} |
| LO clicks Send (paper plane) | Envelope Dispatched | Envelope "{{envelopeName}}" dispatched via DocuSign by {{userName}} for application #{{applicationId}} |
| DocuSign webhook: Partially Signed | Partial Signing Received | Envelope "{{envelopeName}}" partially signed for application #{{applicationId}} |
| DocuSign webhook: Completed | Envelope Completed | Envelope "{{envelopeName}}" fully signed for application #{{applicationId}} — ROR period started |
| DocuSign webhook: ROR expires | Safe to Fund | Rescission period expired for application #{{applicationId}} — envelope "{{envelopeName}}" cleared for funding |
| LO clicks Void | Envelope Voided | Envelope "{{envelopeName}}" voided by {{userName}} for application #{{applicationId}} |
| LO clicks Delete | Envelope Deleted | Envelope "{{envelopeName}}" deleted by {{userName}} for application #{{applicationId}} |

---

## Error Messages

| Error Scenario | User Message |
|----------------|--------------|
| Envelope Name empty on Send for Signing | Validation Error: Envelope/Package name identifier cannot be left blank. |
| PDF hyperlink retrieval fails | Document Link Unresolved: The requested PDF file artifact could not be retrieved from secure storage vaults. Please refresh parameters and retry link lookup. |
| DocuSign dispatch timeout or failure | Network Timeout: Failed to establish secure connection with remote e-sign dispatch nodes. Verify folder status parameters and re-transmit envelope file bundle. |
| Send attempted with membership docs unsigned | Membership documents must be signed before loan documents can be generated. Please complete membership e-signing first. |
| Mortgage/DOT selected with E-Sign signing method | E-Sign is not available for documents requiring notarization. Please select In-Branch or Remote Online Notarization. |
