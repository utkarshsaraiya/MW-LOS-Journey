# QA: HELOC LOS — Collateral Tab Test Coverage

**Spec reference:** `products/heloc/journeys/los/03-collateral.md`
**Client:** MidWest America FCU
**Engineering Group:** QA

---

## User Story

As a QA engineer, I want comprehensive test coverage for the HELOC LOS Collateral tab, so that all field rendering, pre-fill, conditional logic, ServiceLink vendor integrations, and save gate behaviors are verified before MWAFCU UAT.

---

## Business Context

- **Current pain:** No HELOC LOS collateral workflow exists — this is net-new functionality with no existing regression baseline.
- **Scope IN:** E2E and functional test coverage for all behaviors defined in `03-collateral.md`. Covers Property Details pre-fill, all 5 sections, FFIEC geocoding, all ServiceLink vendor integrations (Tax Records, AVM, Appraisal, Flood, Title), conditional flood insurance fields, Collateral Risk Snapshot gate, and global Save gate.
- **Scope OUT:** CLTV/underwriting decision engine, credit decision processing, any other LOS tab.
- **Impact:** MWAFCU Loan Officers — UAT readiness gate.

---

## Acceptance Criteria

```
AC1: Property Details pre-fill from Application tab
Given an application where the Application tab has been completed
When the LO navigates to the Collateral tab
Then the following fields are pre-populated correctly:
  - Street Address ← Application: Street Address Line 1
  - City ← Application: City
  - State ← Application: State
  - ZIP ← Application: Zip Code
  - Property Type ← Application: Property Type (direct value match)
  - Property Use / Occupancy ← Application: Occupancy
  - Annual Property Tax ← Application: Annual Property Taxes
And in the Property Valuation section:
  - Estimated Property Value ← Application: Estimated Value
And Number of Units, Current Mortgage Balance, and Annual Insurance are blank
And all pre-filled fields are editable
```

```
AC2: Property Details section renders with all fields and correct input types
Given the Collateral tab is opened
When the page loads
Then all 10 Property Details fields are present with correct types:
  - Street Address * (text input)
  - City * (text input)
  - State * (text input / dropdown)
  - ZIP * (text input)
  - Property Type * (dropdown: SFR / Condo / PUD / Multi-Unit (2-4) /
      Manufactured Home / Townhouse)
  - Property Use / Occupancy * (dropdown: Primary Residence / Second Home /
      Investment Property)
  - Number of Units (dropdown: 1 / 2 / 3 / 4 / 5+)
  - Current Mortgage Balance * (numeric input with comma separators)
  - Annual Property Tax * (text input)
  - Annual Insurance * (text input)
And Save Property Details button is present (blue, white disk save icon,
  bottom-right of form)
```

```
AC3: Mandatory field validation on Save Property Details
Given the LO clicks Save Property Details with all mandatory fields empty
Then each empty mandatory field shows an inline validation error
And the red-italic row beneath the button reads exactly:
  "Please fill all mandatory fields (*) before saving."
And the save is blocked
Given the LO fills all mandatory fields and clicks Save Property Details
Then the save succeeds and no validation errors are shown
```

```
AC4: Property Valuation section locked before Save Property Details
Given Property Details has NOT been saved
When the Property Valuation section is visible
Then the yellow alert banner reads exactly:
  "⚠ Save Property Details first to enable valuations."
And Order Tax Records, Fetch AVM Value, and Order Appraisal are all disabled
  and non-interactive (clicks have no effect)
Given Property Details HAS been saved
Then the yellow alert banner is removed
And all three valuation action buttons are interactive
```

```
AC5: Property Profile — auto-population and FFIEC button
Given Property Details has been saved
When the Property Profile section is visible
Then the Property Address Display Box (read-only, grey background) shows:
  "{Street Address}, {City}, {State}, {ZIP}
   Type: {Property Type}"
And the Send Address to FFIEC button is present with:
  Globe icon, label "Send Address to FFIEC",
  subtext "Send the property address to retrieve census and geographic data"
```

