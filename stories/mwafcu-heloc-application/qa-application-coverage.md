# QA: HELOC LOS — Application Tab Test Coverage

**Spec reference:** `products/heloc/journeys/los/01-application.md`
**Client:** MidWest America FCU
**Engineering Group:** QA

---

## User Story

As a QA engineer, I want comprehensive test coverage for the HELOC LOS Application tab, so that all functional, conditional, and validation behaviors are verified before MWAFCU UAT.

---

## Business Context

- **Current pain:** No HELOC LOS exists in the platform — this is net-new functionality with no existing regression baseline.
- **Scope IN:** E2E and functional test coverage for all behaviors defined in `products/heloc/journeys/los/01-application.md`. Covers all 8 form sections, all conditional display rules, consent gate, member lookup, co-applicant flow, and submit validation.
- **Scope OUT:** Credit decision processing, any tab beyond Application (01).
- **Impact:** MWAFCU Loan Officers — UAT readiness gate.

---

## Acceptance Criteria

```
AC1: All 8 sections render on load
Given a new HELOC Application tab is opened
When the page loads
Then all 8 sections (Loan Request, Personal, Demographics, Military Service, Housing,
  Property Details, Employment, Other Incomes) are present with correct fields
```

```
AC2: Mandatory field validation on Submit
Given the LO clicks Submit with all mandatory fields empty
When the Submit action fires
Then every empty mandatory field shows an inline validation error
And the submission is blocked
```

```
AC3: Request Type is locked to HELOC
Given the Application tab is open
When the LO attempts to change the Request Type dropdown
Then the field is not editable and retains "HELOC"
```

```
AC4: Channel defaults to Direct
Given the Application tab is opened fresh
When the page loads
Then the Channel dropdown is pre-selected to "Direct"
```

```
AC5: Military Service toggle — off state hides all sub-fields
Given the Application tab is open
When the Military Service toggle is OFF
Then no Military Service sub-fields are visible
```

```
AC5a: Military Service Status = "Active Duty"
Given the toggle is ON and Status = "Active Duty"
Then Service Start Date is mandatory
And Service End Date is hidden and disabled
And Expected Tour End Date is shown and optional
And Active Duty Orders or Military ID document upload is mandatory
And an SCRA flag is surfaced if a match is returned from the DoD SCRA database
```

```
AC5b: Military Service Status = "Reserve or National Guard (Non-Activated)"
Given the toggle is ON and Status = "Reserve or National Guard (Non-Activated)"
Then Service Start Date is mandatory
And Service End Date is shown and non-mandatory
And Military ID or Unit Assignment Orders document upload is mandatory
And NO SCRA flag is triggered
```

```
AC5c: Military Service Status = "Retired"
Given the toggle is ON and Status = "Retired"
Then Service Start Date and Service End Date / Retirement Date are mandatory
And DD-214 or Military Retirement Orders is mandatory
And Military Retiree Account Statement is mandatory
And VA Award Letter is required only when VA disability compensation is listed as income
```

```
AC5d: Military Service Status = "Discharged"
Given the toggle is ON and Status = "Discharged"
Then Service Start Date, Service End Date, and Discharge Type are mandatory
And Discharge Type options are:
  Honorable / General Under Honorable Conditions / Other Than Honorable
And DD-214 is mandatory
And VA Award Letter is required only when VA disability compensation is listed as income
```

```
AC5e: Military Service Status = "Separated from Service"
Given the toggle is ON and Status = "Separated from Service"
Then Service Start Date and Service End Date / Separation Date are mandatory
And DD-214 or Separation Orders is mandatory
```

```
AC5f: Military Service Status = "Veteran"
Given the toggle is ON and Status = "Veteran"
Then Service Start Date and Service End Date are mandatory
And DD-214 is mandatory
And VA Award Letter is required only when VA disability compensation is listed as income
```

```
AC5g: Military Service Status = "Surviving Spouse"
Given the toggle is ON and Status = "Surviving Spouse"
Then Branch of Service is non-mandatory
And Service Start Date and Service End Date are hidden and disabled
And VA DIC Award Letter is required only when VA survivor benefit is listed as income
And NO SCRA check is triggered
```

```
AC6: Ethnicity cascade
Given the Demographics section is visible
When Ethnicity = "Hispanic or Latino" is selected
Then Sub-Ethnicity dropdown appears
When Sub-Ethnicity = "Others" is selected
Then a free-text field appears
```

```
AC7: Previous Residence conditional display
Given the Housing section is visible
When "Living Here Since" is set to a date within the last 2 years
Then the Previous Residence sub-section appears with all its fields
When "Living Here Since" is set to a date 2 or more years ago
Then the Previous Residence sub-section is hidden
```

```
AC8: Mailing Residence radio gate
Given the Housing section is visible
When "Same as Current Residence" is selected
Then mailing address fields are auto-populated from Current Residence and made read-only
When "Use a different address" is selected
Then mailing address fields are editable and Street Address Line 1, City, State, Zip Code are mandatory
```

