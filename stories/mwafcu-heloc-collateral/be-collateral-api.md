# BE: HELOC LOS — Collateral Tab API

**Spec reference:** `products/heloc/journeys/los/03-collateral.md`
**Client:** MidWest America FCU
**Engineering Group:** Backend

---

## User Story

As the HELOC LOS backend, I want to expose all Collateral tab API endpoints, enforce property details validation, coordinate all third-party vendor calls through ServiceLink (FFIEC geocoding, Tax Records, AVM, Appraisal, Flood Report, Title Work), and persist the completed collateral record, so that the application is correctly gated and routed through the collateral risk pipeline.

---

## Business Context

- **Current pain:** No HELOC collateral data model or API exists in the Algebrik platform for MWAFCU.
- **Post-implementation state:** The backend accepts and validates Property Details, serves pre-fill data from the Application tab, proxies all third-party vendor requests through ServiceLink, enforces the save gate before valuation actions, evaluates the Collateral Risk Snapshot, and commits the final collateral record on global Save.
- **Scope IN:** All 8 endpoints defined in `03-collateral.md`, server-side field validation, pre-fill data retrieval from Application tab, ServiceLink vendor proxying (FFIEC, Tax Records, AVM, Appraisal, Flood, Title), flood insurance conditional validation, Collateral Risk Snapshot evaluation, global Save gate enforcement.
- **Scope OUT:** Credit decision / CLTV underwriting engine, appraisal document generation, any other LOS tab.
- **Impact:** All MWAFCU HELOC applications.

---

## Acceptance Criteria

```
AC1: Property Details pre-fill
Given the Collateral tab is loaded for an existing application
When the frontend requests pre-fill data
Then the backend returns the following fields from the Application tab record:
  - streetAddress ← Street Address Line 1
  - city ← City
  - state ← State
  - zip ← Zip Code
  - propertyType ← Property Type (direct value match —
      SFR / Condo / PUD / Multi-Unit (2-4) / Manufactured Home / Townhouse)
  - propertyUse ← Occupancy
  - annualPropertyTax ← Annual Property Taxes
  - estimatedPropertyValue ← Estimated Value
And numberOfUnits, currentMortgageBalance, annualInsurance are returned as null
```

```
AC2: Save Property Details — POST /api/v1/collateral/save-details

Request:
{
  "applicationId": "string",
  "streetAddress": "string",
  "city": "string",
  "state": "string",         // 2-letter postal abbreviation
  "zip": "string",           // 5-digit
  "propertyType": "string",  // SFR | Condo | PUD | Multi-Unit (2-4) | Manufactured Home | Townhouse
  "propertyUse": "string",   // Primary Residence | Second Home | Investment Property
  "numberOfUnits": "string", // 1 | 2 | 3 | 4 | 5+
  "currentMortgageBalance": "number",
  "annualPropertyTax": "number",
  "annualInsurance": "number"
}

Response (success):
{
  "applicationId": "string",
  "savedAt": "ISO 8601 timestamp",
  "valuationGateStatus": "UNLOCKED"
}

Response (failure — 400):
{
  "errors": [{ "field": "string", "message": "string" }]
}

Given the backend receives the POST request
Then all 10 mandatory fields are validated server-side
And on pass, the property details record is persisted and
  the valuation gate flag is set to UNLOCKED for this applicationId
And on fail, a 400 response lists each failing field
```

```
AC3: Valuation gate enforcement
Given the valuation gate flag for an applicationId is LOCKED
When the backend receives any request to:
  POST /api/v1/collateral/order-tax-records
  POST /api/v1/collateral/fetch-avm
  POST /api/v1/collateral/order-appraisal
Then the backend rejects with 400:
  "Action Restricted: Primary property identifiers must be validated and
   saved before initiating appraisal vendor services."
```

```
AC4: FFIEC address lookup — POST /api/v1/collateral/send-ffiec-lookup

Request:
{
  "applicationId": "string",
  "streetAddress": "string",
  "city": "string",
  "state": "string",
  "zip": "string"
}

Response (success):
{
  "msaMdCode": "string",   // 5-digit MSA/MD code
  "stateCode": "string",   // 2-digit numeric FIPS state code
  "countyCode": "string",  // 3-digit numeric FIPS county code
  "censusTract": "string", // 6-digit tract number
  "incomeLevel": "string"  // Low | Moderate | Middle | Upper
}

Given the backend receives the request
Then the address is forwarded to ServiceLink FFIEC geocoding
And on success, all 5 response fields are persisted against the applicationId
  and returned to the frontend
And on failure or timeout, a structured error response is returned
```

```
AC5: Order Tax Records — POST /api/v1/collateral/order-tax-records

Request:
{
  "applicationId": "string",
  "streetAddress": "string",
  "city": "string",
  "state": "string",
  "zip": "string"
}

Response (success):
{
  "taxValue": "number",
  "valueUsedForDecision": "number",
  "completedAt": "ISO 8601 timestamp"
}

Given the valuation gate is UNLOCKED
Then the backend calls ServiceLink Tax Records
And on success, taxValue and valueUsedForDecision are persisted
And CLTV is recalculated: (loanAmount + currentMortgageBalance) ÷ valueUsedForDecision
And on failure or timeout, a structured error response is returned
```

