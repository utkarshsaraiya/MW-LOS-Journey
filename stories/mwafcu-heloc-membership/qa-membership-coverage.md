# QA: HELOC LOS — Membership Tab Test Coverage

**Spec reference:** `products/heloc/journeys/los/02-membership.md`
**Client:** MidWest America FCU
**Engineering Group:** QA

---

## User Story

As a QA engineer, I want comprehensive test coverage for the HELOC LOS Membership tab, so that all member lookup, OFAC screening, FOM eligibility paths, membership confirmation, pipeline gate enforcement, and e-document dispatch behaviors are verified before MWAFCU UAT.

---

## Business Context

- **Current pain:** No HELOC membership verification workflow exists on the Algebrik platform for MWAFCU — this is net-new functionality with no existing regression baseline.
- **Scope IN:** E2E and functional test coverage for all behaviors defined in `02-membership.md`. Covers membership lookup (Symitar), OFAC screening (TransUnion), all 5 FOM eligibility paths, membership confirmation, co-applicant independent lookup, pipeline gate enforcement, and Synergy/DRS e-document dispatch and status polling.
- **Scope OUT:** Credit decision, underwriting, any other LOS tab. E-doc generation config (CTI values, BatchTemplateId, SmartIndexing) — blocked until received from MWAFCU.
- **Impact:** MWAFCU Loan Officers — UAT readiness gate.

---

## Acceptance Criteria

```
AC1: Membership lookup — existing member
Given a primary applicant whose SSN matches a record in the Symitar core
When the LO navigates to the Membership tab
Then the ApplicantCard shows:
  - Member Status badge: "Member" (green)
  - Member Number: populated (read-only)
  - Member Since: populated (read-only, MM/DD/YYYY format)
And the "Initiate Membership" button is not shown
```

```
AC2: Membership lookup — non-member
Given a primary applicant whose SSN has no match in the Symitar core
When the LO navigates to the Membership tab
Then the ApplicantCard shows:
  - Member Status badge: "Non-Member" (orange)
  - Member Number: "–" (hyphen placeholder)
  - Member Since: "–" (hyphen placeholder)
And the "Initiate Membership *" button is visible and active
```

```
AC3: Membership lookup — co-applicant independent
Given a co-applicant is present on the application
When the LO navigates to the Membership tab
Then a separate ApplicantCard exists for the co-applicant
And the core lookup fires independently for the co-applicant SSN
And the co-applicant card reflects their own Member / Non-Member status
And the primary applicant's result is not overwritten by the co-applicant lookup
```

```
AC4: OFAC check — clear
Given a primary applicant who returns "Clear" from the OFAC SDN check
When the Membership tab loads
Then the OFAC badge on the ApplicantCard reads exactly: "✔ OFAC Clear"
And the membership workflow is not locked
```

```
AC5: OFAC check — match
Given a primary applicant who returns "Match" from the OFAC SDN check
When the Membership tab loads
Then the OFAC badge reads exactly: "OFAC Review Required — File Locked"
And the Initiate Membership button is disabled
And the pipeline cannot advance until a compliance officer manually overrides
```

```
AC6: FOM eligibility — LIVE path
Given the LO opens the InitiateMembership dialog and selects "LIVE"
When the LO enters a zip code that falls within MWAFCU's geographic charter
  and clicks Check Eligibility
Then the Membership Group field is populated
And the Confirm Membership button becomes active
Given the zip code falls outside the charter boundary
Then the error message reads exactly:
  "Criteria provided falls outside of credit union field of membership
   charter parameters."
And Membership Group remains blank
```

```
AC7: FOM eligibility — WORK path
Given the LO selects "WORK" and enters a zip code within charter boundaries
When the LO clicks Check Eligibility
Then the Membership Group field is populated
Given the zip code is outside charter boundaries
Then the exact error message from AC6 is shown
```

```
AC8: FOM eligibility — WORSHIP path
Given the LO selects "WORSHIP" and enters a zip code and church name
When the LO clicks Check Eligibility and the zip code is within charter
Then the Membership Group field is populated
Given only zip code is entered and church name is blank
Then the Check Eligibility button is blocked or validation error shown
  (churchName is a required field for this path)
```

```
AC9: FOM eligibility — STUDY path
Given the LO selects "STUDY" and selects a university from the dropdown
  (see Open Item 6 for authorized institution list)
When the LO clicks Check Eligibility and the university is on the authorized list
Then the Membership Group field is populated
```

```
AC10: FOM eligibility — FAMILY path
Given the LO selects "FAMILY" and enters:
  - First Name *
  - Last Name *
  - Relationship to Member * (dropdown: see Open Item 7)
When the LO clicks Check Eligibility
Then the Membership Group field is populated
Given any mandatory field (first name, last name, relationship) is blank
Then Check Eligibility is blocked or shows a validation error
```

```
AC11: Confirm Membership — success
Given the Membership Group field is populated
When the LO clicks Confirm Membership
Then the backend creates the share account in Symitar
And the ApplicantCard updates to:
  - Member Status badge: "Member" (green)
  - Member Number: populated
  - Member Since: today's date (MM/DD/YYYY)
```

```
AC12: Confirm Membership — blocked when Membership Group is empty
Given the Membership Group field is blank (eligibility check not yet run)
When the LO attempts to click Confirm Membership
Then the button is either disabled or shows a validation error
And no request is sent to the backend
```

