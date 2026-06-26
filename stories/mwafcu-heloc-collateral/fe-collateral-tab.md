# FE: HELOC LOS — Collateral Tab

**Spec reference:** `products/heloc/journeys/los/03-collateral.md`
**Client:** MidWest America FCU
**Engineering Group:** Frontend

---

## User Story

As a Loan Officer, I want a fully functional Collateral tab in the HELOC LOS, so that I can document the subject property, order valuations and third-party verifications, and review the aggregated collateral risk profile before advancing the application.

---

## Business Context

- **Current pain:** No HELOC LOS collateral workflow exists on the Algebrik platform for MWAFCU.
- **Post-implementation state:** LOs can enter property details (pre-filled from the Application tab), order tax records / AVM / appraisal (all via ServiceLink), trigger FFIEC geocoding for HMDA + CRA compliance, order flood and title reports (via ServiceLink), and view a consolidated Collateral Risk Snapshot.
- **Scope IN:** All UI defined in `03-collateral.md` — Property Details, Property Profile, Property Valuation, Additional Services (Flood + Title), and Collateral Risk Snapshot.
- **Scope OUT:** CLTV/underwriting decision engine, credit decision processing, any other LOS tab.
- **Impact:** MWAFCU Loan Officers — collateral intake gate for all HELOC applications.

---

## Acceptance Criteria

```
AC0: Property Details pre-fill from Application tab
Given the LO navigates to the Collateral tab for an application
  where the Application tab has been completed
When the Collateral tab loads
Then the following Property Details fields are pre-populated from the Application tab:
  - Street Address (from Application: Street Address Line 1)
  - City (from Application: City)
  - State (from Application: State)
  - ZIP (from Application: Zip Code)
  - Property Type (from Application: Property Type — direct value match, no mapping needed)
  - Property Use / Occupancy (from Application: Occupancy)
  - Annual Property Tax (from Application: Annual Property Taxes)
And in the Property Valuation section:
  - Estimated Property Value is pre-populated from Application: Estimated Value
And the following fields are NOT pre-filled and must be entered by the LO:
  - Number of Units
  - Current Mortgage Balance
  - Annual Insurance
And all pre-filled fields remain editable in the Collateral tab
```

```
AC1: Property Details section renders with all fields and correct input types
Given the Collateral tab is opened
When the page loads
Then the Property Details section displays all 10 fields:
  - Street Address * (text input)
  - City * (text input)
  - State * (text input / dropdown, 2-letter postal abbreviation)
  - ZIP * (text input)
  - Property Type * (dropdown: SFR / Condo / PUD / Multi-Unit (2-4) / Manufactured Home / Townhouse)
  - Property Use / Occupancy * (dropdown: Primary Residence / Second Home / Investment Property)
  - Number of Units (dropdown: 1 / 2 / 3 / 4 / 5+)
  - Current Mortgage Balance * (numeric input with comma separators)
  - Annual Property Tax * (text input, placeholder: "Enter annual tax")
  - Annual Insurance * (text input, placeholder: "Enter annual insurance")
And a "Save Property Details" button is present
  (blue, white disk save icon, bottom-right of the form block)
```

```
AC2: Mandatory field validation on Save Property Details
Given the LO clicks Save Property Details with one or more mandatory (*) fields empty
Then all empty mandatory fields show inline validation errors
And a red-italic text row beneath the button reads:
  "Please fill all mandatory fields (*) before saving."
And the save is blocked until all mandatory fields are populated
```

```
AC3: Property Valuation section is locked until Property Details is saved
Given Property Details has NOT been saved
When the Property Valuation section renders
Then a yellow alert banner with an exclamation triangle icon reads:
  "⚠ Save Property Details first to enable valuations."
And Order Tax Records, Fetch AVM Value, and Order Appraisal buttons are all disabled
Given Property Details HAS been saved successfully
Then the yellow alert banner is removed
And all three valuation action buttons become interactive
```