```
AC6: Fetch AVM — POST /api/v1/collateral/fetch-avm

Request:
{
  "applicationId": "string",
  "streetAddress": "string",
  "city": "string",
  "state": "string",
  "zip": "string"
}

Response (success):
{
  "avmValue": "number",
  "valueUsedForDecision": "number",
  "completedAt": "ISO 8601 timestamp"
}

Given the valuation gate is UNLOCKED
Then the backend calls ServiceLink AVM
And on success, avmValue and valueUsedForDecision are persisted
And CLTV is recalculated
And on failure or timeout, a structured error response is returned
```

```
AC7: Order Appraisal — POST /api/v1/collateral/order-appraisal

Request:
{
  "applicationId": "string",
  "streetAddress": "string",
  "city": "string",
  "state": "string",
  "zip": "string",
  "estimatedPropertyValue": "number"
}

Response (success — order placed):
{
  "orderReference": "string",
  "status": "ordered",
  "completedAt": null
}

Response (success — appraisal complete, async callback):
{
  "orderReference": "string",
  "status": "completed",
  "appraisalValue": "number",
  "valueUsedForDecision": "number",
  "completedAt": "ISO 8601 timestamp"
}

Given the valuation gate is UNLOCKED
Then the backend initiates an appraisal order via ServiceLink
And on initial order, orderReference and status "ordered" are persisted
And when the async result is returned, appraisalValue and
  valueUsedForDecision are persisted and CLTV is recalculated
And on failure or timeout, a structured error response is returned
```

```
AC8: Order Flood Report — POST /api/v1/collateral/order-flood-report

Request:
{
  "applicationId": "string",
  "streetAddress": "string",
  "city": "string",
  "state": "string",
  "zip": "string"
}

Response (success):
{
  "floodZone": "string",         // e.g. "Zone X"
  "specialHazardArea": "string", // "Yes" | "No"
  "insuranceRequired": "string", // "Yes" | "No"
  "nfipCommunity": "string",     // e.g. "Grand Rapids, MI"
  "vendor": "ServiceLink",
  "completedAt": "ISO 8601 timestamp"
}

Given the LO clicks Order in the Flood Report panel
Then the backend calls ServiceLink Flood
And on success, all response fields are persisted against the applicationId
And the FLOOD RISK sub-card is updated:
  insuranceRequired = "No"  → FLOOD RISK = "None"
  insuranceRequired = "Yes" and all flood insurance fields completed → FLOOD RISK = "Clear"
And on failure or timeout, a structured error response is returned
```

```
AC9: Flood insurance conditional validation
Given insuranceRequired = "Yes" in the persisted Flood Report response
When the LO submits POST /api/v1/collateral/save-tab
Then the backend enforces these fields as mandatory:
  floodInsuranceProvider, policyNumber, policyExpirationDate,
  floodInsuranceCertificate (document)
And if any are missing, a 400 response lists the failing fields
Given insuranceRequired = "No"
Then these four fields are not validated
```

```
AC10: Order Title Work — POST /api/v1/collateral/order-title-work

Request:
{
  "applicationId": "string",
  "streetAddress": "string",
  "city": "string",
  "state": "string",
  "zip": "string"
}

Response (success):
{
  "ownership": "string",      // e.g. "Verified — Fee Simple"
  "openMortgages": "string",  // e.g. "None"
  "taxLiens": "string",       // e.g. "None Found"
  "easements": "string",      // e.g. "Standard Utility Easement Present"
  "milestones": [
    {
      "name": "string",   // "File Created" | "Search Initiated" |
                          //  "Records Reviewed" | "Preliminary Findings"
      "status": "string", // "completed" | "pending"
      "note": "string"
    }
  ],
  "vendor": "ServiceLink",
  "completedAt": "ISO 8601 timestamp",
  "referenceNumber": "string"
}

Given the LO clicks Order Title
Then the backend initiates a title search via ServiceLink
And on success, all response fields are persisted against the applicationId
And the TITLE RISK sub-card is updated to "Clear"
  when milestones include "Preliminary Findings" with status "completed"
And on failure or timeout, a structured error response is returned
```

```
AC11: Collateral Risk Snapshot evaluation
Given any vendor action completes or updates
When the backend evaluates the Collateral Risk Snapshot
Then:
  FLOOD RISK = "None"  when insuranceRequired = "No"
  FLOOD RISK = "Clear" when insuranceRequired = "Yes" and all
    flood insurance fields are complete
  TITLE RISK = "Clear" when "Preliminary Findings" milestone
    status = "completed"
  PROPERTY RISK resolution: see Open Item #8
And overall Snapshot status = "⚠ Pending" if any sub-card is still "Pending"
And overall Snapshot status resolves when all three sub-cards are resolved
```

