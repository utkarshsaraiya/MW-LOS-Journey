# FE: HELOC LOS — Documentation Tab

**Spec reference:** `products/heloc/journeys/los/06-documentation.md`
**Client:** MidWest America FCU
**Engineering Group:** Frontend

---

## User Story

As a Loan Officer, I want a fully functional Documentation tab in the HELOC LOS, so that I can manage applicant document collection, track review statuses, monitor a Reg Z–compliant closing workflow, and send secure upload links to borrowers without leaving the loan file.

---

## Business Context

- **Current pain:** No HELOC LOS documentation workflow exists on the Algebrik platform for MWAFCU.
- **Post-implementation state:** LOs can manage all required document collection for primary and co-applicants via a structured 6-column checklist grid, send borrowers a secure upload link with live delivery tracking, set per-document review statuses (with rejection reason capture), and track a 6-step Reg Z–compliant closing workflow.
- **Regulatory note:** TRID does not apply to HELOCs. The closing workflow is governed by Reg Z §1026.40(b) (initial disclosures) and Reg Z §1026.23 (right of rescission).
- **Scope IN:** All UI defined in `06-documentation.md` — PrimaryApplicantCard checklist grid (5 rows), CoApplicantCard checklist grid (3 rows, conditional), OtherDocumentsSubPanel, Document Sign search section, Closing Workflow Module (6 steps).
- **Scope OUT:** Loan decision/underwriting engine, any other LOS tab, document rendering/PDF generation (handled by backend).
- **Impact:** MWAFCU Loan Officers — documentation gate for all HELOC applications.

---

## Acceptance Criteria

```
AC1: Page load — checklist grid renders for primary applicant
Given the LO navigates to the Documentation tab
When the page loads
Then the Primary Applicant accordion panel is visible and expanded
  with the applicant's name as the header (e.g., "Daniel Reyes (Primary applicant)")
And the 6-column grid renders with headers:
  DOCUMENT TYPE | DOCUMENT NAME | UPLOAD | UPLOADED ON | STATUS | EXPIRY DATE
And all 5 document rows are present in order:
  1. Identity Proof *  (mandatory — red asterisk shown)
  2. POA               (non-mandatory — no asterisk)
  3. Income Proof      (non-mandatory — no asterisk)
  4. Homeowner's Insurance Declaration Page  (non-mandatory — no asterisk)
  5. Existing Mortgage Statement             (non-mandatory — no asterisk)
And each DOCUMENT NAME cell defaults to "Select" (dropdown, not yet chosen)
And each UPLOADED ON cell shows "—" (null indicator)
And each STATUS cell is blank/unset on initial load
```

```
AC2: Document Name dropdown — per row
Given the LO clicks the DOCUMENT NAME dropdown on any checklist row
Then a dropdown list of valid document name options appears for that row
  (values sourced from existing Vercel UI implementation)
And selecting an option updates the cell display to that selected value
```

```
AC3: Upload Document button
Given the LO clicks "Upload Document" on any checklist row
Then a file upload dialog opens
And on successful file upload:
  - The UPLOADED ON cell auto-populates with the upload timestamp
  - The Upload button remains available for re-upload
  (Accepted file formats and size limits: see Open Item 1)
```

```
AC4: Status dropdown and Rejected reason capture
Given the LO clicks the STATUS dropdown on any document row
Then the options shown are: Received | Under Review | Approved | Rejected
Given the LO selects "Rejected"
Then an inline reason text prompt appears within the row
  requiring the LO to enter a rejection reason before saving
And the save is blocked until the reason field is non-empty
Given the rejection is saved
Then the UPLOADED ON cell resets to "—"
And a notification is dispatched to the borrower requesting re-upload
  (notification channel: see Open Item 2)
```

```
AC5: Expiry Date field and expired document visual indicator
Given the LO enters a date in the EXPIRY DATE cell for any document row
Then the date is saved to that row
Given the recorded EXPIRY DATE is earlier than today's system date
Then the EXPIRY DATE cell renders in red
And a visual expired indicator is applied to the row
```

```
AC6: Send document upload link to customer — dispatch and status tracking
Given the LO clicks "Send document upload link to customer"
  (blue paper plane icon, top-right of the checklist container)
Then a secure upload link is dispatched to the borrower's contact channel
And the control updates to show the sent timestamp alongside a delivery status badge
And the delivery status badge transitions through three sequential states:
  "Sent"     — link dispatched, no consumer activity yet
  "Opened"   — consumer has clicked the link and loaded the upload portal
  "Uploaded" — consumer has submitted at least one document through the portal
```

