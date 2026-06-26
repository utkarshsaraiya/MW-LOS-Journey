# FE: HELOC LOS — Application Tab UI

**Spec reference:** `products/heloc/journeys/los/01-application.md`
**Client:** MidWest America FCU
**Engineering Group:** Frontend

---

## User Story

As a Loan Officer, I want to enter all borrower information across the Application tab of the HELOC LOS, so that I can submit a complete HELOC application for credit assessment.

---

## Business Context

- **Current pain:** No HELOC product exists in the Algebrik LOS for MWAFCU. Loan officers have no digital workflow to capture HELOC application data.
- **Post-implementation state:** LOs can enter all borrower data across 8 form sections, optionally add a co-applicant, confirm both consents, and submit to the credit assessment pipeline entirely within the LOS.
- **Scope IN:** All UI for the Application tab as defined in `products/heloc/journeys/los/01-application.md` — all 8 sections, global navigation, co-applicant tab, consent gate, and submission flow.
- **Scope OUT:** Credit report display, processing tab, any tab other than Application (01). Day-3 auto-disclosure UI (tracked separately — spec incomplete).
- **Impact:** MWAFCU Loan Officers.

---

## Acceptance Criteria

```
AC1: Global navigation
Given the LO opens the HELOC LOS Application tab
When the page loads
Then a "← Go back" link is visible (returns to main dashboard; abandons unsaved data)
And the "Primary Applicant" tab is active by default
And a "+ Add Co-Applicant" button is visible
```

```
AC2: Loan Request section
Given the Application tab is open
When the LO views the Loan Request section
Then Request Type is displayed as a locked dropdown pre-set to "HELOC" (not editable by the LO)
And Requested Amount is a mandatory numeric field
And Draw Amount is a non-mandatory numeric field
And Purpose is a mandatory dropdown with options:
  Debt Consolidation / Home Improvement / Education / Major Purchase / Other
And Channel is a mandatory dropdown pre-selected to "Direct"
  Options: Direct / Online / Branch
```

```
AC3: Personal section — field rendering
Given the Application tab is open
When the LO views the Personal section
Then these fields are displayed:
  - Search Member Details button (non-mandatory)
  - First Name (text, mandatory)
  - Middle Initial (text, non-mandatory)
  - Last Name (text, mandatory)
  - Suffix (text, non-mandatory)
  - Email Id (text, mandatory)
  - Mobile Number (masked, format (XXX) XXX-XXXX, mandatory)
  - DOB (date, MM/DD/YYYY, mandatory)
  - Citizenship (dropdown, mandatory):
    U.S. Citizen / Green Card Holder / Non-Permanent Resident
  - SSN (masked, format XXX-XX-XXXX, mandatory)
  - Mother's Maiden Name (text, non-mandatory)
  - Marital Status (dropdown, non-mandatory)
  - Member Number (text, non-mandatory)
  - DL Number (text, non-mandatory)
  - DL State (dropdown, all 50 US states + DC, non-mandatory)
  - DL Expiration Date (date, MM/DD/YYYY, non-mandatory)
```

```
AC4: ITIN conditional display
Given the Personal section is visible
When Citizenship = "Non-Permanent Resident" AND the applicant does not have an SSN
Then the ITIN masked text field is displayed
And when Citizenship is any other value, the ITIN field is hidden
```

```
AC5: Demographics section
Given the Application tab is open
When the LO views the Demographics section
  (Required for HMDA LAR filing — MWAFCU exceeds HMDA reporting threshold)
Then these mandatory fields are displayed:
  - Ethnicity (dropdown):
    Hispanic or Latino / Not Hispanic or Latino / Prefer not to say
  - Race (dropdown):
    American Indian or Alaska Native / Asian / Black or African American /
    Native Hawaiian or Other Pacific Islander / White / Prefer not to say
  - Gender (dropdown):
    Male / Female / Prefer Not to Disclose
  - Demographic Details Collected Through (dropdown):
    Face to Face Interview / Telephone / Online / Email/Fax/Mail
```