```
AC13: Pipeline gate — non-member blocks downstream advance
Given any party (primary or co-applicant) has Member Status = "Non-Member"
When the LO attempts to advance the application past the Membership tab
Then the action is blocked
And the error message reads exactly:
  "Membership verification is incomplete. All applicants must be confirmed
   Members before the loan can proceed."
Given all parties show Member Status = "Member"
Then the pipeline gate is cleared and the application can advance
```

```
AC14: E-doc dispatch — Send to Member
Given all parties are confirmed Members
When the LO clicks "Send to Member"
Then the backend dispatches the membership document packet via Synergy (DRS):
  1. Membership Application Form
  2. Account Disclosure Statement
And the dispatch status updates to "Dispatched"
And the EDoc section shows: dispatchedAt timestamp
  (Test blocked until Synergy/DRS config received — see Open Item 9)
```

```
AC15: E-doc dispatch — Sign in Branch
Given all parties are confirmed Members
When the LO clicks "Sign in Branch"
Then the backend routes the packet to the branch iPad journal email
And the dispatch status updates to "Dispatched"
  (Test blocked until journal email ID received from Erin Mason — see Open Item 8)
```

```
AC16: Document status polling — Refresh
Given a membership document packet has been dispatched
When the LO clicks the Refresh icon in the EDoc section
Then the document status table updates with current status for each document:
  "Membership Application Form"     → "Not Signed" | "Signed" | "Undelivered"
  "Account Disclosure Statement"    → "Not Signed" | "Signed" | "Undelivered"
And "Not Signed" → "Signed" transitions are also reflected via webhook
  without requiring a manual refresh
```

```
AC17: Error message — core lookup timeout
Given the Symitar core system is unavailable on page load
Then the error message reads exactly:
  "Core lookup timed out. Please check connectivity and use the manual
   Refresh tool."
And the Membership tab still loads (the error is shown in-context, not a
  full page error)
```

```
AC18: Error message — Confirm Membership core failure
Given Symitar is unavailable when the LO clicks Confirm Membership
Then the error message reads exactly:
  "We couldn't create the membership account right now. Please try again.
   If the issue continues, contact your system administrator."
And the ApplicantCard status does not update
```

```
AC19: Error message — e-sign delivery failure
Given the applicant email address is malformed or bounces
When the backend returns a delivery failure for Send to Member
Then the error message reads exactly:
  "Delivery failure: please confirm email address formatting."
```

---

## Definition of Done

- [ ] All 19 ACs have written test cases with pass/fail criteria
- [ ] Member lookup verified for primary and co-applicant independently
- [ ] OFAC clear and match states both verified; match state locks pipeline
- [ ] All 5 FOM eligibility paths (LIVE / WORK / WORSHIP / STUDY / FAMILY) have test cases (STUDY and FAMILY gated on OI-6 and OI-7)
- [ ] Confirm Membership blocked when Membership Group blank; succeeds when populated
- [ ] Pipeline gate: advance blocked with Non-Member; cleared when all parties are Members
- [ ] AC14 and AC15 (e-doc dispatch) verified only after Synergy/DRS config and journal email ID received
- [ ] AC16 (status polling) verified against Synergy webhook integration
- [ ] All error messages match exact text specified in FE and BE stories
- [ ] Happy-path E2E: LO opens Membership tab → existing member auto-verified → OFAC clear → Non-Member co-applicant → select LIVE path → Check Eligibility passes → Confirm Membership → both Members → Send to Member dispatched → doc status updated to Signed → pipeline gate cleared
- [ ] QA lead sign-off before MWAFCU UAT begins

---

## Open Items

| # | Field / Section | Issue | Owner | Status |
|---|---|---|---|---|
| 2 | Eligibility dropdown | Test cases for all 5 FOM paths cannot be fully validated until MWAFCU confirms all 5 are applicable to their Fort Wayne, Indiana charter. | Paula Nickell | Values needed |
| 3 | OFAC badge fallback | Test case for OFAC unavailability (pre-MWA-R004 live) cannot be written until fallback behavior is defined. | Paula Nickell | Values needed — MWA-R004 |
| 4 | Symitar version | All core lookup and Confirm Membership test cases blocked until Symitar version is confirmed. | Erin Mason | Blocked — MWA-R010 |
| 5 | Membership Type dropdown | Test coverage for Membership Type field cannot be finalized until valid values are provided. | Paula Nickell / Mark Doepner | Values needed |
| 6 | University dropdown (STUDY path) | AC9 cannot be finalized until the authorized institution list for MWAFCU's charter is documented. | Paula Nickell | Values needed |
| 7 | Relationship to Member dropdown (FAMILY path) | AC10 cannot be finalized until valid relationship values are documented. | Paula Nickell | Values needed |
| 8 | Sign in Branch — journal email ID | AC15 blocked until journal email ID received from Erin Mason (MWA-R026). | Erin Mason | Blocked — MWA-R026 |
| 9 | EDoc generation (Synergy/DRS) | AC14 and AC16 blocked until CTI values, BatchTemplateId, and SmartIndexing configuration received from MWAFCU / Doug Hawkins. | MWAFCU / Doug Hawkins | Blocked — values needed |

---

## Audit Trail Events

No separate audit events for QA — audit trail event accuracy is tested as part of the FE and BE story test cases.

## Error Messages

No separate error messages for QA — error message accuracy is validated against the exact text specified in FE and BE stories.