```
AC4: Property Profile — auto-population, FFIEC button, and response fields
Given Property Details has been saved
When the Property Profile section is visible
Then the Property Address Display Box (read-only, grey background) shows:
  "{Street Address}, {City}, {State}, {ZIP}
   Type: {Property Type}"
And the Send Address to FFIEC button is present with:
  - Globe icon (left-aligned)
  - Label: "Send Address to FFIEC"
  - Subtext: "Send the property address to retrieve census and geographic data"
Given the LO clicks Send Address to FFIEC and the response is received successfully
Then the following 5 read-only fields populate in the Property Profile section:
  - MSA/MD Code (5-digit Metropolitan Statistical Area or Metropolitan Division code)
  - State Code (2-digit numeric FIPS state code)
  - County Code (3-digit numeric FIPS county code)
  - Census Tract (6-digit tract number)
  - Income Percentile / Level (values: Low / Moderate / Middle / Upper)
Given the FFIEC API fails or times out
Then an error message is shown (see Error Messages section)
And all 5 response fields remain blank
```

```
AC5: Property Valuation section — field rendering and CLTV badge
Given the Property Valuation section is unlocked
Then the following are present:
  - Estimated Property Value * (numeric input; example active value: $340,000)
  - Valuation Date * (date picker, MM/DD/YYYY)
  - Value Used for Decision * (read-only; blank until a valuation source returns a result)
  - CLTV Badge (soft light-blue rounded badge adjacent to Estimated Property Value;
      format: "CLTV: XX.X%";
      calculated as: (loan amount + existing senior liens) ÷ property value;
      auto-recalculates when Value Used for Decision updates)
```

```
AC6: Valuation Strategy — 3 cards render with correct labels, vendors, and buttons
Given the Property Valuation section is unlocked
Then 3 cards are displayed:

  Card 1 — Property Tax:
    Subtitle: "Order official tax records from county assessor"
    Vendor: ServiceLink
    Button: "Order Tax Records" (downward tray / download icon)
    Secondary link: "Upload Document" (upload tray icon)

  Card 2 — AVM:
    Subtitle: "Automated valuation when tax assessment is insufficient"
    Vendor: ServiceLink
    Button: "Fetch AVM Value" (magnifying glass icon)

  Card 3 — Appraisal:
    Subtitle: "Request professional appraisal when AVM is insufficient"
    Vendor: ServiceLink
    Button: "Order Appraisal" (clipboard checklist icon)
    Secondary link: "Upload Document" (upload tray icon)
```

```
AC7: Valuation order actions — state transitions on success
Given the LO clicks Order Tax Records, Fetch AVM Value, or Order Appraisal
When the API call completes successfully
Then the respective card transitions to a data display state showing the returned value
And "Value Used for Decision *" is auto-populated with the returned value
And the CLTV Badge is recalculated and updated
```

```
AC8: Additional Services — Flood Report initial and completed states
Given the Additional Services section is visible and Flood Report not yet ordered
Then the "Order" button (document icon) is displayed
Given the LO clicks "Order" and the response returns successfully
Then the button transitions to a green "✔ Completed" status badge
And the following read-only metadata appears:
  - Vendor: ServiceLink
  - Completed: {timestamp}
And a two-column data grid shows:
  Flood Zone | Special Hazard Area | Insurance Required | NFIP Community
And "View Report" (eye icon) and "Reorder" (circular arrows icon) buttons appear
```

```
AC9: Flood Report — conditional fields when Insurance Required = Yes
Given the Flood Report data grid shows "Insurance Required → Yes"
Then the following four mandatory fields appear beneath the data grid:
  - Flood Insurance Provider * (text input)
  - Policy Number * (text input)
  - Policy Expiration Date * (date picker, MM/DD/YYYY)
  - Upload Flood Insurance Certificate * (file upload control)
And the global footer Save button is blocked until all four fields are completed
Given "Insurance Required → No"
Then these four fields remain hidden
```

```
AC10: Additional Services — Title Work initial and completed states
Given the Additional Services section is visible and Title Work not yet ordered
Then the "Order Title" button (document icon) is displayed
Given the LO clicks "Order Title" and the response returns successfully
Then the button transitions to a green "✔ Completed" status badge
And a green sub-header reads: "Preliminary Title Findings Available"
And read-only metadata appears:
  Vendor: ServiceLink | Completed: {timestamp} | Ref: {reference number}
And a vertical milestone tracker shows 4 green-checkmark nodes:
  [✔] File Created — "Title file opened with vendor"
  [✔] Search Initiated — "Property records being pulled"
  [✔] Records Reviewed — "Examiner reviewing chain of title"
  [✔] Preliminary Findings — "Summary available for review"
And a data grid shows: Ownership | Open Mortgages | Tax Liens | Easements
And "View Preliminary Commitment" (eye icon) and "Reorder" (circular arrows icon) buttons appear
```

