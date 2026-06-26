---
product: heloc
section: journeys/los
file: 01-application
owner: Utkarsh Saraiya
status: draft
last-updated: 2026-06-15
---

# LOS Tab 01 — Application

## Purpose

The Application tab is the LO's primary data-entry screen for a new HELOC file. It captures the complete borrower profile across eight sections — loan request parameters, personal identity, demographics, military service, housing history, subject property collateral, employment, and supplementary income — and enforces a consent gate before submitting for credit pull and pipeline routing.

A `+ Add Co-Applicant` tab at the top optionally instantiates a parallel data structure replicating all sections for a co-borrower.

---

## Sections

- LoanRequestSection
- PersonalInfoSection
- DemographicsSection
- MilitaryServiceSection *(hidden until section header toggle is activated)*
- HousingSection
- PropertyDetailsSection
- EmploymentSection
- OtherIncomesSection

---

## Fields

### Global Navigation

| Element | Type | Required | Notes |
|---|---|---|---|
| ← Go back | Link | Non-Mandatory | Returns LO to main dashboard; abandons unsaved application data |
| Primary Applicant tab | Tab | Mandatory (active state) | Default view on load |
| + Add Co-Applicant | Button | Non-Mandatory | Instantiates parallel borrower field structure for co-borrower |

### Loan Request

| Field | Type | Required | Notes |
|---|---|---|---|
| Request Type | Dropdown | Mandatory | Locked to "HELOC"; drives downstream underwriting and document workflows |
| Requested Amount | Numeric | Mandatory | Total credit limit the borrower is applying for |
| Draw Amount | Numeric | Non-Mandatory | Initial draw amount taken at account opening; amount is decided at closing |
| Purpose | Dropdown | Mandatory | Options: Debt Consolidation / Home Improvement / Education / Major Purchase / Other |
| Channel | Dropdown | Mandatory | Pre-selected to "Direct". Options: Direct / Online / Branch |

### Personal

| Field | Type | Required | Notes |
|---|---|---|---|
| Search Member Details | Button | Non-Mandatory | Optional lookup customer by SSN or Application ID; auto-populates all accounts of the user from existing CU member records and applications from the last 90 days |
| First Name | Text | Mandatory | Legal first name |
| Middle Initial | Text | Non-Mandatory | Middle name or initial |
| Last Name | Text | Mandatory | Legal last name |
| Suffix | Text | Non-Mandatory | Jr., III, etc. |
| Email Id | Text | Mandatory | Used for e-disclosures and e-signing workflows |
| Mobile Number | Masked Text | Mandatory | Format: (XXX) XXX-XXXX |
| DOB | Date | Mandatory | Format: MM/DD/YYYY; confirms legal age of majority |
| Citizenship | Dropdown | Mandatory | Options: U.S. Citizen / Green Card Holder / Non-Permanent Resident |
| SSN | Masked Text | Mandatory | Format: XXX-XX-XXXX; required to process hard credit inquiry |
| ITIN | Masked Text | Conditional | Individual Taxpayer Identification Number; displayed when Citizenship = Non-Permanent Resident and applicant does not have an SSN |
| Mother's Maiden Name | Text | Non-Mandatory | Secondary identity verification |
| Marital Status | Dropdown | Non-Mandatory | |
| Member Number | Text | Non-Mandatory | Applicant's credit union account ID |
| DL Number | Text | Non-Mandatory | Driver's license number |
| DL State | Dropdown | Non-Mandatory | All 50 US states + DC; individual values not enumerated in documentation |
| DL Expiration Date | Date | Non-Mandatory | Format: MM/DD/YYYY; verifies identification validity |

### Demographics

*Required for HMDA LAR filing. MWAFCU exceeds the HMDA reporting threshold.*