```
AC6: Ethnicity cascade
Given the Demographics section is visible
When Ethnicity = "Hispanic or Latino" is selected
Then a Sub-Ethnicity dropdown appears: Mexican / Puerto Rican / Cuban / Others
And when Sub-Ethnicity = "Others" is selected, a free-text field appears
```

```
AC7: Military Service — hidden by default
Given the Application tab is open
When the page loads
Then the Military Service section header is visible
And all Military Service sub-fields are hidden
And the header toggle switch is in the "off" state
```

```
AC8: Military Service — toggle activates section
Given the Military Service header toggle is switched on
Then Branch of Service dropdown appears (mandatory) with options:
  U.S. Army / U.S. Navy / U.S. Air Force / U.S. Marine Corps / U.S. Coast Guard /
  U.S. Space Force / Army Reserve / Army National Guard / Navy Reserve /
  Marine Corps Reserve / Air Force Reserve / Air National Guard / Coast Guard Reserve
And Status dropdown appears (mandatory) with options:
  Active Duty / Reserve or National Guard (Non-Activated) / Retired / Discharged /
  Separated from Service / Veteran / Surviving Spouse
And Military ID / VA Number text field appears (non-mandatory)
```

```
AC8a: Military Service Status = "Active Duty"
Given the Military Service toggle is on and Status = "Active Duty"
Then Service Start Date is shown (mandatory)
And Service End Date is disabled and hidden
And Expected Tour End Date is shown (non-mandatory)
And Military ID Number (DD-2) is shown (non-mandatory)
And a document upload section appears with:
  - Active Duty Orders or Military ID (DD Form 2) — mandatory
And the system surfaces an SCRA compliance flag to the LO if a match is returned
  (SCRA check runs against applicant SSN, Full Name, and Date of Birth
  against the DoD SCRA database; flag is displayed before the loan proceeds)
```

```
AC8b: Military Service Status = "Reserve or National Guard (Non-Activated)"
Given the Military Service toggle is on and Status = "Reserve or National Guard (Non-Activated)"
Then Service Start Date is shown (mandatory)
And Service End Date is shown (non-mandatory)
And Military ID Number (DD-2) is shown (non-mandatory)
And a document upload section appears with:
  - Military ID (DD Form 2) or Unit Assignment Orders — mandatory
And NO SCRA check is triggered
```

```
AC8c: Military Service Status = "Retired"
Given the Military Service toggle is on and Status = "Retired"
Then Service Start Date is shown (mandatory)
And Service End Date / Retirement Date is shown (mandatory)
And Military ID / VA Number is shown (non-mandatory)
And a document upload section appears with:
  - DD-214 or Military Retirement Orders (mandatory — either is acceptable)
  - Military Retiree Account Statement — most recent (mandatory)
  - VA Award Letter (conditional — mandatory only if VA disability compensation
    is listed as an income source)
```

```
AC8d: Military Service Status = "Discharged"
Given the Military Service toggle is on and Status = "Discharged"
Then Service Start Date is shown (mandatory)
And Service End Date / Discharge Date is shown (mandatory)
And Discharge Type dropdown is shown (mandatory) with options:
  Honorable / General Under Honorable Conditions / Other Than Honorable
And Military ID / VA Number is shown (non-mandatory)
And a document upload section appears with:
  - DD-214 (Certificate of Release/Discharge from Active Duty) — mandatory
  - VA Award Letter (conditional — mandatory only if VA disability compensation
    is listed as an income source)
```

```
AC8e: Military Service Status = "Separated from Service"
Given the Military Service toggle is on and Status = "Separated from Service"
Then Service Start Date is shown (mandatory)
And Service End Date / Separation Date is shown (mandatory)
And Military ID / VA Number is shown (non-mandatory)
And a document upload section appears with:
  - DD-214 or Separation Orders — mandatory
```