```
AC7: Co-Applicant card — conditional rendering and mirror structure
Given a co-applicant exists on the application
Then a Co-Applicant accordion panel renders below the Primary Applicant panel
  with the co-applicant's name as the header (e.g., "Jane Reyes (Co-applicant)")
And the grid contains exactly 3 document rows:
  1. Identity Proof *  (mandatory — red asterisk shown)
  2. POA               (non-mandatory — no asterisk)
  3. Income Proof      (non-mandatory — no asterisk)
And the Homeowner's Insurance Declaration Page and Existing Mortgage Statement
  rows are NOT present (property-level documents, shown only in Primary section)
And the "Send document upload link to customer" action is present
Given no co-applicant is present on the application
Then the Co-Applicant accordion panel is not shown
```

```
AC8: Other Documents sub-panel
Given the LO expands the "Other Documents" sub-accordion within the
  Primary Applicant card
Then a single row renders with DOCUMENT TYPE = "Others"
And the DOCUMENT NAME dropdown always exposes both options:
  - "Payoff Statement"
  - "Trust Documents"
And Upload, Uploaded On, Status, and Expiry Date controls behave
  identically to the main checklist rows
```

```
AC9: Document Sign section — search bar
Given the LO scrolls to the Document Sign section
Then a full-width search input is visible with:
  - Placeholder text: "Search by document package, document name..."
  - Right-aligned magnifying glass icon inside the field border
And typing in the search field filters the signature transaction history
  displayed in this section
```

```
AC10: Closing Workflow Module — 6-step render
Given the LO scrolls to the Closing Workflow Module
Then the module header shows:
  - Left-aligned "Closing Workflow" label with blue icon
  - Step counter badge: "Step 1 of 6"
  - "Send Initial Disclosures" action link (right-aligned)
  - Collapse/expand toggle chevron
And no Reset button is present
And six horizontal step cards are shown left to right:

  Step 1 — Send Initial Disclosures:
    Blue page icon + "Send Initial Disclosures" title
    Green active border outline (active state)
    Yellow bottom block: clock icon + "Reg Z §1026.40(b) — Must be sent
      before application submission"
    Documents: (1) "When Your Home Is On the Line" brochure
               (2) HELOC Initial Disclosure

  Step 2 — Process & Approve:
    Blue checklist icon + "Process & Approve" title
    Bottom text: "Underwriting reviews income, collateral, AVM/appraisal,
      title, flood. All conditions must be cleared."

  Step 3 — Schedule Closing:
    Blue calendar icon + "Schedule Closing" title
    Bottom text: "Generate Account Opening Disclosure (HELOC Credit Agreement)
      and deliver to borrower before closing. Best practice: at least 1–2 days
      before closing."

  Step 4 — Closing / Account Opening:
    Blue document icon + "Closing / Account Opening" title
    Bottom text: "Borrower signs: (1) HELOC Account Agreement,
      (2) Deed of Trust or Mortgage, (3) Right of Rescission Notice.
      2 copies of ROR Notice per co-owner (Reg Z §1026.23(b)(1))."

  Step 5 — 3-Business-Day Rescission:
    Blue shield check icon + "3-Business-Day Rescission" title
    Bottom text: "Funding locked. Saturday = business day. Sunday and
      federal holidays do not count. Starts on latest of: closing date,
      Account Opening Disclosure delivery, or ROR Notice delivery.
      Primary residence only — skipped for second home. (Reg Z §1026.23(a))"

  Step 6 — Fund:
    Blue currency icon + "Fund" title
    Bottom text: "Rescission period expired (or waiver signed). Release
      credit line. Initial draw: ACH, Payoff, Deposit, or Check."
```

```
AC11: Closing Workflow — Send Initial Disclosures action
Given the LO clicks "Send Initial Disclosures"
And the backend successfully dispatches both required documents
Then Step 1 marks as complete
And the yellow compliance block clears
And execution focus passes to Step 2 (Process & Approve)
```

```
AC12: Closing Workflow — Step 1 compliance breach visual
Given initial disclosures have NOT been sent
And the application is submitted or a nonrefundable fee is collected
Then a red high-priority alert state is displayed on Step 1
And the message reads exactly:
  "Compliance Alert: Initial HELOC disclosures must be sent before the
   application can be submitted or any nonrefundable fee collected
   (Reg Z §1026.40(b))."
```