| Field | Type | Required | Notes |
|---|---|---|---|
| Ethnicity | Dropdown | Mandatory | Options: Hispanic or Latino / Not Hispanic or Latino / Prefer not to say. Selecting "Hispanic or Latino" auto-generates Sub-Ethnicity dropdown (Mexican / Puerto Rican / Cuban / Others); selecting "Others" auto-generates a free-text field |
| Race | Dropdown | Mandatory | Options: American Indian or Alaska Native / Asian / Black or African American / Native Hawaiian or Other Pacific Islander / White / Prefer not to say |
| Gender | Dropdown | Mandatory | Options: Male / Female / Prefer Not to Disclose |
| Demographic Details Collected Through | Dropdown | Mandatory | Options: Face to Face Interview/Telephone/ Online / (Email/Fax/Mail) |

### Military Service *(fields visible only when section header toggle is ON)*

#### Base Fields

| Field | Type | Required | Notes |
|---|---|---|---|
| Header Toggle Switch | Toggle | Non-Mandatory | Off by default; activating it enables mandatory validation on all sub-fields |
| Branch of Service | Dropdown | Mandatory if toggle active | Options: U.S. Army / U.S. Navy / U.S. Air Force / U.S. Marine Corps / U.S. Coast Guard / U.S. Space Force / Army Reserve / Army National Guard / Navy Reserve / Marine Corps Reserve / Air Force Reserve / Air National Guard / Coast Guard Reserve |
| Status | Dropdown | Mandatory if toggle active | Options: Active Duty / Reserve or National Guard (Non-Activated) / Retired / Discharged / Separated from Service / Veteran / Surviving Spouse |
| Service Start Date | Date | Mandatory if toggle active, unless Status = Surviving Spouse | Format: MM/DD/YYYY; hidden/disabled when Status = Surviving Spouse |
| Service End Date | Date | Conditional — see per-status rules | Format: MM/DD/YYYY; disabled and hidden when Status = Active Duty; Non-Mandatory when Status = Reserve or National Guard (Non-Activated); Mandatory for Retired / Discharged / Separated from Service / Veteran |
| Military ID / VA Number | Text | Non-Mandatory | DoD ID card number for Active Duty / Reserve / National Guard; VA claim number for Veterans, Retired, and Surviving Spouses |

#### When Status = "Active Duty"

| Field | Type | Required | Notes |
|---|---|---|---|
| Branch of Service | Dropdown | Mandatory | Must include Space Force |
| Service Start Date | Date | Mandatory | Date of enlistment or commissioning |
| Service End Date | — | Disabled/Hidden | Applicant is currently serving |
| Expected Tour End Date | Date | Non-Mandatory | URLA Section 7; gives underwriter context on near-term change of income |
| Military ID Number (DD-2) | Text | Non-Mandatory | DoD-issued military ID card number |

Document uploads:

| Document | Required |
|---|---|
| Active Duty Orders or Military ID (DD Form 2) | Mandatory |

**Compliance trigger:** When Status = Active Duty, system must automatically run an SCRA database check against the applicant's SSN, Full Name, and Date of Birth using the DoD SCRA database (dmdc.osd.mil). If an SCRA match is returned, surface a flag to the LO before the loan proceeds. SCRA entitles the servicemember to a 6% interest rate cap on pre-service debts; new HELOC advances originating while on active duty are NOT subject to the SCRA cap.

#### When Status = "Reserve or National Guard (Non-Activated)"

| Field | Type | Required | Notes |
|---|---|---|---|
| Branch of Service | Dropdown | Mandatory | |
| Service Start Date | Date | Mandatory | Date of initial enlistment into Reserve/NG |
| Service End Date | Date | Non-Mandatory | Contract expiration date if known |
| Military ID Number (DD-2) | Text | Non-Mandatory | |

Document uploads:

| Document | Required |
|---|---|
| Military ID (DD Form 2) or Unit Assignment Orders | Mandatory |

**Note:** Non-activated Reserve and National Guard members are NOT protected by SCRA — no SCRA check required.

#### When Status = "Retired"

| Field | Type | Required | Notes |
|---|---|---|---|
| Branch of Service | Dropdown | Mandatory | |
| Service Start Date | Date | Mandatory | Date of initial entry into active service |
| Service End Date / Retirement Date | Date | Mandatory | Effective date of military retirement |
| Military ID / VA Number | Text | Non-Mandatory | VA claim number if receiving VA disability compensation |

Document uploads:

| Document | Required | Notes |
|---|---|---|
| DD-214 or Military Retirement Orders | Mandatory | Either document is acceptable |
| Military Retiree Account Statement (most recent) | Mandatory | Verifies current monthly retirement pay; used as income for DTI |
| VA Award Letter | Conditional | Required only if VA disability compensation is listed as an income source |

**Note:** Military retirement pay should be captured in Employment → Retired or Other Incomes. The Military section document upload does not replace the income verification requirement.

#### When Status = "Discharged"

| Field | Type | Required | Notes |
|---|---|---|---|
| Branch of Service | Dropdown | Mandatory | |
| Service Start Date | Date | Mandatory | |
| Service End Date / Discharge Date | Date | Mandatory | Effective date of discharge |
| Discharge Type | Dropdown | Mandatory | Options: Honorable / General Under Honorable Conditions / Other Than Honorable |
| Military ID / VA Number | Text | Non-Mandatory | VA claim number if receiving VA benefits post-discharge |

Document uploads:

| Document | Required |
|---|---|
| DD-214 (Certificate of Release/Discharge from Active Duty) | Mandatory |
| VA Award Letter | Conditional — Required only if VA disability compensation is listed as an income source |

**Note:** Honorable and General Under Honorable Conditions are eligible for VA benefits; Other Than Honorable may disqualify the applicant from VA programs. HELOC credit decision is based on income and creditworthiness, not discharge characterization.

#### When Status = "Separated from Service"

| Field | Type | Required | Notes |
|---|---|---|---|
| Branch of Service | Dropdown | Mandatory | |
| Service Start Date | Date | Mandatory | |
| Service End Date / Separation Date | Date | Mandatory | Effective date of separation |
| Military ID / VA Number | Text | Non-Mandatory | |

Document uploads:

| Document | Required |
|---|---|
| DD-214 or Separation Orders | Mandatory |

#### When Status = "Veteran"

| Field | Type | Required | Notes |
|---|---|---|---|
| Branch of Service | Dropdown | Mandatory | |
| Service Start Date | Date | Mandatory | |
| Service End Date | Date | Mandatory | Date of discharge or separation from final period of service |
| Military ID / VA Number | Text | Non-Mandatory | VA claim number if receiving VA disability compensation |

Document uploads:

| Document | Required | Notes |
|---|---|---|
| DD-214 | Mandatory | |
| VA Award Letter | Conditional | Required only if VA disability compensation is listed as an income source |

#### When Status = "Surviving Spouse"

| Field | Type | Required | Notes |
|---|---|---|---|
| Branch of Service | Dropdown | Non-Mandatory | Deceased veteran's branch; reference only — applicant did not serve |
| Service Start Date | Date | Disabled/Hidden | Applicant did not serve; field is non-applicable |
| Service End Date | Date | Disabled/Hidden | Applicant did not serve; field is non-applicable |
| VA Number | Text | Non-Mandatory | VA claim number for DIC or other survivor benefit |

Document uploads:

| Document | Required | Notes |
|---|---|---|
| VA DIC Award Letter or Dependency Benefit Statement | Conditional | Required only if VA DIC or other VA survivor benefit is listed as an income source |

**Note:** SCRA does NOT apply to surviving spouses. If DIC payments are listed as income, they should also be captured in Employment → Unemployed → Income Source = VA Benefits / Government Assistance.

### Housing — Current Residence

| Field | Type | Required | Notes |
|---|---|---|---|
| Street Address Line 1 | Typeahead | Mandatory | Address search integration |
| Street Address Line 2 | Text | Non-Mandatory | Unit / apt / suite |
| City | Text | Mandatory | |
| State | Dropdown | Mandatory | All 50 US states + DC |
| Zip Code | Text | Mandatory | |
| Current Living Arrangement | Dropdown | Mandatory | Options: Own / Rent / Relatives or friends / Other |
| Monthly Payment | Numeric | Mandatory | Current monthly housing overhead |
| Living Here Since | Date | Mandatory | Format: MM/YYYY; used to calculate baseline residency tenure |

### Housing — Previous Residence *(fields visible only when Living Here Since indicates residency under 2 years)*

