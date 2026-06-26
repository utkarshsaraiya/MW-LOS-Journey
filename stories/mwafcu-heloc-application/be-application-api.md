# BE: HELOC LOS — Application Data API

**Spec reference:** `products/heloc/journeys/los/01-application.md`
**Client:** MidWest America FCU
**Engineering Group:** Backend

---

## User Story

As the HELOC LOS backend, I want to receive, validate, and persist the Application tab payload, expose a member lookup endpoint, and initiate a hard credit pull on submission, so that the application is correctly routed to the credit assessment pipeline.

---

## Business Context

- **Current pain:** No HELOC application data model or API exists in the Algebrik platform for MWAFCU.
- **Post-implementation state:** The backend accepts all Application tab data, persists it, serves member lookup from the CU core system, enforces consent gate at the API level, initiates a hard credit pull on submission, and validates all conditional employment and military service requirements server-side.
- **Scope IN:** Application create/save API, member lookup API, server-side field validation, consent gate enforcement, co-applicant data structure, employment and military document upload handling, SCRA check trigger for Active Duty, hard credit pull initiation.
- **Scope OUT:** Credit decision/BRE logic, CLTV calculation, processing tab, any downstream tab. Day-3 auto-disclosure (tracked separately — spec incomplete). Housing expense BRE override (no confirmed MWAFCU source — tracked separately).
- **Impact:** All MWAFCU HELOC applications.

---

## Acceptance Criteria

```
AC1: Application create endpoint
Given the LO submits a complete Application tab payload
When the backend receives the POST request
Then all mandatory fields are validated server-side
And on pass, the application is persisted with a unique applicationId
And on fail, a 400 response is returned listing the failing field(s)
```

```
AC2: Application draft save
Given the LO has partially filled out the Application tab
When a save is triggered (mechanism TBD — see Open Item #18)
Then the partial application data is persisted without triggering mandatory field validation
```

```
AC3: Member lookup endpoint
Given the LO triggers a member lookup with an SSN or Application ID
When the backend receives the request
Then the CU core system is queried and all accounts for the matching member are returned
And all applications from the last 90 days for that member are returned
And when no match is found, an empty result is returned (not an error)
```

```
AC4: Consent gate enforced at API level
Given the Submit payload is received
When Credit Pull Consent = false OR E-Signature Consent = false
Then the backend rejects the submission with a 400 error
And no credit pull is initiated
```

```
AC5: Hard credit pull on submission
Given the application passes all validations and both consents are confirmed
When the backend processes the Submit action
Then a hard credit inquiry is initiated for the primary applicant's SSN
  following the existing Algebrik credit pull integration
And if a co-applicant is present, a hard credit inquiry is initiated for the co-applicant's SSN
```

```
AC6: Co-applicant data structure
Given the Submit payload includes a co-applicant
When the backend processes the request
Then co-applicant data is stored as a parallel borrower structure linked to the same applicationId
And all mandatory field validations apply to the co-applicant's required fields
```

```
AC7: Request Type locked to HELOC
Given the Application payload is received
When the Request Type field is present
Then the backend enforces Request Type = "HELOC" and rejects any other value
```

```
AC8: Employment — server-side validation by status
Given the Employment section is included in the payload

When Employment Status = "Employed":
  Then Company Name, Position/Title, Start Date, and Gross Monthly Income are mandatory
  And at least one paystub document must be attached

When Employment Status = "Self-employed":
  Then Business Name, Business Type, Position/Title, Ownership Percentage,
    Years in Business, and Gross Monthly Income are mandatory
  And 1040, P&L, and 2-month bank statement documents are mandatory
  And business tax return document is mandatory UNLESS Business Type = "Sole Proprietor"

When Employment Status = "Retired":
  Then Retirement Income Source and Monthly Retirement Income are mandatory
  And the following document is mandatory based on the selected source:
    - Social Security → SSA Award Letter or Benefit Statement
    - Pension → Pension Award Letter
    - IRA or 401k Distribution → 1099-R or retirement account statement
    - Annuity → Annuity contract or statement
    - Other → no document required

When Employment Status = "Unemployed":
  Then at least one Income Source must be present
  And for each Income Source, all sub-fields documented as mandatory must be populated
  And the corresponding document upload must be present for each source
```