```
AC8f: Military Service Status = "Veteran"
Given the Military Service toggle is on and Status = "Veteran"
Then Service Start Date is shown (mandatory)
And Service End Date is shown (mandatory)
And Military ID / VA Number is shown (non-mandatory)
And a document upload section appears with:
  - DD-214 — mandatory
  - VA Award Letter (conditional — mandatory only if VA disability compensation
    is listed as an income source)
```

```
AC8g: Military Service Status = "Surviving Spouse"
Given the Military Service toggle is on and Status = "Surviving Spouse"
Then Branch of Service is shown (non-mandatory — deceased veteran's branch, reference only)
And Service Start Date is disabled and hidden
And Service End Date is disabled and hidden
And VA Number is shown (non-mandatory)
And a document upload section appears with:
  - VA DIC Award Letter or Dependency Benefit Statement
    (conditional — mandatory only if VA DIC or VA survivor benefit is listed as an income source)
And NO SCRA check is triggered
```

```
AC9: Housing — Current Residence section
Given the Application tab is open
When the LO views the Housing section
Then these fields are displayed:
  - Street Address Line 1 (typeahead with address search integration, mandatory)
  - Street Address Line 2 (text, non-mandatory)
  - City (text, mandatory)
  - State (dropdown, all 50 US states + DC, mandatory)
  - Zip Code (text, mandatory)
  - Current Living Arrangement (dropdown, mandatory):
    Own / Rent / Relatives or friends / Other
  - Monthly Payment (numeric, mandatory)
  - Living Here Since (date, format MM/YYYY, mandatory)
```

```
AC10: Previous Residence — conditional display
Given Living Here Since is entered
When the date indicates less than 2 years of residency at the current address
Then the Previous Residence sub-section appears with these fields (mandatory when visible):
  - Street Address Line 1 (typeahead, mandatory)
  - Street Address Line 2 (text, non-mandatory)
  - City (text, mandatory)
  - State (dropdown, all 50 + DC, mandatory)
  - Zip Code (text, mandatory)
  - Living Arrangement (dropdown, mandatory):
    Own / Rent / Relatives or friends / Other
  - Monthly Payment (numeric, mandatory)
  - Moved Out Date (date, format MM/YYYY, mandatory)
And when the date indicates 2 or more years of residency, the sub-section is hidden
```

```
AC11: Mailing Residence radio gate
Given the Housing section is visible
When the LO views the Mailing Residence sub-section
Then a radio control is shown with exactly two options:
  "Same as Current Residence" and "Use a different address"
  (one option must always be selected)
And when "Same as Current Residence":
  Address fields are auto-populated from Current Residence and made read-only
And when "Use a different address":
  Address fields are editable; Street Address Line 1, City, State, Zip Code become mandatory
```

```
AC12: Property Details section
Given the Application tab is open
When the LO views the Property Details section
Then auto-fill shortcuts are shown:
  "Same as Current" / "Same as Mailing" / "Clear"
  (Clear wipes all sub-section data immediately — no confirmation, no undo)
And these fields are displayed:
  - Street Address Line 1 (typeahead, mandatory)
  - Street Address Line 2 (text, non-mandatory)
  - City (text, mandatory)
  - State (dropdown, all 50 + DC, mandatory)
  - Zip Code (text, mandatory)
  - Property Type (dropdown, mandatory):
    SFR / Condo / PUD / Multi-Unit (2-4) / Manufactured Home / Townhouse
  - Occupancy (dropdown, mandatory):
    Primary Residence / Second Home
    [See Open Item #12 — Second Home eligibility pending Tarun confirmation]
  - Purchase Date (date, MM/DD/YYYY, mandatory)
  - Estimated Value (numeric, mandatory)
  - Mortgage Balance (numeric, mandatory)
  - Annual Property Taxes (numeric, mandatory)
  - Annual Homeowner's Insurance (numeric, mandatory)
  - Monthly HOA Dues (numeric, non-mandatory)
  - "+ Add Additional Owned Property" link (non-mandatory — maximum 2 additional properties)
```

