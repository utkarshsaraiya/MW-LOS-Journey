# QA: HELOC LOS — Documentation Tab Test Coverage

**Spec reference:** `products/heloc/journeys/los/06-documentation.md`
**Client:** MidWest America FCU
**Engineering Group:** QA

---

## User Story

As a QA engineer, I want comprehensive test coverage for the HELOC LOS Documentation tab, so that all checklist rendering, document upload, delivery tracking, status workflow, expiry date gating, Identity Proof mandatory enforcement, and all 6 closing workflow steps are verified before MWAFCU UAT.

---

## Business Context

- **Current pain:** No HELOC LOS documentation or closing workflow exists on the Algebrik platform for MWAFCU — this is net-new functionality with no existing regression baseline.
- **Scope IN:** E2E and functional coverage for all behaviors in `06-documentation.md` — primary and co-applicant checklist grids, document upload, send upload link with delivery tracking, status dropdown with rejection reason, expiry date flagging, Identity Proof mandatory gate, Other Documents sub-panel, Document Sign search, and all 6 closing workflow step gates.
- **Scope OUT:** Document PDF rendering, underwriting decision engine, any other LOS tab.
- **Impact:** MWAFCU Loan Officers — UAT readiness gate.

---

## Acceptance Criteria

```
AC1: Primary applicant checklist — 5 rows render correctly
Given the LO navigates to the Documentation tab
When the page loads
Then the Primary Applicant accordion renders with 5 rows in order:
  1. Identity Proof *  (red asterisk present)
  2. POA               (no asterisk)
  3. Income Proof      (no asterisk)
  4. Homeowner's Insurance Declaration Page  (no asterisk)
  5. Existing Mortgage Statement             (no asterisk)
And all DOCUMENT NAME cells default to "Select"
And all UPLOADED ON cells show "—"
And all STATUS cells are blank
```

```
AC2: Co-applicant card — conditional rendering
Given a co-applicant exists on the application
Then the Co-Applicant accordion renders with exactly 3 rows:
  1. Identity Proof *  (red asterisk present)
  2. POA               (no asterisk)
  3. Income Proof      (no asterisk)
And Homeowner's Insurance Declaration Page and Existing Mortgage Statement
  are NOT present in the co-applicant section
Given no co-applicant exists
Then the Co-Applicant accordion is not shown
```

```
AC3: Document upload — success
Given the LO clicks "Upload Document" on any checklist row
And uploads a valid file
Then the UPLOADED ON cell populates with the upload timestamp
And the file is stored and linked to the correct applicant and document type
```

```
AC4: Status dropdown — all values and Rejected reason capture
Given the LO opens the STATUS dropdown on any document row
Then the options are: Received | Under Review | Approved | Rejected
Given the LO selects "Rejected" and attempts to save without a reason
Then the save is blocked
And the inline error reads exactly:
  "Rejection reason required before this status can be saved."
Given the LO enters a rejection reason and saves
Then the status persists as "Rejected"
And the UPLOADED ON cell resets to "—"
And a borrower notification is dispatched
  (channel: see Open Item 2)
```

```
AC5: Expiry Date — expired document visual and gate
Given the LO enters an EXPIRY DATE that is in the past
Then the EXPIRY DATE cell renders in red
And a visual expired indicator is applied to the row
Given the LO attempts to advance the application to underwriting
  with any expired document row
Then the submission is blocked
And the error message reads exactly:
  "One or more documents have expired. Update expiry dates or re-upload
   current versions before proceeding."
```

```
AC6: Identity Proof mandatory gate
Given Identity Proof has NOT been uploaded for the primary applicant
When the LO attempts to submit the application for underwriting review
Then the submission is blocked
And the error message reads exactly:
  "Identity Proof is required for all applicants before the application
   can advance."
Given Identity Proof IS uploaded for all applicants
And all other non-mandatory rows are empty (no uploads)
Then the submission is not blocked by missing documents
  (POA, Income Proof, Homeowner's Insurance, Existing Mortgage Statement
   are non-mandatory and do not gate submission)
```

```
AC7: Send document upload link — delivery status tracking
Given the LO clicks "Send document upload link to customer"
Then the sent timestamp is recorded
And the delivery status badge shows "Sent"
Given the borrower clicks the link and loads the upload portal
Then the status updates to "Opened"
Given the borrower submits at least one document through the portal
Then the status updates to "Uploaded"
```

```
AC8: Other Documents sub-panel
Given the LO expands the "Other Documents" sub-accordion
Then the DOCUMENT NAME dropdown always shows both options:
  - "Payoff Statement"
  - "Trust Documents"
And both options are always visible regardless of application data
And the Upload, Status, Expiry Date controls behave identically
  to the main checklist rows
```

```
AC9: Document Sign section — search bar
Given the LO scrolls to the Document Sign section
Then the search input renders with placeholder:
  "Search by document package, document name..."
And typing in the field filters the signature history accordingly
```