| Field | Type | Required | Notes |
|---|---|---|---|
| Street Address Line 1 | Typeahead | Mandatory if section visible | Prior address |
| Street Address Line 2 | Text | Non-Mandatory | Unit / apt / suite |
| City | Text | Mandatory if section visible | |
| State | Dropdown | Mandatory if section visible | All 50 US states + DC |
| Zip Code | Text | Mandatory if section visible | |
| Living Arrangement | Dropdown | Mandatory if section visible | Options: Own / Rent / Relatives or friends / Other |
| Monthly Payment | Numeric | Mandatory if section visible | Prior housing overhead |
| Moved Out Date | Date | Mandatory if section visible | Format: MM/YYYY |

### Housing — Mailing Residence

| Field | Type | Required | Notes |
|---|---|---|---|
| Same as Current / Use a different address | Radio | Mandatory | Single radio control (no duplicate checkbox); one option must be selected; "Use a different address" activates field-level validation below |
| Street Address Line 1 | Typeahead | Mandatory if separate address | Read-only and auto-populated if "Same as Current Residence" selected |
| Street Address Line 2 | Text | Non-Mandatory | |
| City | Text | Mandatory if separate address | |
| State | Dropdown | Mandatory if separate address | All 50 US states + DC |
| Zip Code | Text | Mandatory if separate address | |

### Property Details — Subject Property

