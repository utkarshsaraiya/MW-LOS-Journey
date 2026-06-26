# FE: HELOC LOS — Membership Tab

**Spec reference:** `products/heloc/journeys/los/02-membership.md`
**Client:** MidWest America FCU
**Engineering Group:** Frontend

---

## User Story

As a Loan Officer, I want a fully functional Membership tab in the HELOC LOS, so that I can verify each applicant's membership status, initiate membership for non-members through the correct FOM eligibility path, and dispatch required e-documents before the application advances to underwriting.

---

## Business Context

- **Current pain:** No HELOC membership verification or initiation workflow exists on the Algebrik platform for MWAFCU.
- **Post-implementation state:** LOs can verify existing membership (auto-populated from Symitar on page load), initiate membership for non-members via a modal with 5 FOM eligibility sub-journeys, confirm membership creation, and dispatch e-document packets via Synergy (DRS). Membership status is a hard pipeline gate.
- **Scope IN:** All UI defined in `02-membership.md` — ApplicantCard (primary + co-applicant), InitiateMembership modal with all 5 eligibility paths, EDocSignature section including Send to Member and Sign in Branch dispatch, and document status tracking.
- **Scope OUT:** Credit decision, underwriting, any other LOS tab. Document generation config (CTI values, BatchTemplateId, SmartIndexing — blocked until received from MWAFCU).
- **Impact:** MWAFCU Loan Officers — membership verification gate for all HELOC applications.

---

## Acceptance Criteria

```
AC1: Page load — membership lookup and OFAC check fire automatically
Given the LO navigates to the Membership tab
When the page loads
Then the frontend calls GET /api/v1/membership/lookup for the primary applicant SSN
And if a co-applicant exists, calls it for the co-applicant SSN independently
And the frontend calls GET /api/v1/compliance/ofac-check for each applicant
And while lookups are in progress, a loading indicator is shown on each ApplicantCard
```

```
AC2: ApplicantCard — existing member
Given the core lookup returns a Member match for the primary applicant
Then the ApplicantCard displays:
  - Membership Status badge: "Member" (green)
  - Member Number: populated (read-only)
  - Member Since: populated (read-only, MM/DD/YYYY)
And the "Initiate Membership *" button is hidden entirely
```

```
AC3: ApplicantCard — non-member
Given the core lookup returns no match for the primary applicant
Then the ApplicantCard displays:
  - Membership Status badge: "Non-Member" (orange)
  - Member Number: "–" (hyphen placeholder)
  - Member Since: "–" (hyphen placeholder)
And the "Initiate Membership *" button is visible and active
```

```
AC4: ApplicantCard — OFAC clear
Given the OFAC check returns "Clear" for the primary applicant
Then the OFAC Status Badge reads exactly: "✔ OFAC Clear"
And no membership workflow actions are locked
```

```
AC5: ApplicantCard — OFAC match
Given the OFAC check returns "Match" for the primary applicant
Then the OFAC Status Badge reads exactly: "OFAC Review Required — File Locked"
And the "Initiate Membership *" button is disabled
And a visible lock state is applied to the membership processing section
```

```
AC6: Co-applicant block — conditional rendering
Given a co-applicant is present on the application
Then a separate Co-Applicant ApplicantCard renders below the primary card
With the same fields: Co-Applicant Name, SSN (masked), Membership Status Badge,
  OFAC Status Badge, Member Number, Member Since, Initiate Membership button
And the co-applicant card reflects the co-applicant's own lookup results
  independent of the primary applicant
Given no co-applicant exists on the application
Then the Co-Applicant block is not shown
```

```
AC7: Initiate Membership modal — base fields
Given the LO clicks "Initiate Membership *" on a Non-Member applicant
Then a modal dialog opens with a header card showing the applicant name
And the following base fields are present:
  - Modal Zip Code (read-only, pre-filled from application records)
  - Modal County (read-only; shows "–" if unresolved)
  - Membership Type (dropdown; pre-selected: "General" — see Open Item 5)
  - Eligibility (dropdown: LIVE / WORK / WORSHIP / STUDY / FAMILY — see Open Item 2)
  - Check Eligibility button
  - Membership Group * (read-only text field; blank until Check Eligibility succeeds)
  - Cancel button
  - Confirm Membership button (disabled until Membership Group is populated)
```