```
AC12: Global Save gate — POST /api/v1/collateral/save-tab

Request:
{
  "applicationId": "string"
}

Response (success):
{
  "applicationId": "string",
  "collateralRecordId": "string",
  "savedAt": "ISO 8601 timestamp"
}

Response (failure — 400):
{
  "error": "Collateral review is incomplete. All risk checks must resolve before saving."
}

Given the backend receives the POST request
Then it checks that all three Collateral Risk Snapshot sub-cards have resolved
And if any sub-card is "Pending", returns 400 with the error message above
And if all resolved, commits all collateral data, CLTV, vendor report references,
  and flood insurance fields to the collateral record for applicationId
```

```
AC13: Document storage — Upload Document (Tax / Appraisal) and
  Upload Flood Insurance Certificate
Given the LO uploads a document via any Upload Document control
When the file is received
Then the document is stored and linked to applicationId and the record type
  (tag: tax-record | appraisal | flood-insurance-certificate)
And accepted file formats and size limits: see Open Item #5
```

---

## Definition of Done

- [ ] All 13 ACs implemented and verified
- [ ] Pre-fill returns correct Application tab field mapping including null for 3 non-pre-filled fields
- [ ] Valuation gate LOCKED/UNLOCKED enforced across all 3 valuation endpoints
- [ ] FFIEC returns all 5 fields: msaMdCode, stateCode, countyCode, censusTract, incomeLevel
- [ ] ServiceLink Tax Records, AVM, and Appraisal return value → persisted to valueUsedForDecision
- [ ] CLTV calculated as (loanAmount + currentMortgageBalance) ÷ valueUsedForDecision
- [ ] ServiceLink Flood returns all 4 data grid fields and sets FLOOD RISK sub-card
- [ ] ServiceLink Title returns all 4 data grid fields + 4 milestones and sets TITLE RISK sub-card
- [ ] Flood insurance conditional validation enforced server-side when insuranceRequired = "Yes"
- [ ] Global Save rejects with 400 if any sub-card is "Pending"
- [ ] All vendor errors return structured error responses matching Error Messages spec
- [ ] Stakeholder validation: full collateral flow tested end-to-end against MWAFCU test data

---

## Open Items

| # | Field / Section | Issue | Owner | Status |
|---|---|---|---|---|
| 5 | Document Upload | Accepted file formats and maximum file size not documented for Upload Document (Tax / Appraisal) and Upload Flood Insurance Certificate. | Tarun | Values needed |
| 6 | Value Used for Decision | When multiple valuation sources return values (e.g., Tax Records and AVM both ordered), which populates valueUsedForDecision? Precedence not documented. | Tarun | Decision needed |
| 8 | PROPERTY RISK Tile | What event or condition transitions PROPERTY RISK from "Pending" to a resolved state? BE cannot implement Snapshot gate without this. | Tarun | Clarification needed |

---

## Audit Trail Events

| Trigger | Event | Audit Tab Message |
|---------|-------|-------------------|
| Property Details saved | Property Details Saved | Property details saved by {{userName}} for application #{{applicationId}} |
| FFIEC lookup completed | FFIEC Lookup | FFIEC geocoding completed for application #{{applicationId}} — Census Tract: {{censusTract}}, Income Level: {{incomeLevel}} |
| Tax Records returned | Tax Records Retrieved | Tax records retrieved by {{userName}} for application #{{applicationId}} — Value: ${{taxValue}} |
| AVM returned | AVM Fetched | AVM value fetched via ServiceLink by {{userName}} for application #{{applicationId}} — Value: ${{avmValue}} |
| Appraisal ordered | Appraisal Ordered | Appraisal ordered via ServiceLink by {{userName}} for application #{{applicationId}} — Ref: {{orderReference}} |
| Flood report returned | Flood Report Completed | Flood report returned via ServiceLink for application #{{applicationId}} — Insurance Required: {{insuranceRequired}} |
| Title work returned | Title Work Completed | Title work returned via ServiceLink for application #{{applicationId}} — Ref: {{referenceNumber}} |
| Global Save committed | Collateral Tab Saved | Collateral tab saved by {{userName}} for application #{{applicationId}} |

---

## Error Messages

| Error Scenario | User Message |
|----------------|--------------|
| Save Property Details with mandatory field missing | Please fill all mandatory fields (*) before saving. |
| Valuation action before Property Details saved | Action Restricted: Primary property identifiers must be validated and saved before initiating appraisal vendor services. |
| Any ServiceLink vendor timeout or failure | Vendor Service Communication Failure — Please verify system parameters and reorder. |
| Global Save with Collateral Risk Snapshot sub-card Pending | Collateral review is incomplete. All risk checks must resolve before saving. |
| Document upload server error | The document could not be uploaded. Please try again. If the issue continues, contact your system administrator. |
