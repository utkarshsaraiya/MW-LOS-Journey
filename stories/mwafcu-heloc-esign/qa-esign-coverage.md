# QA: HELOC LOS — E-Sign Tab Test Coverage

**Spec reference:** `products/heloc/journeys/los/08-esign.md`
**Client:** MidWest America FCU
**Engineering Group:** QA

---

## User Story

As a QA engineer, I want comprehensive test coverage for the HELOC LOS E-Sign tab, so that all document selection, membership interlock, DocuSign dispatch, webhook status sync, ROR tracking, and envelope management behaviors are verified before MWAFCU UAT.

---

## Business Context

- **Current pain:** No HELOC LOS e-sign workflow exists on the Algebrik platform for MWAFCU — net-new functionality with no existing regression baseline.
- **Scope IN:** E2E and functional coverage for all behaviors in `08-esign.md` — E-Doc Search View, Directory Drawer, Document Selection Matrix (mandatory + conditional rows), Signing Method selector, Membership Interlock, Active Envelope Ledger, DocuSign status auto-sync, ROR Tracker, and all action buttons.
- **Scope OUT:** Document PDF generation engine, underwriting decision, any other LOS tab.
- **Impact:** MWAFCU Loan Officers — UAT readiness gate.

---

## Acceptance Criteria

**AC1: E-Doc Search Main View — empty state**
E-Sign tab loads → "E-Doc" heading present (large, bold, left-aligned). Full-width search input renders. Placeholder reads exactly: `"Search by document package, document name..."`. No ledger rows present.

**AC2: Drawer opens on search click**
LO clicks search input → drawer slides in from right. Background blurs. Drawer contains: `← E-Doc` back link, search input (same placeholder), `View Selected` checkbox, `Clear Filter` link.

**AC3: Document matrix — single applicant**
No co-applicant on application → Signer column absent. `Directory` and `Selection` columns only. `Notice to Cosigner` row not present.

**AC4: Document matrix — co-applicant present**
Co-applicant on application → `Signer` column renders. Values verified: HELOC Agreement → `Both`, Mortgage/DOT → `Both`, TIL Disclosure → `Both`, Notice of Right to Cancel → `Both`, Notice to Cosigner → `Co-Applicant`.

**AC5: Mandatory documents — 4 rows always visible**
All 4 mandatory rows present regardless of application configuration. Signer assignments match AC4/AC5 in FE story.

**AC6: Conditional rows**
- Debt Protection Agreement: visible only when debtProtection = true on application (hidden otherwise) — blocked on OI-5
- Guarantee Agreement: visible only when guarantor = true on application (hidden otherwise)
- Notice to Cosigner: visible only when co-applicant present (hidden for single-applicant)

**AC7: Signing Method — Mortgage/DOT gate**
Mortgage/DOT NOT checked → all 3 signing methods selectable. Mortgage/DOT checked → `E-Sign` option disabled and greyed out; `In-Branch` and `RON` remain selectable.

**AC8: Envelope Name — validation**
Send for Signing with empty Envelope Name → button disabled. Inline validation message beneath field reads exactly: `"Validation Error: Envelope/Package name identifier cannot be left blank."`

**AC9: Membership Interlock — banner visible**
One or more membership documents unsigned → orange banner visible. Message reads exactly: `"Membership documents must be signed before loan documents can be generated. Please complete membership e-signing first."` Send for Signing button is grey and non-interactive.

**AC10: Membership Interlock — banner resolves**
All membership documents signed → orange banner hidden. Send for Signing button becomes active (all other criteria met).

**AC11: Send for Signing — 3-criteria gate**
Test all 7 combinations (at least one criterion unmet = button disabled). All 3 met = button active.

**AC12: Envelope Ledger — row creation**
Send for Signing (all criteria met) → drawer closes → new ledger row appears. Status = `Ready to Send`. Column 1 shows: envelope name (bold), `Created — [timestamp]`, `Sent — —`, `Expires — MM/DD/YYYY`.

**AC13: Status auto-sync — DocuSign webhooks**
Send button clicked → DocuSign dispatch confirmed → Status auto-updates to `Sent` (no manual LO action). DocuSign recipient-signed event fires → Status auto-updates to `Partially Signed`. DocuSign envelope-completed event fires → Status auto-updates to `Completed`. LO does NOT have a manual status dropdown.

**AC14: ROR Tracker — auto-populates on Completed**
Status = `Completed` (DocuSign webhook) → Column 1 shows:
- `ROR Start: MM/DD/YYYY` (timestamp of completion event)
- `ROR Expires: MM/DD/YYYY` (Start + 3 business days)
- `Rescission Period Active` (amber badge) when today ≤ ROR Expires
- `Safe to Fund` (green badge) when today > ROR Expires
ROR Tracker NOT visible when Status ≠ Completed.