```
AC5a: FFIEC response — all 5 fields populate correctly
Given the LO clicks Send Address to FFIEC and ServiceLink returns successfully
Then the following 5 read-only fields populate in Property Profile:
  - MSA/MD Code (5-digit)
  - State Code (2-digit numeric FIPS)
  - County Code (3-digit numeric FIPS)
  - Census Tract (6-digit)
  - Income Percentile / Level (Low / Moderate / Middle / Upper)
Given the FFIEC API fails or times out
Then all 5 fields remain blank
And the error message reads exactly:
  "We couldn't retrieve census and geographic data right now. Please try again.
   If the issue continues, contact your system administrator."
```

```
AC6: Property Valuation section — field rendering and CLTV badge
Given Property Valuation section is unlocked
Then the following are present:
  - Estimated Property Value * (numeric input)
  - Valuation Date * (date picker, MM/DD/YYYY)
  - Value Used for Decision * (read-only; blank on load)
  - CLTV Badge (soft light-blue rounded badge, format: "CLTV: XX.X%")
And Value Used for Decision remains blank until at least one
  valuation source (Tax Records, AVM, or Appraisal) returns a result
And the CLTV Badge recalculates when Value Used for Decision updates
```

```
AC7: Valuation Strategy — 3 cards render with correct labels, vendors, and buttons
Given the Property Valuation section is unlocked
Then Card 1 (Property Tax) shows:
  subtitle "Order official tax records from county assessor",
  vendor ServiceLink,
  "Order Tax Records" button (download icon),
  "Upload Document" link (upload icon)
And Card 2 (AVM) shows:
  subtitle "Automated valuation when tax assessment is insufficient",
  vendor ServiceLink,
  "Fetch AVM Value" button (magnifying glass icon)
And Card 3 (Appraisal) shows:
  subtitle "Request professional appraisal when AVM is insufficient",
  vendor ServiceLink,
  "Order Appraisal" button (clipboard icon),
  "Upload Document" link (upload icon)
```

```
AC8: Valuation order actions — state transitions on success
Given the LO clicks Order Tax Records
When ServiceLink returns a tax value
Then the Tax card transitions to a data display state
And Value Used for Decision is auto-populated
And CLTV Badge recalculates
Given the LO clicks Fetch AVM Value
When ServiceLink returns an AVM value
Then the AVM card transitions to a data display state
And Value Used for Decision is auto-populated
And CLTV Badge recalculates
Given the LO clicks Order Appraisal
When ServiceLink returns the appraisal result
Then the Appraisal card transitions to a data display state
And Value Used for Decision is auto-populated
And CLTV Badge recalculates
```

```
AC9: Additional Services — Flood Report initial and completed states
Given Flood Report has not been ordered
Then the "Order" button (document icon) is shown
Given the LO clicks "Order" and ServiceLink responds successfully
Then the button transitions to a green "✔ Completed" badge
And the following read-only metadata appears:
  Vendor: ServiceLink | Completed: {timestamp}
And the data grid shows all 4 fields:
  Flood Zone | Special Hazard Area | Insurance Required | NFIP Community
And "View Report" (eye icon) and "Reorder" (circular arrows icon) appear
```

```
AC9a: Flood Report — conditional fields when Insurance Required = Yes
Given the Flood Report data grid shows "Insurance Required → Yes"
Then the following 4 mandatory fields appear beneath the data grid:
  - Flood Insurance Provider * (text input)
  - Policy Number * (text input)
  - Policy Expiration Date * (date picker, MM/DD/YYYY)
  - Upload Flood Insurance Certificate * (file upload)
And the global Save is blocked until all 4 fields are completed
Given "Insurance Required → No"
Then all 4 conditional fields are hidden
```

```
AC10: Additional Services — Title Work initial and completed states
Given Title Work has not been ordered
Then the "Order Title" button (document icon) is shown
Given the LO clicks "Order Title" and ServiceLink responds successfully
Then the button transitions to a green "✔ Completed" badge
And a green sub-header reads: "Preliminary Title Findings Available"
And read-only metadata appears:
  Vendor: ServiceLink | Completed: {timestamp} | Ref: {reference number}
And the vertical milestone tracker shows 4 green-checkmark nodes in order:
  [✔] File Created — "Title file opened with vendor"
  [✔] Search Initiated — "Property records being pulled"
  [✔] Records Reviewed — "Examiner reviewing chain of title"
  [✔] Preliminary Findings — "Summary available for review"
And the data grid shows all 4 fields:
  Ownership | Open Mortgages | Tax Liens | Easements
And "View Preliminary Commitment" (eye icon) and "Reorder" (circular arrows icon) appear
```