```
AC13: Closing Workflow — step gate enforcement (UI)
Given Step 1 (Send Initial Disclosures) is not complete
Then all subsequent steps are locked and non-interactive
Given Step 2 (Process & Approve) is not confirmed
Then Step 3 controls are locked;
  label: "Application must be approved first."
Given Step 4 (Closing) documents are not fully executed
Then Step 5 (3-Business-Day Rescission) remains locked
Given Step 5 rescission period has not expired and no valid waiver is on file
Then Step 6 (Fund) remains locked
```

```
AC14: Closing Workflow — Rescission: primary residence vs. second home
Given the application property occupancy is "Primary Residence"
Then Step 5 (3-Business-Day Rescission) is shown and enforced
Given the application property occupancy is "Second Home"
Then Step 5 is shown but marked as skipped (visual indicator)
And the pipeline gate proceeds directly from Step 4 to Step 6
```

---

## Definition of Done

- [ ] All 14 ACs implemented and verified
- [ ] Only Identity Proof shows a red asterisk (`*`); all other rows render without asterisk
- [ ] Primary applicant 5-row checklist grid renders correctly on page load
- [ ] Co-applicant card renders conditionally; hidden when no co-applicant present
- [ ] Property-level rows (Homeowner's Insurance, Existing Mortgage Statement) appear only in Primary section
- [ ] Rejected status triggers inline reason prompt; save blocked until reason entered; UPLOADED ON resets to "—"
- [ ] Expired EXPIRY DATE cells render in red
- [ ] Send upload link delivery badge cycles through Sent / Opened / Uploaded
- [ ] Other Documents dropdown always shows both Payoff Statement and Trust Documents
- [ ] No Reset button present anywhere in the Closing Workflow Module
- [ ] Closing Workflow Module renders all 6 steps with correct labels, icons, and bottom text
- [ ] No TRID references anywhere in the UI — all labels reference Reg Z §1026.40(b) and §1026.23
- [ ] Step 5 correctly skipped for Second Home; enforced for Primary Residence
- [ ] All error messages match Error Messages spec exactly
- [ ] QA sign-off before MWAFCU UAT begins

---

## Open Items

| # | Field / Section | Issue | Owner | Status |
|---|---|---|---|---|
| 1 | Upload file formats and size limits | Accepted file formats (PDF, JPG, PNG, etc.) and maximum file size for document uploads are not documented. Required before the upload control can be configured. | Tarun | Values needed |
| 2 | Notification channel for rejected documents | The spec says the system dispatches a notification to the borrower "via their registered communication channel" on Rejected status. The channel (email, SMS, or both) and the notification template content are not specified. | Paula Nickell | Values needed |
| 3 | Rescission waiver upload | Step 5 references a "signed financial emergency waiver" (Reg Z §1026.23(e)) as a gate bypass. No UI is defined for uploading or confirming this waiver on file. | Tarun | Clarification needed |

---

## Audit Trail Events

| Trigger | Event | Audit Tab Message |
|---------|-------|-------------------|
| LO uploads a document | Document Uploaded | {{documentType}} uploaded by {{userName}} for application #{{applicationId}} |
| LO sets status to Rejected | Document Rejected | {{documentType}} rejected by {{userName}} for application #{{applicationId}}. Reason: {{rejectionReason}} |
| LO sends upload link to borrower | Upload Link Sent | Document upload link sent to {{applicantName}} by {{userName}} for application #{{applicationId}} |
| Borrower uploads via portal | Document Received via Portal | {{documentType}} submitted by borrower {{applicantName}} via portal for application #{{applicationId}} |
| LO sends initial disclosures (Step 1) | Initial Disclosures Sent | Initial HELOC disclosures sent to {{applicantName}} by {{userName}} for application #{{applicationId}} (Reg Z §1026.40(b)) |
| Step 1 compliance breach detected | Disclosure Compliance Breach | Compliance alert: initial disclosures not sent before application submission for application #{{applicationId}} |

---

## Error Messages

| Error Scenario | User Message |
|----------------|--------------|
| Rejected status saved without rejection reason | Rejection reason required before this status can be saved. |
| Initial disclosures not sent before application submission or fee collected | Compliance Alert: Initial HELOC disclosures must be sent before the application can be submitted or any nonrefundable fee collected (Reg Z §1026.40(b)). |
| LO attempts to advance a locked closing step | Action Restricted: Prior closing workflow milestone requirements must be fully satisfied before generating subsequent disclosure sets. |
| Document dispatch / generation engine times out | Document Generation Error: Compliance package failed to render. Check system configuration and retry generation. |
| Document with expired EXPIRY DATE blocks advance | One or more documents have expired. Update expiry dates or re-upload current versions before proceeding. |
| File upload fails | The document could not be uploaded. Please try again. If the issue continues, contact your system administrator. |
