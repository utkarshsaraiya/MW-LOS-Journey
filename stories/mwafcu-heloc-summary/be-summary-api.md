# BE: HELOC LOS — Summary Tab API

**Spec reference:** `products/heloc/journeys/los/09-summary.md`
**Client:** MidWest America FCU
**Engineering Group:** Backend

---

## User Story

As the HELOC LOS backend, I want to expose the Summary tab API endpoints — a master-file aggregator and a print buffer compiler — so that the FE can render a complete read-only snapshot of the loan file from a single response.

---

## Business Context

- **Current pain:** No HELOC LOS summary aggregation API exists on the Algebrik platform for MWAFCU.
- **Post-implementation state:** Backend compiles data from 5 upstream tabs (Application, Collateral, Processing, E-Sign, Funding) into a single master-file payload. All fields are read-only. Null values are returned explicitly so the FE can render `—` without inference.
- **Scope IN:** `GET /api/v1/summary/master-file` and `GET /api/v1/summary/stream-print-buffer` as specified in `09-summary.md`.
- **Scope OUT:** Any write operations, any other LOS tab.
- **Impact:** All MWAFCU HELOC applications.

---

## Acceptance Criteria

**AC1: Master file — GET /api/v1/summary/master-file?id={applicationId}**

Response:
```json
{
  "applicationNo": {
    "algebrikAppId": "string",
    "applicationDate": "MM/DD/YYYY | null",
    "loanPurpose": "string | null",
    "loanOfficer": "string | null"
  },
  "borrowerDetails": {
    "primary": {
      "name": "string",
      "dateOfBirth": "MM/DD/YYYY | null",
      "creditScore": "number | null",
      "maritalStatus": "string | null",
      "residencyStatus": "string | null",
      "totalVerifiedIncome": "number | null"
    },
    "coApplicant": {
      "name": "string | null",
      "creditScore": "number | null"
    }
  },
  "property": {
    "address": "string | null",
    "propertyType": "string | null",
    "appraisedValue": "number | null",
    "firstMortgageBalance": "number | null",
    "cltv": "number | null",
    "availableEquity": "number | null"
  },
  "loanDecision": {
    "finalApprover": "string | null",
    "status": "Pending | Approved | Denied | Withdrawn",
    "decisionDate": "MM/DD/YYYY | null"
  },
  "loanInformation": {
    "creditLimit": "number | null",
    "drawPeriodYears": "number | null",
    "repaymentPeriodYears": "number | null",
    "rateIndex": "string | null",
    "margin": "number | null",
    "apr": "number | null",
    "drawPeriodPayment": "number | null",
    "repaymentPeriodPayment": "number | null",
    "cltv": "number | null",
    "proposedDti": "number | null",
    "proposedPti": "number | null"
  },
  "fundingInformation": {
    "closingDate": "MM/DD/YYYY | null",
    "rorStartDate": "MM/DD/YYYY | null",
    "rorExpirationDate": "MM/DD/YYYY | null",
    "safeToFund": "boolean | null",
    "firstPaymentDate": "MM/DD/YYYY | null",
    "fundingDate": "MM/DD/YYYY | null",
    "creditLimit": "number | null",
    "cltv": "number | null",
    "dti": "number | null",
    "pti": "number | null"
  }
}
```

Data sources per section:
- `applicationNo` — Application tab record
- `borrowerDetails.primary` — Application tab record. `coApplicant` object present only when `hasCoApplicant = true`; `null` otherwise
- `property` — Collateral tab record. `cltv` = (all lien balances + creditLimit) ÷ appraisedValue; `availableEquity` = appraisedValue − all lien balances; both return `null` if appraisedValue is null
- `loanDecision` — Decision engine output. `status` defaults to `Pending` if no decision recorded
- `loanInformation` — Processing tab (Loan Calculation + Ratios sub-tabs)
- `fundingInformation` — E-Sign tab (rorStartDate, rorExpirationDate, safeToFund from completed envelope); Funding tab (closingDate, fundingDate); Processing tab (firstPaymentDate)

All null fields returned as `null` (not omitted, not empty string) so FE renders `—` uniformly.

**AC2: Print buffer — GET /api/v1/summary/stream-print-buffer?id={applicationId}**

Returns the same data structure as AC1. Response includes a `printMode: true` flag that signals the FE to apply `@media print` overrides. No additional data beyond the AC1 payload.

**AC3: Payload assembly failure**
If any upstream data service is unreachable during master-file compilation → return 503 with message: `"Data Sync Failure: Summary compilation tables could not be completely fetched. Refresh your browser or check session authorization connectivity."` Partial data must not be returned — fail fully or succeed fully.

**AC4: CLTV calculation**
`property.cltv` = (firstMortgageBalance + creditLimit) ÷ appraisedValue × 100. Returns `null` if either appraisedValue or creditLimit is null. `property.availableEquity` = appraisedValue − firstMortgageBalance. Returns `null` if appraisedValue is null.

**AC5: ROR safe-to-fund flag**
`fundingInformation.safeToFund` = `true` when today's date > rorExpirationDate. `false` when today's date ≤ rorExpirationDate. `null` when rorExpirationDate is null. Evaluated at request time (not cached).

---

## Definition of Done

- [ ] AC1: master-file returns all 6 sections; null fields returned as `null` (not omitted)
- [ ] AC1: `coApplicant` object present only when `hasCoApplicant = true`; `null` otherwise
- [ ] AC1: `loanDecision.status` defaults to `Pending` when no decision recorded
- [ ] AC2: print-buffer returns same payload with `printMode: true`
- [ ] AC3: 503 with exact message text on any upstream failure; no partial responses
- [ ] AC4: CLTV and availableEquity calculated correctly; `null` when inputs missing
- [ ] AC5: `safeToFund` evaluated at request time against today's date

---

## Open Items

None — Summary API is fully specced.

---

## Audit Trail Events

No audit trail events — Summary tab is read-only; no state-changing actions.

---

## Error Messages

| Error Scenario | User Message |
|----------------|--------------|
| Upstream data service unreachable on load | Data Sync Failure: Summary compilation tables could not be completely fetched. Refresh your browser or check session authorization connectivity. |