```
AC9: Property Details auto-fill shortcuts
Given the Property Details section is visible
When "Same as Current" is selected
Then address fields populate from Current Residence
When "Same as Mailing" is selected
Then address fields populate from Mailing Residence
When "Clear" is activated
Then all Property Details address fields are wiped immediately with no undo
```

```
AC10: Employment Status = "Employed" — conditional rendering and validation
Given Employment Status = "Employed" is selected
Then Company Name, Position/Title, Start Date, Gross Monthly Income are shown and mandatory
And Work Phone is shown and optional
And the 30-day paystub upload is shown and mandatory
And Submit is blocked if any mandatory items are missing
```

```
AC10a: Employment Status = "Self-employed" — conditional rendering and validation
Given Employment Status = "Self-employed" is selected
Then Business Name, Business Type, Position/Title, Ownership Percentage, Years in Business,
  Gross Monthly Income are mandatory
And Business Phone and Business Address are optional
And 1040, P&L, and 2-month bank statement uploads are mandatory
And business tax return upload is mandatory UNLESS Business Type = "Sole Proprietor"
And Submit is blocked if any mandatory items are missing
```

```
AC10b: Employment Status = "Retired" — conditional document upload
Given Employment Status = "Retired" is selected
When Retirement Income Source = "Social Security"
Then SSA Award Letter or Benefit Statement upload is mandatory
When Retirement Income Source = "Pension"
Then Pension Award Letter upload is mandatory
When Retirement Income Source = "IRA or 401k Distribution"
Then 1099-R or retirement account statement upload is mandatory
When Retirement Income Source = "Annuity"
Then Annuity contract or statement upload is mandatory
When Retirement Income Source = "Other"
Then no document upload is required
And "+ Add Retirement Income Source" appends a new source row correctly
```

```
AC10c: Employment Status = "Unemployed" — income source required and per-source validation
Given Employment Status = "Unemployed"
When the LO attempts to Submit without any Income Source added
Then Submit is blocked with a validation error
And for each Income Source added, all mandatory sub-fields and document uploads for that source
  are validated before Submit is allowed
And "+ Add Income Source" appends additional income source rows correctly
```

```
AC10d: Self-employed — Sole Proprietor business tax return exemption
Given Employment Status = "Self-employed" and Business Type = "Sole Proprietor"
When the LO does not upload a business tax return
Then Submit is not blocked by the missing business tax return
Given Business Type = any other value (Partnership / S-Corp / C-Corp / LLC)
When the LO does not upload a business tax return
Then Submit is blocked
```

```
AC11: ITIN conditional display
Given the Personal section is visible
When Citizenship = "Non-Permanent Resident" and SSN is blank
Then the ITIN field is displayed
When Citizenship is any other value
Then the ITIN field is hidden
```

```
AC12: Co-applicant tab
Given the Application tab is open
When the LO clicks "+ Add Co-Applicant"
Then a co-applicant tab appears
And all 8 sections are cloned for the co-applicant
And mandatory field validations apply to the co-applicant sections
```

```
AC13: Consent gate
Given all mandatory fields are populated
When either consent checkbox is unchecked
Then Submit Application is blocked
When both consent checkboxes are checked
Then Submit Application becomes active
```

```
AC14: Member lookup — match found
Given the LO clicks "Search Member Details"
When a valid SSN or Application ID that exists in CU core system records is entered
Then member accounts and last-90-day applications are returned and the form auto-populates
```

```
AC15: Member lookup — no match
Given the LO clicks "Search Member Details"
When an SSN or Application ID with no match is entered
Then form fields remain empty and no error message is thrown
```

---

## Definition of Done

- [ ] All 15 base ACs and all per-status sub-ACs have written test cases with pass/fail criteria
- [ ] Regression suite covers all conditional display rules: all 7 Military statuses, Previous Residence, Mailing radio, ITIN, all 4 Employment statuses, Retired document conditionals, Unemployed per-source conditionals, Self-employed Sole Proprietor exemption
- [ ] Happy-path E2E: LO completes all 8 sections → checks both consents → clicks Submit → application created and credit pull initiated
- [ ] Co-applicant E2E: LO adds co-applicant → completes sections → submits → co-applicant stored correctly
- [ ] Member lookup covered for match and no-match scenarios
- [ ] SCRA flag test: Active Duty status triggers SCRA check; Surviving Spouse and Reserve/NG (Non-Activated) do not
- [ ] All validation error messages match Error Messages spec from FE and BE stories
- [ ] QA lead sign-off before MWAFCU UAT begins

---

## Open Items

| # | Field / Section | Issue | Owner | Status |
|---|---|---|---|---|
| 8 | Property Type | Test cases for PUD eligibility and Multi-Unit (3-4 units) cannot be finalized until MWAFCU eligibility is confirmed. | Mark Doepner / Paula Nickell | Blocked — pending confirmation |
| 12 | Occupancy | Test cases for Second Home occupancy cannot be finalized until MWAFCU eligibility is confirmed. | Tarun | Blocked — pending confirmation |

---

## Audit Trail Events

No separate audit events for QA — audit trail event accuracy is tested as part of the FE and BE story test cases.

## Error Messages

No separate error messages for QA — error message accuracy is validated as part of FE and BE story test cases.