```
AC8a: Military Service — server-side validation by status
Given the Military Service toggle is on and the payload is received

When Status = "Active Duty":
  Then Branch of Service and Service Start Date are mandatory
  And Service End Date must not be present in the payload
  And Active Duty Orders or Military ID (DD Form 2) document must be attached
  And the backend triggers an SCRA check against applicant SSN, Full Name, and DOB
    (DoD SCRA database, dmdc.osd.mil — see Open Item #22 for integration method)
  And if a match is returned, an SCRA flag is included in the response for the FE to display

When Status = "Reserve or National Guard (Non-Activated)":
  Then Branch of Service and Service Start Date are mandatory
  And Military ID (DD Form 2) or Unit Assignment Orders document must be attached
  And NO SCRA check is triggered

When Status = "Retired":
  Then Branch of Service, Service Start Date, and Service End Date / Retirement Date are mandatory
  And DD-214 or Military Retirement Orders document must be attached
  And Military Retiree Account Statement document must be attached
  And VA Award Letter is mandatory only if VA disability compensation is listed as an income source

When Status = "Discharged":
  Then Branch of Service, Service Start Date, Service End Date, and Discharge Type are mandatory
  And Discharge Type must be one of:
    Honorable / General Under Honorable Conditions / Other Than Honorable
  And DD-214 document must be attached
  And VA Award Letter is mandatory only if VA disability compensation is listed as an income source

When Status = "Separated from Service":
  Then Branch of Service, Service Start Date, and Service End Date / Separation Date are mandatory
  And DD-214 or Separation Orders document must be attached

When Status = "Veteran":
  Then Branch of Service, Service Start Date, and Service End Date are mandatory
  And DD-214 document must be attached
  And VA Award Letter is mandatory only if VA disability compensation is listed as an income source

When Status = "Surviving Spouse":
  Then Service Start Date and Service End Date must not be present in the payload
  And VA DIC Award Letter is mandatory only if VA DIC or survivor benefit is listed as income
  And NO SCRA check is triggered
```

```
AC9: Document storage
Given any employment or military document is uploaded
When the document is received
Then the document is stored and linked to the applicationId and the specific record
And the document type is tagged appropriately
  (e.g., paystub, 1040, P&L, bank-statement, award-letter, dd-214, active-duty-orders)
  [See Open Item #20 — storage system and accepted formats not documented]
```

```
AC10: CLTV inputs stored
Given the Property Details section includes Estimated Value and Mortgage Balance
When the application is persisted
Then both values are stored as-is for downstream CLTV calculation
  (CLTV calculation itself is not part of this story)
```

---

## Definition of Done

- [ ] Application create endpoint returns applicationId on success and field-level errors on failure
- [ ] Member lookup queries CU core system and returns accounts + last-90-day applications, or empty on no match
- [ ] Consent gate enforced server-side
- [ ] Hard credit pull initiates via existing Algebrik integration for primary applicant (and co-applicant if present)
- [ ] Employment validation enforces all 4 status types including Sole Proprietor business tax exemption and Unemployed per-source requirements
- [ ] Military validation enforces all 7 status types including SCRA trigger for Active Duty
- [ ] Documents stored and tagged by type
- [ ] Stakeholder validation: full application flow tested end-to-end with real data against MWAFCU member records

---

## Open Items

| # | Field / Section | Issue | Owner | Status |
|---|---|---|---|---|
| 11 | Property Details | 100-mile branch proximity — should BE validate at submission (requires branch location data), at underwriting, or not at all? | Tarun | Decision needed before implementation |
| 18 | Application Save | Save mechanism (auto-save vs. manual save vs. no draft save) is not documented. | Tarun | Decision needed before implementation |
| 20 | Document Upload | Accepted file formats, maximum file size, and storage system for employment and military documents not documented. | Shauna Ginas | Values needed |
| 22 | SCRA Integration | SCRA check (DoD SCRA database, dmdc.osd.mil) when Status = Active Duty — is this a direct API call from Algebrik or routed through an existing compliance service? | Tarun | Decision needed before implementation |

---

## Audit Trail Events

| Trigger | Event | Audit Tab Message |
|---------|-------|-------------------|
| Application persisted successfully | Application Created | Application #{{applicationId}} created by {{userName}} |
| Submit triggers hard credit pull | Credit Pull Initiated | Hard credit inquiry initiated for {{borrowerName}} (SSN: {{maskedSSN}}) on application #{{applicationId}} |
| Credit pull response received | Credit Pull Completed | Credit report received for {{borrowerName}} on application #{{applicationId}} |
| LO performs member lookup | Member Lookup | Member lookup performed by {{userName}} using {{lookupType}} (SSN/Application ID) on application #{{applicationId}} |
| SCRA check returns a match | SCRA Flag | SCRA match returned for {{borrowerName}} on application #{{applicationId}} — LO notified before proceeding |

---

## Error Messages

| Error Scenario | User Message |
|----------------|--------------|
| Mandatory field missing in submitted payload | Please complete all required fields before submitting. |
| Consent not confirmed in payload | Please confirm both the credit pull consent and e-signature consent to proceed. |
| Hard credit pull API times out | We couldn't initiate the credit inquiry right now. Please wait a moment and try again. If the issue continues, contact your system administrator. |
| Hard credit pull API returns error | The credit inquiry could not be completed. Please try again. If the issue continues, contact your system administrator. |
| Member lookup service unavailable | Member lookup is unavailable right now. Please enter the applicant's information manually. |
| Application save fails (server error) | The application could not be saved due to a system error. Please try again. If the issue continues, contact your system administrator. |
