# QA: HELOC LOS — Summary Tab Test Coverage

**Spec reference:** `products/heloc/journeys/los/09-summary.md`
**Client:** MidWest America FCU
**Engineering Group:** QA

---

## User Story

As a QA engineer, I want comprehensive test coverage for the HELOC LOS Summary tab, so that all accordion card rendering, null placeholder behavior, co-applicant conditional rows, ROR badge logic, print behavior, and data sync error handling are verified before MWAFCU UAT.

---

## Business Context

- **Current pain:** No HELOC LOS summary view exists on the Algebrik platform for MWAFCU — net-new functionality with no existing regression baseline.
- **Scope IN:** All behaviors in `09-summary.md` — 6 accordion cards, Print button, null `—` placeholder rendering, co-applicant conditional rows, CLTV/equity calculations, ROR safe-to-fund badge, read-only enforcement, data sync error state.
- **Scope OUT:** Any write operations, all other LOS tabs.
- **Impact:** MWAFCU Loan Officers — UAT readiness gate.

---

## Acceptance Criteria

**AC1: Tab load — 6 cards expanded by default**
Summary tab opens → all 6 accordion cards are visible and expanded. Print button present top-right with blue border, printer icon, label `Print`.

**AC2: Accordion collapse and expand**
Click chevron on any card → card collapses. Click again → expands. Each card collapses independently without affecting other cards.

**AC3: Application No card — all 4 fields present**
Card renders: Algebrik App #, Application Date (MM/DD/YYYY), Loan Purpose, Loan Officer. All field values match Application tab values.

**AC4: Borrower Details — single applicant**
Application has no co-applicant → 6 rows render: Name, Date of Birth, Credit Score, Marital Status, Residency Status, Total Verified Income. No co-applicant sub-header or co-applicant rows present.

**AC5: Borrower Details — co-applicant present**
Application has co-applicant → primary applicant rows render first (6 rows), followed by co-applicant sub-header with co-applicant full name, then Co-Applicant Name and Co-Applicant Credit Score rows.

**AC6: Property card — all 6 fields present**
Card renders: Property Address, Property Type, Appraised Value, First Mortgage Balance, CLTV, Available Equity. Values match Collateral tab.

**AC7: Loan Decision card — Pending default**
No decision recorded → Status displays `Pending`, Decision Date displays `—`, Final Approver displays `—`.

**AC8: Loan Decision card — Approved state**
Decision recorded → Status = `Approved`, Decision Date = MM/DD/YYYY, Final Approver = `BRE` or underwriter name as applicable.

**AC9: Loan Information card — null state**
Processing tab has no data entered → all 11 fields display `—`.

**AC10: Loan Information card — populated state**
Processing tab data entered → Credit Limit, Draw Period (e.g., `10 years`), Repayment Period, Rate Index, Margin, APR, Draw Period Payment, Repayment Period Payment, CLTV, Proposed DTI, Proposed PTI all display correct values.

**AC11: Funding Information card — null state**
Closing and funding not yet completed → all 10 fields display `—`.

**AC12: ROR badge — Rescission Period Active**
E-Sign envelope Completed → ROR Start Date and ROR Expiration Date populated. Today ≤ ROR Expiration Date → Safe to Fund field shows amber `Rescission Period Active` badge.

**AC13: ROR badge — Safe to Fund**
Today > ROR Expiration Date → Safe to Fund field shows green `Safe to Fund` badge.

**AC14: CLTV calculation**
Appraised Value = $300,000, First Mortgage Balance = $150,000, Credit Limit = $50,000 → CLTV = 66.67%. Appraised Value null → CLTV displays `—`. Credit Limit null → CLTV displays `—`.

**AC15: Available Equity calculation**
Appraised Value = $300,000, First Mortgage Balance = $150,000 → Available Equity = $150,000. Appraised Value null → Available Equity displays `—`.

**AC16: Null placeholder — all unpopulated fields**
Any field whose upstream source has not been populated displays `—`. No empty cells, no blank strings, no zeros for unpopulated fields.

**AC17: Read-only enforcement**
Attempt to interact with any field on the Summary tab → no input, dropdown, checkbox, or toggle is available. Tab contains zero editable elements.

**AC18: Credit Score — not pulled**
Credit has not been pulled for primary or co-applicant → Credit Score field displays `—` (not zero, not blank).

**AC19: Print behavior**
LO clicks Print → browser print dialog opens. All 6 accordion cards are in expanded state in the print layout. Navigation tab highlights are absent from the print output.

**AC20: Data sync error state**
Backend returns 503 on master-file load → full-width error notification renders in screen center with exact text: `"Data Sync Failure: Summary compilation tables could not be completely fetched. Refresh your browser or check session authorization connectivity."`

---

## Definition of Done

- [ ] All 20 ACs have written test cases with pass/fail criteria
- [ ] All 6 accordion cards verified for correct fields, labels, and values
- [ ] Co-applicant rows verified present/absent based on flag
- [ ] All null states display `—` — no empty strings, blanks, or zeros
- [ ] CLTV and Available Equity calculations verified including null boundary cases
- [ ] ROR badge amber/green logic verified against today's date
- [ ] Zero editable elements confirmed on the tab
- [ ] Print expand-all and nav-strip behavior verified
- [ ] Data sync error exact text verified
- [ ] QA lead sign-off before MWAFCU UAT begins

---

## Open Items

None — Summary tab is fully specced.

---

## Audit Trail Events

No separate audit events for QA — Summary tab has no state-changing actions.

---

## Error Messages

No separate error messages for QA — error message accuracy is validated against the exact text specified in the FE and BE stories.
