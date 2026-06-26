# FE: HELOC LOS — Summary Tab

**Spec reference:** `products/heloc/journeys/los/09-summary.md`
**Client:** MidWest America FCU
**Engineering Group:** Frontend

---

## User Story

As a Loan Officer, I want a read-only Summary tab in the HELOC LOS that consolidates all application data into a single dashboard, so that I can review the complete loan file before final booking.

---

## Business Context

- **Current pain:** No HELOC LOS summary or master file view exists on the Algebrik platform for MWAFCU.
- **Post-implementation state:** LOs can open the Summary tab at any point in the loan lifecycle to see a consolidated read-only view of borrower attributes, collateral, decision outcome, loan terms, and funding status across 6 collapsible accordion cards.
- **Scope IN:** All UI in `09-summary.md` — 6 accordion cards, Print button, null placeholders, co-applicant conditional rows, accordion expand/collapse, data sync error state.
- **Scope OUT:** Any editable inputs, all other LOS tabs.
- **Impact:** MWAFCU Loan Officers.

---

## Acceptance Criteria

**AC1: Tab load — all 6 cards expanded by default**
Given the LO navigates to the Summary tab
Then 6 accordion cards render expanded: Application No, Borrower Details, Property, Loan Decision, Loan Information, Funding Information
And each card has a right-aligned collapse chevron icon
And a Print button renders top-right with outlined blue border, printer icon, and label `Print`

**AC2: Accordion collapse/expand**
Given the LO clicks the chevron on any card
Then the card collapses (content hidden, chevron rotates)
And clicking again expands the card
And each card collapses/expands independently without affecting other cards

**AC3: Application No card**
4 read-only field rows:
- `Algebrik App #` — alphanumeric string
- `Application Date` — MM/DD/YYYY
- `Loan Purpose` — text string (e.g., `Home Improvement`, `Debt Consolidation`, `Other`)
- `Loan Officer` — name string

**AC4: Borrower Details card — single applicant**
Given no co-applicant is present on the application
Then 6 rows render: Name, Date of Birth (MM/DD/YYYY), Credit Score (numeric or `—` if not pulled), Marital Status (text or `—`), Residency Status, Total Verified Income (`$X,XXX.00 / month`)
And no co-applicant sub-header or co-applicant rows are present

**AC5: Borrower Details card — co-applicant present**
Given a co-applicant exists on the application
Then after the primary applicant's 6 rows, a co-applicant sub-header renders with the co-applicant's full name
And 2 additional rows render: Co-Applicant Name, Co-Applicant Credit Score (numeric or `—` if not pulled)

**AC6: Property card**
6 read-only rows: Property Address, Property Type, Appraised Value (currency or `—`), First Mortgage Balance (currency or `—`), CLTV (percentage or `—` if credit limit or appraised value not set), Available Equity (currency or `—` if appraised value not set)

**AC7: Loan Decision card**
3 read-only rows: Final Approver (text — `BRE` or underwriter name), Status (one of: `Pending` / `Approved` / `Denied` / `Withdrawn`; defaults to `Pending`), Decision Date (`—` until decision recorded; MM/DD/YYYY when populated)

**AC8: Loan Information card**
11 read-only rows — all display `—` until pulled from Processing tab:
Credit Limit, Draw Period (e.g., `10 years`), Repayment Period (e.g., `20 years`), Rate Index (e.g., `WSJ Prime Rate`), Margin (percentage), APR (percentage), Draw Period Payment (currency), Repayment Period Payment (currency), CLTV (percentage), Proposed DTI (percentage), Proposed PTI (percentage)

**AC9: Funding Information card — null state**
All 10 rows display `—` until closing and funding steps are completed: Closing Date, ROR Start Date, ROR Expiration Date, Safe to Fund, First Payment Date, Funding Date, Credit Limit, CLTV, DTI, PTI

**AC10: Funding Information card — ROR populated**
After E-Sign envelope Completed event: ROR Start Date populates (MM/DD/YYYY), ROR Expiration Date populates (Start + 3 business days)
Safe to Fund shows amber `Rescission Period Active` badge when today ≤ ROR Expiration Date
Safe to Fund shows green `Safe to Fund` badge when today > ROR Expiration Date

**AC11: All fields read-only**
No field on the Summary tab is editable. No text inputs, dropdowns, checkboxes, or toggles are present. Every value is display-only.

**AC12: Null placeholder**
Any field whose upstream source has not been populated displays a neutral `—` dash character. No empty cells, no blank strings.

**AC13: Print button**
LO clicks `Print` → browser print dialog opens. All accordion cards are forced to expanded state in the print layout. Navigation tab highlights are stripped. Output renders as a clean formatted document.

**AC14: Data sync error state**
If the summary payload fails to load → full-width error notification in screen center reads exactly: `"Data Sync Failure: Summary compilation tables could not be completely fetched. Refresh your browser or check session authorization connectivity."`

---

## Definition of Done

- [ ] All 14 ACs implemented and verified
- [ ] All 6 accordion cards render with correct fields and labels
- [ ] Co-applicant rows conditional on co-applicant flag
- [ ] All null states display `—`
- [ ] No editable fields anywhere on the tab
- [ ] ROR badge logic (amber/green) correct
- [ ] Print expands all cards, strips nav highlights
- [ ] Data sync error renders exact message text

---

## Open Items

None — Summary tab is fully specced.

---

## Audit Trail Events

No audit trail events — Summary is a read-only view with no user actions that change application state.

---

## Error Messages

| Error Scenario | User Message |
|----------------|--------------|
| Summary payload fails to load | Data Sync Failure: Summary compilation tables could not be completely fetched. Refresh your browser or check session authorization connectivity. |