```
AC11: Collateral Risk Snapshot — tile rendering and badge states
Given the Collateral Risk Snapshot section is visible
Then three tiles are shown: PROPERTY RISK | TITLE RISK | FLOOD RISK
And FLOOD RISK shows "None" (green) when Insurance Required = No
And FLOOD RISK shows "Clear" (green) when Insurance Required = Yes
  and all flood insurance fields are completed
And TITLE RISK shows "Clear" (green) when Preliminary Findings
  milestone is completed
And the Snapshot Condition Status Badge (top-right) shows "⚠ Pending" (orange)
  when any tile is still "Pending"
```

```
AC12: Global footer Save button — blocked until all risk sub-cards resolve
Given any sub-card in Collateral Risk Snapshot shows "Pending"
When the LO clicks the global footer Save button
Then the Save is blocked
And the error message reads exactly:
  "Collateral review is incomplete. All risk checks must resolve before saving."
Given all sub-cards have resolved (no tile shows "Pending")
Then the global footer Save button is active and clicking it saves successfully
```

```
AC13: Vendor API failure — error message display
Given the LO triggers any ServiceLink vendor action
  (Order Tax Records, Fetch AVM, Order Appraisal, Order Flood, Order Title)
When ServiceLink times out or returns an error
Then the error message reads exactly:
  "Vendor Service Communication Failure — Please verify system parameters and reorder."
And the card or panel reverts to its pre-order state (Order button re-enabled)
```

```
AC14: CLTV calculation accuracy
Given Estimated Property Value = $340,000
And Current Mortgage Balance = $200,000
And Loan Amount = $50,000
And Value Used for Decision = $340,000
Then CLTV Badge displays: "CLTV: 73.5%"
  (calculated as ($50,000 + $200,000) ÷ $340,000 = 73.5%)
```

---

## Definition of Done

- [ ] All 14 base ACs and sub-ACs (AC5a, AC9a) have written test cases with pass/fail criteria
- [ ] Pre-fill verified: all 7 fields from Application tab populate correctly; 3 non-pre-filled fields are blank
- [ ] Property Type dropdown validated against canonical values: SFR / Condo / PUD / Multi-Unit (2-4) / Manufactured Home / Townhouse
- [ ] Valuation gate tested: all 3 valuation buttons non-functional before Save Property Details; functional after
- [ ] FFIEC response: all 5 fields verified (MSA/MD Code, State Code, County Code, Census Tract, Income Level)
- [ ] CLTV formula verified: (loanAmount + currentMortgageBalance) ÷ valueUsedForDecision
- [ ] Flood conditional fields: appear only when Insurance Required = Yes; hidden when No
- [ ] Title milestone tracker: all 4 nodes render in correct sequence
- [ ] Collateral Risk Snapshot gate: global Save blocked while any tile is Pending
- [ ] All vendor failure states show exact error message text per spec
- [ ] Happy-path E2E: LO opens Collateral tab → verifies pre-fill → completes missing fields → saves Property Details → runs FFIEC → orders Tax Records / AVM / Flood / Title → all sub-cards resolve → global Save succeeds
- [ ] All error messages match Error Messages spec from FE and BE stories exactly
- [ ] QA lead sign-off before MWAFCU UAT begins

---

## Open Items

| # | Field / Section | Issue | Owner | Status |
|---|---|---|---|---|
| 5 | Document Upload | Test cases for accepted file formats and maximum file size cannot be finalized until formats and size limits are documented. | Tarun | Blocked — values needed |
| 6 | Value Used for Decision | Test cases for precedence when multiple valuation sources return values (Tax Records + AVM both ordered) cannot be finalized until precedence rule is documented. | Tarun | Blocked — decision needed |
| 8 | PROPERTY RISK Tile | Test cases for PROPERTY RISK sub-card resolution cannot be finalized until the trigger condition is documented. | Tarun | Blocked — clarification needed |

---

## Audit Trail Events

No separate audit events for QA — audit trail event accuracy is tested as part of the FE and BE story test cases.

## Error Messages

No separate error messages for QA — error message accuracy is validated against the exact text specified in FE and BE stories.