```
AC13: Employment section — base
Given the Application tab is open
When the LO views the Employment section
Then Employment Status dropdown is shown as mandatory
  Options: Employed / Self-employed / Retired / Unemployed
And "+ Add Additional Employment" link is visible (non-mandatory, for concurrent jobs)
And "+ Add Previous Employment" link is visible (non-mandatory, for 2-year history)
```

```
AC13a: Employment Status = "Employed"
Given Employment Status = "Employed" is selected
Then these fields appear:
  - Company Name (mandatory)
  - Position / Title (mandatory)
  - Start Date (mandatory, MM/DD/YYYY)
  - Gross Monthly Income (mandatory)
  - Work Phone (optional)
And a document upload section appears with:
  - Most recent 30-day paystub (mandatory)
```

```
AC13b: Employment Status = "Self-employed"
Given Employment Status = "Self-employed" is selected
Then these fields appear:
  - Business Name (mandatory)
  - Business Type (mandatory):
    Sole Proprietor / Partnership / S-Corp / C-Corp / LLC
  - Position / Title (mandatory)
  - Ownership Percentage (mandatory)
  - Years in Business (mandatory)
  - Gross Monthly Income (mandatory)
  - Business Phone (optional)
  - Business Address (optional)
And a document upload section appears with:
  - 2 years personal federal tax returns — 1040 with all schedules (mandatory)
  - 2 years business tax returns (conditional — NOT required when Business Type = Sole Proprietor)
  - Year-to-date Profit & Loss statement (mandatory)
  - Most recent 2 months business bank statements (mandatory)
```

```
AC13c: Employment Status = "Retired"
Given Employment Status = "Retired" is selected
Then these fields appear:
  - Retirement Income Source (dropdown, mandatory):
    Social Security / Pension / IRA or 401k Distribution / Annuity / Other
  - Monthly Retirement Income (mandatory)
  - "+ Add Retirement Income Source" link (non-mandatory — appends additional source rows)
And a conditional document upload section appears:
  - SSA Award Letter or Benefit Statement
    (mandatory when source = Social Security)
  - Pension Award Letter
    (mandatory when source = Pension)
  - 1099-R or retirement account statement
    (mandatory when source = IRA or 401k Distribution)
  - Annuity contract or statement
    (mandatory when source = Annuity)
  - No document required when source = Other
```

```
AC13d: Employment Status = "Unemployed" — income source required
Given Employment Status = "Unemployed" is selected
Then at least one Income Source must be added before Submit is allowed
And an Income Source dropdown is shown with options:
  Unemployment Benefits / Social Security / Disability /
  VA Benefits / Government Assistance / Investment Income /
  Rental Income / Alimony / Child Support / Trust Income / Annuity
And "+ Add Income Source" link allows multiple sources to be added
```

```
AC13e: Unemployed — conditional sub-fields per income source
Given Employment Status = "Unemployed" and an Income Source is selected
When each source is chosen, the following sub-fields and document uploads appear:

  Unemployment Benefits:
    - Monthly Benefit Amount (mandatory)
    - Benefit End Date (mandatory)
    - Upload: Unemployment award / benefit letter

  Social Security / Disability:
    - Monthly Benefit Amount (mandatory)
    - Upload: SSA Award Letter or Benefit Statement

  VA Benefits / Government Assistance:
    - Monthly Benefit Amount (mandatory)
    - Upload: VA Award Letter or Government benefit letter

  Investment Income:
    - Monthly Income Amount (mandatory)
    - Upload: Most recent 2 years investment / brokerage statements

  Rental Income:
    - Monthly Rental Income (mandatory)
    - Rental Property Address (mandatory)
    - Upload: Lease agreement + Schedule E from most recent tax return

  Alimony:
    - Monthly Amount (mandatory)
    - End Date (mandatory)
    - Upload: Divorce decree or court order

  Child Support:
    - Monthly Amount (mandatory)
    - End Date — until child turns 18 (mandatory)
    - Upload: Court order or divorce decree

  Trust Income:
    - Monthly Distribution Amount (mandatory)
    - Upload: Trust agreement + most recent distribution statement

  Annuity:
    - Monthly Amount (mandatory)
    - Upload: Annuity contract or statement
```