```
AC8: Initiate Membership modal — LIVE path
Given the LO selects "LIVE" from the Eligibility dropdown
Then only the "Live ZIP Code *" text input is shown
And all other eligibility-specific fields are hidden
```

```
AC9: Initiate Membership modal — WORK path
Given the LO selects "WORK" from the Eligibility dropdown
Then only the "Work ZIP Code *" text input is shown
And all other eligibility-specific fields are hidden
```

```
AC10: Initiate Membership modal — WORSHIP path
Given the LO selects "WORSHIP" from the Eligibility dropdown
Then two fields appear:
  - "Worship ZIP Code *" (text input, mandatory)
  - "Church Name *" (text input, mandatory, placeholder: "Type Here")
And all other eligibility-specific fields are hidden
```

```
AC11: Initiate Membership modal — STUDY path
Given the LO selects "STUDY" from the Eligibility dropdown
Then the "University *" dropdown appears (placeholder: "Select Here")
  with the authorized institution list (see Open Item 6)
And all other eligibility-specific fields are hidden
```

```
AC12: Initiate Membership modal — FAMILY path
Given the LO selects "FAMILY" from the Eligibility dropdown
Then four fields appear:
  - "First Name *" (text input, mandatory, placeholder: "Type Here")
  - "Last Name *" (text input, mandatory, placeholder: "Type Here")
  - "Relationship to Member *" (dropdown, mandatory, placeholder: "Select Here";
      see Open Item 7 for valid values)
  - "Email ID" (text input, non-mandatory, placeholder: "Type Here")
And all other eligibility-specific fields are hidden
```

```
AC13: Check Eligibility — success
Given the LO has entered all required fields for the selected eligibility path
When the LO clicks "Check Eligibility"
Then the Membership Group * field is auto-populated with the returned value
And the "Confirm Membership" button becomes active and clickable
```

```
AC14: Check Eligibility — failure (outside FOM charter)
Given the LO clicks "Check Eligibility" and the criteria falls outside charter
Then the Membership Group * field remains blank
And an inline error message reads exactly:
  "Criteria provided falls outside of credit union field of membership
   charter parameters."
And "Confirm Membership" remains disabled
```

```
AC15: Confirm Membership — success
Given Membership Group * is populated and the LO clicks "Confirm Membership"
Then the modal closes
And the ApplicantCard updates to:
  - Membership Status badge: "Member" (green)
  - Member Number: populated
  - Member Since: today's date (MM/DD/YYYY)
And the "Initiate Membership *" button is hidden
```

```
AC16: EDoc section — Send to Member
Given the membership workflow is complete for all parties
When the LO clicks "Send to Member"
Then the document packet (Membership Application Form + Account Disclosure Statement)
  is dispatched to the applicant's email on file via Synergy (DRS)
And the dispatch status shows: "Dispatched" with a timestamp
  (blocked pending Synergy/DRS config — see Open Item 9)
```

```
AC17: EDoc section — Sign in Branch
Given the LO clicks "Sign in Branch"
Then the packet routes to the branch iPad journal email ID
And the dispatch status shows: "Dispatched" with a timestamp
  (blocked pending journal email ID from Erin Mason — see Open Item 8)
```

```
AC18: EDoc section — document status table
Given a document packet has been dispatched
Then a status table shows each document with its current status:
  "Membership Application Form"     → "Not Signed" | "Signed" | "Undelivered"
  "Account Disclosure Statement"    → "Not Signed" | "Signed" | "Undelivered"
And clicking the Refresh icon re-polls document status
And when the applicant signs, the status updates to "Signed"
  via webhook without requiring a manual refresh
```

```
AC19: Core lookup timeout — error state
Given the Symitar core system is unavailable on page load
Then the ApplicantCard shows an inline error:
  "Core lookup timed out. Please check connectivity and use the manual Refresh tool."
And a Refresh icon is available to retry the lookup
```

---

## Definition of Done