| Field | Type | Required | Notes |
|---|---|---|---|
| Same as Current / Same as Mailing / Clear | Radio + Link | Non-Mandatory | Shortcuts to auto-fill address from Housing section; Clear wipes the sub-section |
| Street Address Line 1 | Typeahead | Mandatory | Collateral asset location |
| Street Address Line 2 | Text | Non-Mandatory | Unit modifiers |
| City | Text | Mandatory | |
| State | Dropdown | Mandatory | All 50 US states + DC |
| Zip Code | Text | Mandatory | |
| Property Type | Dropdown | Mandatory | Options: SFR / Condo / PUD / Multi-Unit (2-4) / Manufactured Home / Townhouse |
| Occupancy | Dropdown | Mandatory | Options: Primary Residence / Second Home *(Investment Property not eligible for HELOC per MWAFCU policy)*; 3-day right of rescission applies to Primary Residence only — second home eligibility subject to MWAFCU confirmation (see Open Item #12) |
| Purchase Date | Date | Mandatory | Format: MM/DD/YYYY; logs original acquisition date |
| Estimated Value | Numeric | Mandatory | Initial estimated market value of the property; required for CLTV calculation |
| Mortgage Balance | Numeric | Mandatory | Existing first-lien balance; critical input for automated CLTV calculation |
| Annual Property Taxes | Numeric | Mandatory | Annual property tax obligation; used for affordability calculation |
| Annual Homeowner's Insurance | Numeric | Mandatory | Annual insurance premium; used for affordability calculation |
| Monthly HOA Dues | Numeric | Non-Mandatory | Monthly homeowners association fees if applicable |
| + Add Additional Owned Property | Link | Non-Mandatory | Appends a new blank collateral detail block; maximum 2 additional properties allowed |

### Employment — Current

| Field | Type | Required | Notes |
|---|---|---|---|
| Employment Status | Dropdown | Mandatory | Options: Employed / Self-employed / Retired / Unemployed |
| + Add Additional Employment | Link | Non-Mandatory | Adds a concurrent employment block |
| + Add Previous Employment | Link | Non-Mandatory | Adds prior employment block for continuous 2-year history |

#### When Employment Status = "Employed"

| Field | Type | Required | Notes |
|---|---|---|---|
| Company Name | Text | Mandatory | |
| Position / Title | Text | Mandatory | |
| Start Date | Date | Mandatory | Format: MM/DD/YYYY |
| Gross Monthly Income | Numeric | Mandatory | |
| Work Phone | Text | Non-Mandatory | |

Document uploads:

| Document | Required |
|---|---|
| Most recent 30-day paystub | Mandatory |

#### When Employment Status = "Self-employed"

| Field | Type | Required | Notes |
|---|---|---|---|
| Business Name | Text | Mandatory | |
| Business Type | Dropdown | Mandatory | Options: Sole Proprietor / Partnership / S-Corp / C-Corp / LLC |
| Position / Title | Text | Mandatory | |
| Ownership Percentage | Numeric | Mandatory | |
| Years in Business | Numeric | Mandatory | |
| Gross Monthly Income | Numeric | Mandatory | |
| Business Phone | Text | Non-Mandatory | |
| Business Address | Text | Non-Mandatory | |

Document uploads:

| Document | Required | Notes |
|---|---|---|
| 2 years personal federal tax returns (1040 with all schedules) | Mandatory | |
| 2 years business tax returns | Conditional | Not required for Sole Proprietors |
| Year-to-date Profit & Loss statement | Mandatory | |
| Most recent 2 months business bank statements | Mandatory | |

#### When Employment Status = "Retired"

| Field | Type | Required | Notes |
|---|---|---|---|
| Retirement Income Source | Dropdown | Mandatory | Options: Social Security / Pension / IRA or 401k Distribution / Annuity / Other |
| Monthly Retirement Income | Numeric | Mandatory | |
| + Add Retirement Income Source | Link | Non-Mandatory | Allows multiple sources to be added |

Document uploads (conditional on Retirement Income Source selection):

| Document | Required When |
|---|---|
| Social Security Award Letter or Benefit Statement | Retirement Income Source = Social Security |
| Pension Award Letter | Retirement Income Source = Pension |
| 1099-R or retirement account statement | Retirement Income Source = IRA or 401k Distribution |
| Annuity contract or statement | Retirement Income Source = Annuity |

#### When Employment Status = "Unemployed"

At least one Income Source must be added (mandatory).

| Income Source Option | Sub-Fields | Document Upload |
|---|---|---|
| Unemployment Benefits | Monthly Benefit Amount (M), Benefit End Date (M) | Unemployment award / benefit letter |
| Social Security / Disability | Monthly Benefit Amount (M) | SSA Award Letter or Benefit Statement |
| VA Benefits / Government Assistance | Monthly Benefit Amount (M) | VA Award Letter or Government benefit letter |
| Investment Income | Monthly Income Amount (M) | Most recent 2 years investment / brokerage statements |
| Rental Income | Monthly Rental Income (M), Rental Property Address (M) | Lease agreement + Schedule E from most recent tax return |
| Alimony | Monthly Amount (M), End Date (M) | Divorce decree or court order |
| Child Support | Monthly Amount (M), End Date — until child turns 18 (M) | Court order or divorce decree |
| Trust Income | Monthly Distribution Amount (M) | Trust agreement + most recent distribution statement |
| Annuity | Monthly Amount (M) | Annuity contract or statement |

*(M = Mandatory when that income source is selected)*

+ Add Income Source link allows multiple sources to be added.

### Other Incomes *(entire section non-mandatory; repeating rows)*

| Field | Type | Required | Notes |
|---|---|---|---|
| Income Source | Text | Non-Mandatory | e.g. Investment, Pension |
| Amount | Numeric | Non-Mandatory | Periodic cash receipt value |
| Frequency | Dropdown | Non-Mandatory | Options: Weekly / Bi-Weekly / Monthly |
| Delete | Link | Non-Mandatory | Removes the row immediately |
| + add other income | Link | Non-Mandatory | Appends a new blank row |

### Footer / Submission

| Field | Type | Required | Notes |
|---|---|---|---|
| Credit Pull Consent Checkbox | Checkbox | Mandatory | LO confirms applicant consented to credit pull; hard gate — Submit is blocked until checked |
| E-Signature Consent Checkbox | Checkbox | Mandatory | LO confirms applicant consented to electronic signature for HELOC documents; hard gate — Submit is blocked until checked |
| Submit Application | Button | Mandatory action gate | Triggers final validation scan across all mandatory fields in all active sections; on pass, routes to credit assessment pipeline and initiates hard credit pull |

---

## Business logic

1. **Request Type locked** — always "HELOC"; cannot be changed by the LO. Determines downstream doc and underwriting routing.
2. **Channel defaults to "Direct"** — editable if needed. Options: Direct / Online / Branch.
3. **Co-applicant tab** — `+ Add Co-Applicant` clones all eight sections into a parallel data structure for a co-borrower.
4. **Military Service conditional** — section is hidden until the header toggle is switched on. Activating it makes Branch and Status mandatory. Service Start Date is mandatory for all statuses except Surviving Spouse (hidden/disabled). Service End Date visibility and mandatory status varies by Status: disabled/hidden for Active Duty; non-mandatory for Reserve or National Guard (Non-Activated); mandatory for Retired / Discharged / Separated from Service / Veteran; hidden/disabled for Surviving Spouse. Status = Active Duty triggers an automatic SCRA database check (DoD SCRA database, dmdc.osd.mil) against applicant SSN, Full Name, and DOB. Status = Discharged adds a mandatory Discharge Type dropdown (Honorable / General Under Honorable Conditions / Other Than Honorable). Status = Active Duty adds a non-mandatory Expected Tour End Date field. Each status requires specific document uploads (Active Duty Orders / DD-214 / Military Retirement Orders / Retiree Account Statement / VA Award Letter / VA DIC Letter — see per-status field tables).
4a. **Prior residence conditional** — Previous Residence sub-section is displayed when "Living Here Since" indicates the applicant has resided at the current address for less than 2 years.
5. **Ethnicity cascade** — selecting "Hispanic or Latino" auto-generates a Sub-Ethnicity dropdown (Mexican / Puerto Rican / Cuban / Others); selecting "Others" within Sub-Ethnicity auto-generates a free-text field.
6. **Mailing Residence radio gate** — one option must be active. "Same as Current Residence" auto-populates fields and makes them read-only. "Use a different address" opens fields and triggers mandatory validation on Street Address 1, City, State, and Zip.
7. **Subject Property auto-fill shortcuts** — radio options populate address from Current Residence or Mailing Residence. `Clear` wipes all sub-section data with no undo.
8. **Employment Status conditional fields** — selecting each status auto-generates a distinct field set and document upload requirements:
   - **Employed:** Company Name, Position/Title, Start Date, Gross Monthly Income, Work Phone (optional) + 30-day paystub upload.
   - **Self-employed:** Business Name, Business Type, Position/Title, Ownership %, Years in Business, Gross Monthly Income, Business Phone/Address (optional) + 1040s, business tax returns (not for Sole Proprietors), P&L, and 2-month bank statements.
   - **Retired:** Retirement Income Source dropdown (Social Security / Pension / IRA or 401k Distribution / Annuity / Other) + Monthly Retirement Income + conditional document upload per source selected. Multiple sources allowed via "+ Add Retirement Income Source".
   - **Unemployed:** At least one Income Source required (Unemployment Benefits / Social Security/Disability / VA Benefits / Investment Income / Rental Income / Alimony / Child Support / Trust Income / Annuity); each source has its own mandatory sub-fields and document upload. Multiple sources allowed via "+ Add Income Source".
9. **Consent gate** — the Submit button is blocked until both consent checkboxes are checked by the LO: credit pull consent and e-signature consent.
10. **Submit validation** — all mandatory fields across all active sections must be populated before the payload is dispatched.
11. **Housing expense override (MWAFCU)** — the Monthly Payment field is collected but ignored for DTI calculation. MWAFCU's BRE defaults to the credit bureau tradeline housing expense regardless of the stated monthly payment.

---

## API calls

| Endpoint | Trigger | Notes |
|---|---|---|
| Member lookup (CU core system) | `[Search Member Details]` button | Optional lookup by SSN or Application ID; queries CU core system and auto-populates all accounts and applications from the last 90 days for the matching member |
| Hard credit pull | `[Submit Application]` after consent checked | Initiates credit assessment pipeline; hard inquiry against applicant SSN. Follow existing Algebrik credit pull integration. |

---

## Code reference - TBD

- Component: `heloc-lo-portal/src/components/form-sections/`
  - `LoanRequestSection`
  - `PersonalInfoSection`
  - `DemographicsSection`
  - `MilitaryServiceSection`
  - `HousingSection`
  - `PropertyDetailsSection`
  - `EmploymentSection`
  - `OtherIncomesSection`

---

## Error states

- **Mandatory field empty on submit** — inline field-level validation error; submission blocked.
- **Consent checkbox unchecked** — Submit button disabled or validation toast shown.
- **Military Service toggle on, sub-fields empty** — section-level validation error on submit.
- **Mailing Residence radio unselected** — section blocks submission until one option is chosen.
- **Member lookup no match** — fields remain empty; LO enters data manually, no error thrown.
- **Subject Property `Clear` action** — wipes sub-section silently; no undo; LO must re-enter data.

---

## Open Items

| # | Field / Section | Issue | Owner | Status |
|---|---|---|---|---|
| 5 | Purpose (Loan Request) | "Cashout" is present as a dropdown option but is not in the documented HELOC purpose set (Debt Consolidation / Home Improvement / Purchase of a New Home / Other). Needs confirmation from Mark Doepner or Paula Nickell on whether Cashout is a valid HELOC purpose for MWAFCU. | Mark Doepner / Paula Nickell | Pending confirmation |
| 6 | Citizenship (Personal) | "Non-Resident Alien" is present as a dropdown option but is not in the documented POS values (U.S. Citizen / Green Card Holder / Non-Permanent Resident). MWAFCU confirmed they collect international addresses and phones — confirm whether Non-Resident Alien is a valid citizenship classification for HELOC applicants. | Paula Nickell | Pending confirmation |
| 7 | Demographics section | HMDA applicability to HELOC needs explicit confirmation from Paula. The MWAFCU HMDA scope documentation references Fixed Home Equity / 2nd Mortgage only. At ~120 HELOCs/yr MWAFCU exceeds the HMDA reporting threshold — confirm whether demographics collection on the HELOC application tab is required for HMDA LAR filing. | Paula Nickell | Pending confirmation |
| 8 | Property Type (Property Details) | Three issues against MWAFCU Member Advantage Guidelines 06/01/26 eligible types (single-family, manufactured, condo, townhouse, duplex): (1) "PUD" is not in the documented eligible list — unconfirmed whether it covers townhouse. (2) "Multi-Unit (2-4)" exceeds documented scope; MWAFCU lists duplex only — 3-unit and 4-unit eligibility is unconfirmed. (3) "Townhouse" is explicitly in MWAFCU's eligible list but is absent from the dropdown and does not clearly map to any current option. | Mark Doepner / Paula Nickell | Pending confirmation |
| 9 | Business Logic / API Calls (Application) | Day-3 HELOC auto-disclosure logic (MWA-R024, confirmed 04/15/26) is entirely absent from the spec. MWAFCU requires generic HELOC pre-disclosures to auto-send on day 3 via email trigger without manual branch action — this was Katie Tannehill's explicit compliance requirement (branches were missing the manual disclosure deadline). No mention in Business Logic or API Calls sections. | Shauna Ginas (Algebrik) | Missing — must be added |
| 10 | Business Logic item 11 (Application) | The housing expense BRE override attributed to MWAFCU ("BRE defaults to credit bureau tradeline housing expense, ignoring stated Monthly Payment for DTI") is not documented in any MWAFCU source — not in BRE setup doc, not in meeting notes (04/15–06/03), not in loan policies. Cannot be attributed to MWAFCU without a traceable source. Either confirm with MWAFCU or remove the MWAFCU attribution. | Paula Nickell / Mark Doepner | Pending confirmation — source or remove |
| 11 | Property Details — Subject Property | MWAFCU policy (Member Advantage Guidelines 06/01/26) requires the subject property to be within 100 miles of a MWAFCU branch. The spec captures the property address but contains no validation rule, business logic item, or field-level note for this constraint. | Shauna Ginas (Algebrik) | Missing — must be added |
| 12 | Occupancy (Property Details) | "Second Home" is included as a valid occupancy type but MWAFCU's Member Advantage Guidelines 06/01/26 list eligible property types (single-family, manufactured, condo, townhouse, duplex) without explicitly confirming Second Home occupancy eligibility for HELOC. Confirm whether second homes are in scope. | Paula Nickell | Pending confirmation |