```
AC14: Other Incomes section
Given the Application tab is open
When the LO views the Other Incomes section
Then the entire section is non-mandatory
And each income row contains:
  Income Source (text) / Amount (numeric) /
  Frequency (dropdown: Weekly / Bi-Weekly / Monthly, non-mandatory) / Delete link
And "+ add other income" link appends a new blank row
And the Delete link removes the row immediately
```

```
AC15: Co-applicant tab
Given the Application tab is open
When the LO clicks "+ Add Co-Applicant"
Then a co-applicant tab is instantiated alongside the Primary Applicant tab
And all 8 form sections are cloned into a parallel data structure for the co-borrower
```

```
AC16: Consent gate
Given the Application tab has all mandatory fields populated
When either "Credit Pull Consent" OR "E-Signature Consent" checkbox is unchecked
Then the Submit Application button remains blocked
And when BOTH checkboxes are checked, the Submit button becomes active
```

```
AC17: Submit validation
Given the LO clicks Submit Application
When any mandatory field in any active section is empty or invalid
Then an inline field-level validation error is shown on each failing field
And the submission is blocked until all mandatory fields pass
```

---

## Definition of Done

- [ ] All 8 form sections render with correct fields, types, and mandatory/non-mandatory states
- [ ] All conditional display rules work correctly: Military toggle with all 7 statuses, Previous Residence, Mailing radio, ITIN, all 4 Employment statuses, Retired document conditionals, Unemployed per-source conditionals, Self-employed Sole Proprietor business tax exemption
- [ ] SCRA flag surfaces correctly when Military Status = Active Duty
- [ ] Ethnicity cascade renders correctly
- [ ] Co-applicant tab clones all sections correctly
- [ ] Consent gate blocks Submit until both checkboxes checked
- [ ] Field-level inline validation triggers on Submit
- [ ] Stakeholder validation: Loan Officer can complete a full Application tab submission with real data

---

## Open Items

| # | Field / Section | Issue | Owner | Status |
|---|---|---|---|---|
| 8 | Property Type | Two issues: (1) "PUD" not in MWAFCU's documented eligible property types — confirm whether PUD is eligible. (2) Multi-Unit (2-4) exceeds documented scope — MWAFCU lists duplex only; 3-unit and 4-unit eligibility unconfirmed. | Mark Doepner / Paula Nickell | Pending confirmation |
| 11 | Property Details | MWAFCU policy requires subject property within 100 miles of a branch. Does FE need to surface a specific error message if this validation fails? | Tarun | Decision needed |
| 12 | Occupancy | "Second Home" included in dropdown but MWAFCU Member Advantage Guidelines do not explicitly confirm Second Home HELOC eligibility. | Tarun | Pending confirmation |

---

## Audit Trail Events

| Trigger | Event | Audit Tab Message |
|---------|-------|-------------------|
| LO checks Credit Pull Consent checkbox | Credit Pull Consent Acknowledged | Credit pull consent confirmed by {{userName}} for application #{{applicationId}} |
| LO checks E-Signature Consent checkbox | E-Signature Consent Acknowledged | E-signature consent confirmed by {{userName}} for application #{{applicationId}} |
| LO clicks + Add Co-Applicant | Co-Applicant Added | Co-applicant added to application #{{applicationId}} by {{userName}} |

---

## Error Messages

| Error Scenario | User Message |
|----------------|--------------|
| Mandatory field empty on Submit | Please complete all required fields before submitting. |
| Both consent checkboxes not checked | Please confirm both the credit pull consent and e-signature consent to proceed. |
| Military Service toggle on but required sub-fields empty | Please complete all required Military Service fields before submitting. |
| Mailing Residence radio not selected | Please select a mailing address option to continue. |
| Unemployed status with no income source added | Please add at least one income source before submitting. |