```
AC11: Collateral Risk Snapshot — tile rendering and badge states
Given the Collateral Risk Snapshot section is visible
Then three tiles are shown: PROPERTY RISK | TITLE RISK | FLOOD RISK
Each tile shows a status badge:
  - Pending → grey background pill
  - Clear → green background pill
  - None → green background pill
The Snapshot Condition Status Badge (top-right of card container) shows:
  "⚠ Pending" (orange) when any tile remains unresolved
```

```
AC12: Global footer Save button — blocked until all risk sub-cards resolve
Given any sub-card in the Collateral Risk Snapshot shows "Pending"
When the LO attempts to click the global footer Save button (blue, white database disk icon)
Then the Save action is blocked
Given all sub-cards have resolved (none show "Pending")
Then the global footer Save button becomes active and clickable
```

---

## Definition of Done

- [ ] All 13 ACs (AC0–AC12) implemented and verified
- [ ] Pre-fill confirmed: Application tab property data populates Collateral tab on load
- [ ] Property Type dropdown uses values: SFR / Condo / PUD / Multi-Unit (2-4) / Manufactured Home / Townhouse
- [ ] CLTV badge calculates correctly using (loan amount + senior liens) ÷ property value
- [ ] Property Details save gate blocks all valuation tools until save is confirmed
- [ ] FFIEC response renders all 5 fields: MSA/MD Code, State Code, County Code, Census Tract, Income Percentile/Level
- [ ] Flood insurance conditional fields appear only when Insurance Required = Yes; hidden when No
- [ ] Title Work milestone tracker renders all 4 nodes in correct order
- [ ] Global Save blocked until all Collateral Risk Snapshot sub-cards resolve
- [ ] All error messages match Error Messages spec exactly
- [ ] QA sign-off before MWAFCU UAT begins

---

## Open Items

| # | Field / Section | Issue | Owner | Status |
|---|---|---|---|---|
| 5 | Document Upload | Accepted file formats and maximum file size not documented for Upload Document (Tax / Appraisal) and Upload Flood Insurance Certificate. | Tarun | Values needed |
| 6 | Value Used for Decision | When multiple valuation sources are ordered (e.g., Tax Records and AVM both return values), which populates "Value Used for Decision"? Precedence not documented. | Tarun | Decision needed |
| 8 | PROPERTY RISK Tile | What event or condition transitions PROPERTY RISK from "Pending" to a resolved state? Not documented. | Tarun | Clarification needed |

---

## Audit Trail Events

| Trigger | Event | Audit Tab Message |
|---------|-------|-------------------|
| LO saves Property Details | Property Details Saved | Property details saved by {{userName}} for application #{{applicationId}} |
| LO sends address to FFIEC | FFIEC Lookup | FFIEC geocoding request submitted by {{userName}} for application #{{applicationId}} |
| LO orders Tax Records | Tax Records Ordered | Tax records ordered by {{userName}} for application #{{applicationId}} |
| LO fetches AVM | AVM Fetched | AVM value fetched via ServiceLink by {{userName}} for application #{{applicationId}} — Value: ${{avmValue}} |
| LO orders Appraisal | Appraisal Ordered | Appraisal ordered via ServiceLink by {{userName}} for application #{{applicationId}} |
| LO orders Flood Report | Flood Report Ordered | Flood report ordered via ServiceLink by {{userName}} for application #{{applicationId}} |
| LO orders Title Work | Title Work Ordered | Title work ordered via ServiceLink by {{userName}} for application #{{applicationId}} |
| LO saves global Collateral tab | Collateral Tab Saved | Collateral tab saved by {{userName}} for application #{{applicationId}} |

---

## Error Messages

| Error Scenario | User Message |
|----------------|--------------|
| Save Property Details clicked with mandatory field empty | Please fill all mandatory fields (*) before saving. |
| Valuation action attempted before Property Details saved | Action Restricted: Primary property identifiers must be validated and saved before initiating appraisal vendor services. |
| Vendor API timeout or failure (ServiceLink — any integration) | Vendor Service Communication Failure — Please verify system parameters and reorder. |
| FFIEC geocoding API failure | We couldn't retrieve census and geographic data right now. Please try again. If the issue continues, contact your system administrator. |