```
AC10: Closing Workflow — 6 steps render with correct labels
Given the LO scrolls to the Closing Workflow Module
Then the step counter reads "Step 1 of 6"
And no Reset button is present
And all 6 step cards are present with correct titles and bottom text:
  Step 1: "Send Initial Disclosures"
    bottom: "Reg Z §1026.40(b) — Must be sent before application submission"
  Step 2: "Process & Approve"
    bottom: "Underwriting reviews income, collateral, AVM/appraisal, title,
      flood. All conditions must be cleared."
  Step 3: "Schedule Closing"
    bottom: "Generate Account Opening Disclosure (HELOC Credit Agreement)
      and deliver to borrower before closing..."
  Step 4: "Closing / Account Opening"
    bottom: "Borrower signs: (1) HELOC Account Agreement,
      (2) Deed of Trust or Mortgage, (3) Right of Rescission Notice.
      2 copies of ROR Notice per co-owner (Reg Z §1026.23(b)(1))."
  Step 5: "3-Business-Day Rescission"
    bottom: "Funding locked. Saturday = business day. Sunday and federal
      holidays do not count..."
  Step 6: "Fund"
    bottom: "Rescission period expired (or waiver signed)..."
```

```
AC11: Closing Workflow — Step 1 Send Initial Disclosures
Given the LO clicks "Send Initial Disclosures"
And both documents are dispatched successfully
Then Step 1 marks as complete
And the yellow compliance block clears
And Step 2 becomes active
```

```
AC12: Closing Workflow — Step 1 compliance breach
Given initial disclosures have NOT been sent
And the application is submitted or a nonrefundable fee is collected
Then a red alert appears on Step 1
And the message reads exactly:
  "Compliance Alert: Initial HELOC disclosures must be sent before the
   application can be submitted or any nonrefundable fee collected
   (Reg Z §1026.40(b))."
```

```
AC13: Closing Workflow — step gate enforcement
Given Step 1 is not complete
Then Steps 2–6 are locked and non-interactive
Given Step 2 (Process & Approve) is not confirmed
Then Step 3 controls are locked with label:
  "Application must be approved first."
Given Step 4 closing documents are not fully executed
Then Step 5 is locked
Given Step 5 rescission has not expired and no waiver is on file
Then Step 6 (Fund) is locked
And attempting any locked step action returns the error:
  "Action Restricted: Prior closing workflow milestone requirements must
   be fully satisfied before generating subsequent disclosure sets."
```

```
AC14: Closing Workflow — Rescission: primary residence vs. second home
Given occupancy = "Primary Residence"
Then Step 5 is shown and enforced
And rescissionExpiresAt is calculated as rescissionStartDate + 3 business days
  where Saturday counts and Sunday / federal holidays do not count
  and rescissionStartDate = latest of closing date, Account Opening
  Disclosure delivery date, or ROR Notice delivery date
Given occupancy = "Second Home"
Then Step 5 is shown with a "skipped" visual indicator
And Step 6 gate opens directly after Step 4 completes
```

```
AC15: No TRID references in UI
Given the Documentation tab is rendered
Then no element, label, tooltip, error message, or badge contains the
  text "TRID", "Loan Estimate", or "3-Day Deadline" (TRID terminology)
And all regulatory labels reference Reg Z §1026.40(b) or §1026.23
```

---

## Definition of Done

- [ ] All 15 ACs have written test cases with pass/fail criteria
- [ ] Only Identity Proof asterisk (`*`) present; all other rows have no asterisk
- [ ] Co-applicant section: 3 rows only; Homeowner's Insurance and Existing Mortgage Statement absent
- [ ] Rejected status: reason required, save blocked without it, UPLOADED ON resets to "—"
- [ ] Expired EXPIRY DATE renders red and blocks underwriting submission
- [ ] Identity Proof missing blocks submission; all other rows non-blocking
- [ ] Other Documents dropdown always shows both Payoff Statement and Trust Documents
- [ ] No Reset button present in Closing Workflow Module
- [ ] All 6 steps render with correct labels and regulatory references
- [ ] Step gates verified: each step locked until its dependency is met
- [ ] Rescission window calculation verified for primary residence; Step 5 skipped for second home
- [ ] Saturday counted as business day; Sunday and federal holidays excluded
- [ ] AC4 and AC7 notifications gated on Open Item 2 (channel not yet defined)
- [ ] All error messages match exact text from FE and BE stories
- [ ] Happy-path E2E: LO navigates to Documentation → uploads Identity Proof → sets status to Approved → sends upload link → clicks Send Initial Disclosures (Step 1 clears) → processes through all 6 steps → Fund gate opens
- [ ] QA lead sign-off before MWAFCU UAT begins

---

## Open Items

| # | Field / Section | Issue | Owner | Status |
|---|---|---|---|---|
| 1 | Upload file formats and size limits | Test cases for invalid file format and oversized file upload cannot be finalized until formats and size limits are documented. | Tarun | Values needed |
| 2 | Notification channel for rejected documents and upload link | AC4 (rejected notification) and AC7 (upload link dispatch) test cases cannot be fully verified until the notification channel (email, SMS, or both) is confirmed. | Paula Nickell | Values needed |
| 3 | Rescission waiver upload | AC14 waiver gate bypass test case cannot be written until the upload/confirmation mechanism for Reg Z §1026.23(e) waiver is defined. | Tarun | Clarification needed |

---

## Audit Trail Events

No separate audit events for QA — audit trail event accuracy is tested as part of the FE and BE story test cases.

## Error Messages

No separate error messages for QA — error message accuracy is validated against the exact text specified in FE and BE stories.