- [ ] All 19 ACs implemented and verified
- [ ] Member lookup fires for primary and co-applicant independently on page load
- [ ] Member/Non-Member badge, Member Number, Member Since reflect correct core lookup result
- [ ] OFAC Clear and Match states both render correctly; Match state disables membership actions
- [ ] Co-applicant block renders conditionally when co-applicant is present
- [ ] Modal shows correct dynamic fields for all 5 eligibility paths (LIVE / WORK / WORSHIP / STUDY / FAMILY)
- [ ] Confirm Membership remains disabled until Membership Group is populated
- [ ] Post-confirmation: Member badge, Member Number, Member Since update; Initiate button hides
- [ ] EDoc dispatch and status table verified only after Synergy/DRS config received (Open Item 9)
- [ ] Sign in Branch verified only after journal email ID received (Open Item 8)
- [ ] All error messages match Error Messages spec exactly
- [ ] QA sign-off before MWAFCU UAT begins

---

## Open Items

| # | Field / Section | Issue | Owner | Status |
|---|---|---|---|---|
| 2 | Eligibility dropdown | Are all 5 paths (LIVE/WORK/WORSHIP/STUDY/FAMILY) applicable to MWAFCU's Fort Wayne, Indiana charter? Determines which paths are rendered in the dropdown. | Paula Nickell | Values needed |
| 3 | OFAC badge fallback | OFAC not yet enabled on MWAFCU's TransUnion account (MWA-R004). What should the badge display before OFAC is live — Pending, Not Configured, or hidden? | Paula Nickell | Values needed — MWA-R004 |
| 4 | Symitar version | Membership lookup API must align with confirmed Symitar version (2022.1 vs 2023.1). Build cannot start until confirmed. | Erin Mason | Blocked — MWA-R010 |
| 5 | Membership Type dropdown | Is "General" the correct and only value? Additional types must be confirmed before the modal is built. | Paula Nickell / Mark Doepner | Values needed |
| 6 | University dropdown (STUDY path) | Authorized institution list for MWAFCU's Fort Wayne charter not documented. Required before STUDY path can be built. | Paula Nickell | Values needed |
| 7 | Relationship to Member dropdown (FAMILY path) | Valid relationship values not documented. Required before FAMILY path can be built. | Paula Nickell | Values needed |
| 8 | Sign in Branch — journal email ID | Branch iPad journal email ID pending from Erin Mason (MWA-R026). AC17 cannot be implemented or tested until received. | Erin Mason | Blocked — MWA-R026 |
| 9 | EDoc generation (Synergy/DRS) | CTI values, BatchTemplateId, SmartIndexing config not yet received from MWAFCU (Rep: Doug Hawkins). AC16, AC17, AC18 cannot be built until received. | MWAFCU / Doug Hawkins | Blocked — values needed |

---

## Audit Trail Events

| Trigger | Event | Audit Tab Message |
|---------|-------|-------------------|
| Core lookup returns Member on page load | Membership Verified | {{applicantName}} verified as existing member (#{{memberNumber}}) on application #{{applicationId}} |
| Confirm Membership succeeds | Membership Initiated | Membership initiated for {{applicantName}} by {{userName}} on application #{{applicationId}} — Member Number: {{memberNumber}} |
| OFAC check returns Clear | OFAC Clear | OFAC check cleared for {{applicantName}} on application #{{applicationId}} |
| OFAC check returns Match | OFAC Flag | OFAC match flagged for {{applicantName}} on application #{{applicationId}} — file locked pending compliance review |
| Document packet dispatched | E-Doc Dispatched | Membership document packet dispatched via {{dispatchMethod}} by {{userName}} for application #{{applicationId}} |
| Document status transitions to Signed | E-Doc Signed | {{documentName}} signed by {{applicantName}} for application #{{applicationId}} |

---

## Error Messages

| Error Scenario | User Message |
|----------------|--------------|
| Core lookup times out on page load | Core lookup timed out. Please check connectivity and use the manual Refresh tool. |
| OFAC match detected | OFAC Review Required — File Locked. Please contact your compliance officer before proceeding. |
| FOM eligibility check fails (outside charter) | Criteria provided falls outside of credit union field of membership charter parameters. |
| Confirm Membership — core system unavailable | We couldn't create the membership account right now. Please try again. If the issue continues, contact your system administrator. |
| Pipeline gate blocks downstream advance | Membership verification is incomplete. All applicants must be confirmed Members before the loan can proceed. |
| E-sign delivery failure (email bounce) | Delivery failure: please confirm email address formatting. |