**AC15: ROR business day calculation**
Given ROR Start = Friday: ROR Expires = Wednesday of following week (Friday + Saturday + Monday + Tuesday = 3 business days; Sunday excluded). Given ROR Start = Thursday before a federal holiday Monday: ROR Expires = Tuesday (Thursday + Friday + Saturday = 3; Sunday + Monday federal holiday excluded).

**AC16: Expiry date — amber warning**
Expiry date > 7 days from today → normal text. Expiry date ≤ 7 days from today → `Expires — MM/DD/YYYY` renders in amber.

**AC17: Send button (paper plane)**
Status = `Ready to Send` → Send button active. On click: Sent timestamp populates in Column 1. Status transitions to `Sent` via DocuSign webhook.
Status ≠ `Ready to Send` → Send button inactive.

**AC18: Remind button (bell)**
Status = `Sent` or `Partially Signed` → Remind button active. Click → DocuSign resend triggered; no new envelope created; existing envelope unchanged.
Status = `Ready to Send`, `Completed`, or `Voided` → Remind button inactive.

**AC19: Void action**
LO clicks Void → confirm prompt reads exactly: `"Are you sure you want to void this envelope? The borrower's signing link will be deactivated."` Cancel → no change. Confirm → Status → `Voided`.

**AC20: Delete action**
Status = `Ready to Send` or `Voided` → Delete button active. On click: row removed from ledger.
Status = `Sent`, `Partially Signed`, or `Completed` → Delete button inactive. Attempting delete via API → 400 returned.

**AC21: PDF hyperlink — failure**
LO clicks blue document name hyperlink when PDF unavailable → toast appears with exact text: `"Document Link Unresolved: The requested PDF file artifact could not be retrieved from secure storage vaults. Please refresh parameters and retry link lookup."`

**AC22: DocuSign dispatch failure**
LO clicks Send (paper plane) and DocuSign times out or returns error → error shown with exact text: `"Network Timeout: Failed to establish secure connection with remote e-sign dispatch nodes. Verify folder status parameters and re-transmit envelope file bundle."`

---

## Definition of Done

- [ ] All 22 ACs have written test cases with pass/fail criteria
- [ ] Single-applicant vs. co-applicant matrix rendering verified (Signer column, Notice to Cosigner)
- [ ] Conditional rows (Debt Protection, Guarantee, Notice to Cosigner) verified for all flag combinations
- [ ] Mortgage/DOT E-Sign disable gate verified
- [ ] All 7 combinations of 3-criteria gate verified
- [ ] DocuSign webhook status auto-sync verified for all 4 event types (sent, partial, completed, voided)
- [ ] ROR calculation verified for at least 3 representative date scenarios including weekend and federal holiday boundary
- [ ] ROR Tracker visible only after Completed event; Safe to Fund / Rescission Period Active badge logic verified
- [ ] Expiry date amber warning verified for ≤7 day boundary
- [ ] All action button active/inactive states verified per each status value
- [ ] Void confirm prompt matches exact text
- [ ] All error messages match exact text from FE and BE stories
- [ ] Happy-path E2E: membership docs signed → open drawer → select 4 mandatory docs → name envelope → choose E-Sign → Send for Signing → ledger row created → Send dispatches to DocuSign → Status auto-updates Sent → Partially Signed → Completed → ROR Tracker populates → Safe to Fund badge appears
- [ ] QA lead sign-off before MWAFCU UAT begins

---

## Open Items

| # | Issue | Owner | Status |
|---|-------|-------|--------|
| OI-2 | RON — AC7 test cases for RON signing method cannot be finalized until MWAFCU confirms RON availability and applicable states. | Paula Nickell | Confirmation needed |
| OI-5 | Debt Protection — AC6 test case for Debt Protection Agreement conditional row cannot be finalized until MWAFCU confirms whether debt protection is offered on HELOCs. | Paula Nickell / Mark Doepner | Confirmation needed |
| OI-6 | DocuSign sandbox — all webhook-dependent test cases (AC13–AC15, AC17–AC18) require access to a MWAFCU DocuSign sandbox account. | Erin Mason | Values needed |

---

## Audit Trail Events

No separate audit events for QA — audit trail event accuracy is tested as part of the FE and BE story test cases.

## Error Messages

No separate error messages for QA — error message accuracy is validated against the exact text specified in FE and BE stories.
