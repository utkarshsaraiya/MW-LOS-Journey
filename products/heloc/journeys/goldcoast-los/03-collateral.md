---
product: heloc
section: journeys/los
file: 03-collateral
owner: Utkarsh Saraiya
status: draft
last-updated: 2026-06-19
---

# LOS Tab 03 — Collateral

## Purpose
The Collateral tab provides the Loan Officer (LO) with a fully integrated asset management interface to document and verify the subject real estate property securing the Home Equity Line of Credit (HELOC). This tab controls primary structural property definitions, geographic compliance lookups, multi-source valuation ordering tools, automated third-party verification vendor pipelines (Flood insurance and Title services), and an aggregated credit risk evaluation matrix panel.

## Sections
- **PropertyDetails**: Ingestion form for physical property location variables, occupancy types, senior mortgage balances, localized property tax tracking, and hazard insurance data.
- **PropertyProfile**: Spatial mapping and census verification workspace connected to external government spatial networks.
- **PropertyValuation**: Comprehensive asset valuation workspace managing active data ordering and tracking across automated valuation models, tax records, and certified field appraisals.
- **AdditionalServices**: Transactional order management panel overseeing specialized background vendor disclosures (FEMA flood zone checks and real estate title examinations).
- **CollateralRiskSnapshot**: Consolidated credit risk status panel displaying automated safety outcomes derived across incoming verification layers.

---

## Technical UI Layout & Field Specifications

### 1. Property Details Section
An input container layout located at the top of the workspace card panel. Fields marked with a red asterisk (`*`) are strict system validation prerequisites.

| Field Label | Component Input Type | Editable in LOS | Notes / Dropdown Value Mapping |
|---|---|---|---|
| **STREET ADDRESS \*** | Text Input | Yes | Physical street alphanumeric address lines. Active context value: `abc`. |
| **CITY \*** | Text Input | Yes | Municipality location name text field. Active context value: `abc`. |
| **STATE \*** | Text Input / Dropdown | Yes | Two-letter state postal abbreviation code box. Active context value: `AZ`. |
| **ZIP \*** | Text Input | Yes | Five-digit geographic area identification code box. Active context value: `40070`. |
| **PROPERTY TYPE \*** | Dropdown | Yes | Pre-filled selection menu list. Selectable options: `SFR`, `Condo`, `PUD`, `Multi-Unit (2-4)`, `Manufactured Home`, `Townhouse`. |
| **PROPERTY USE / OCCUPANCY \*** | Dropdown | Yes | Classifies borrower property usage. Selectable options: `Primary Residence`, `Second Home`, `Investment Property`. |
| **NUMBER OF UNITS** | Dropdown | Yes | Maps layout configurations. Selectable options: `1`, `2`, `3`, `4`, `5+`. |
| **CURRENT MORTGAGE BALANCE \*** | Numeric Input | Yes | Outstanding principal debt balance on preceding primary senior liens. Features standard comma separators. Active context value: `$200,000`. |
| **ANNUAL PROPERTY TAX \*** | Text Input | Yes | Localized annual state and county property tax assessment cost burden. Placeholder text: `Enter annual tax`. |
| **ANNUAL INSURANCE \*** | Text Input | Yes | Standard hazard homeowner insurance policy premium overhead. Placeholder text: `Enter annual insurance`. |
| **Save Property Details** | Button | Yes | Positioned at the bottom right corner edge of the details form block. Renders as a blue action container featuring a white disk save icon. |

---

### 2. Property Profile Section
A middle-tier administrative component card tracking geographic and automated asset reporting links.

*   **PROPERTY ADDRESS Display Box**: A read-only, non-modifiable persistent gray informational layout block displaying formatted data coordinates passed from the details form structure. Active value visualization: `abc, abc, AZ, 40070 \n Type: Condo`.
*   **Send Address to FFIEC Button**: An outlined action button featuring a left-aligned globe icon accompanied by the text string: `Send Address to FFIEC`. Surfaced alongside a bottom-aligned system instruction subtext notice: `Send the property address to retrieve census and geographic data`.
*   **FFIEC Response Fields** *(read-only; populated after a successful Send Address to FFIEC call)*:
    *   **MSA/MD Code**: The 5-digit Metropolitan Statistical Area or Metropolitan Division code.
    *   **State Code**: The 2-digit numeric FIPS state code.
    *   **County Code**: The 3-digit numeric FIPS county code.
    *   **Census Tract**: The 6-digit tract number that pinpoints the property location.
    *   **Income Percentile / Level**: The tract median family income percentage level — values: `Low`, `Moderate`, `Middle`, `Upper`. Used to satisfy Community Reinvestment Act (CRA) and fair lending compliance requirements.

---

### 3. Property Valuation Section
An interactive data row routing tool used to input baseline value expectations, display automatic line limits ratios, and execute targeted property evaluations.

*   **ESTIMATED PROPERTY VALUE \***: An active white background numeric input text field container used to record the single property value used across the file. Replaces the former read-only `PROPERTY VALUE` display in Property Details — this is now the sole value entry point. Active entry value: `$340,000`.
*   **VALUATION DATE \***: A date picker field capturing when the value being used was determined. Required alongside `ESTIMATED PROPERTY VALUE *`. Ensures values are not stale at the time of decision. Format: `MM/DD/YYYY`.
*   **VALUE USED FOR DECISION \***: A read-only locked field auto-populated after a valuation source (Tax Records, AVM, or Appraisal) returns a result. Displays the final value the system uses for underwriting calculations. Remains blank until at least one valuation source has been ordered and completed. Active context value: `$340,000`.
*   **CLTV Badge**: A soft light-blue background rounded status badge tag rendering adjacent to the valuation input field. Tracks the computed Combined Loan-to-Value ratio (loan amount + existing senior liens ÷ property value). Output text format: `CLTV: 14.7%`.
*   **Valuation Strategy Row Elements**: The layout divides downstream processing selections across three numbered column panels:
    1.  **Property Tax (Card 1)**: Displays instructional subtitle text: `Order official tax records from county assessor`. Contains two internal control elements:
        *   *Order Tax Records*: A wide white button featuring a downward-pointing tray download icon layout.
        *   *Upload Document*: A secondary file linkage anchor line tracking a left-aligned upload tray arrow icon.
    2.  **AVM (Card 2)**: Displays instructional subtitle text: `Automated valuation when tax assessment is insufficient`. Vendor: ServiceLink. Contains a single centered action control:
        *   *Fetch AVM Value*: A wide white button container featuring a magnifying glass icon layout.
    3.  **Appraisal (Card 3)**: Displays instructional subtitle text: `Request professional appraisal when AVM is insufficient`. Vendor: ServiceLink. Contains two internal control elements:
        *   *Order Appraisal*: A wide white button featuring an internal clipboard document checklist icon layout.
        *   *Upload Document*: A secondary file linkage anchor line tracking a left-aligned upload tray arrow icon.

---

### 4. Additional Services Section
A standalone processing module container that coordinates background vendor reports. It features a left-aligned blue list icon header labeled `Additional Services` with subtext reading `Third-party reports and verifications`.

#### Sub-Panel 1: Flood Report
*   **Initial Action Component**: A standard row-level button labeled `Order` paired with a document icon layout used to transmit data to FEMA verification servers.
*   **Status Indicators**: Toggles into a green background confirmation status badge layout text reading `✔ Completed` once data lines are returned.
*   **Verification Tracking Subtext Lines**: Read-only text block tracking metadata parameters:
    *   `Vendor: ServiceLink`
    *   `Completed: Jun 16, 4:38 PM`
*   **Data Grid Matrix Output**: Lists core hazard parameters inside a two-column flat matrix:
    *   `Flood Zone` $\rightarrow$ `Zone X`
    *   `Special Hazard Area` $\rightarrow$ `No`
    *   `Insurance Required` $\rightarrow$ `No`
    *   `NFIP Community` $\rightarrow$ `Grand Rapids, MI`
*   **Conditional Flood Insurance Fields** *(visible only when `Insurance Required = Yes`)*: When the data grid returns `Insurance Required → Yes`, the following required fields are revealed beneath the data grid and must be completed before `Save` is permitted:
    *   **Flood Insurance Provider \***: Text input. Name of the flood insurance carrier.
    *   **Policy Number \***: Text input. Flood insurance policy identifier.
    *   **Policy Expiration Date \***: Date picker. Expiration date of the active flood policy. Format: `MM/DD/YYYY`.
    *   **Upload Flood Insurance Certificate \***: File upload control. Accepts the flood insurance declarations page or certificate of insurance as proof of active coverage.
*   **View Report Button**: An outlined action container featuring an eye icon layout layer to access the vendor PDF report sheets.
*   **Reorder Button**: An outlined action container featuring a circular arrows sync icon layout to execute a secondary verification lookup.

#### Sub-Section Panel 2: Title Work
*   **Initial Action Component**: A standard row-level button labeled `Order Title` paired with a document icon layout used to initiate a property search.
*   **Status Indicators**: Toggles into a green background confirmation status badge layout text reading `✔ Completed` accompanied by a green informative sub-header text tracking note reading: `Preliminary Title Findings Available`.
*   **Verification Tracking Subtext Lines**: Read-only text block tracking file reference parameters:
    *   `Vendor: ServiceLink`
    *   `Completed: Jun 16, 4:38 PM`
    *   `Ref: T-97547`
*   **Milestone Node Timeline Tracker**: A vertical stepper module mapping operational vendor execution checkpoints utilizing distinct green checkmark node connectors:
    *   `[✔] File Created` $\rightarrow$ subtext note: `Title file opened with vendor`
    *   `[✔] Search Initiated` $\rightarrow$ subtext note: `Property records being pulled`
    *   `[✔] Records Reviewed` | subtext note: `Examiner reviewing chain of title`
    *   `[✔] Preliminary Findings` $\rightarrow$ subtext note: `Summary available for review`
*   **Data Grid Summary Matrix**: Logs background property status indicators in a flat alignment layout:
    *   `Ownership` $\rightarrow$ `Verified — Fee Simple`
    *   `Open Mortgages` $\rightarrow$ `None`
    *   `Tax Liens` $\rightarrow$ `None Found`
    *   `Easements` $\rightarrow$ `Standard Utility Easement Present`
*   **View Preliminary Commitment Button**: An outlined action container featuring an eye icon layout layer to access preliminary commitment documents.
*   **Reorder Button**: An outlined action container featuring a circular arrows sync icon layout to re-run the verification lookup.

---

### 5. Value Analysis Summary / Collateral Risk Snapshot
A wide horizontal validation panel container framed beneath a center-aligned dividing section divider string labeled `VALUE ANALYSIS SUMMARY`.

*   **Snapshot Condition Status Badge**: Pinned to the top right section edge of the card container block. Renders as a soft orange background text label reading: `⚠ Pending`.
*   **PROPERTY RISK Tile Component**: An individual sub-card frame mapping safety metrics. Renders a centered status badge layout text string reading `Pending` inside a grey background pill overlay.
*   **TITLE RISK Tile Component**: An individual sub-card frame mapping safety metrics. Renders a centered status badge layout text string reading `Clear` inside a green background pill overlay.
*   **FLOOD RISK Tile Component**: An individual sub-card frame mapping safety metrics. Renders a centered status badge layout text string reading `None` inside a green background pill overlay.
*   **Save Button (Global Workspace Footer)**: Positioned at the absolute bottom right margin line of the tab view interface. Renders as a high-contrast filled blue block button container holding a white database disk icon labeled `Save`.

---

## Business Logic & Operational Sequences

### 0. Pre-fill from Application Tab
When the LO navigates to the Collateral tab, the following fields in Property Details are pre-populated from the subject property data entered in the Application tab (Tab 01 — Property Details section):

| Collateral Tab Field | Source Field (Application Tab) |
|---|---|
| Street Address | Street Address Line 1 |
| City | City |
| State | State |
| ZIP | Zip Code |
| Property Type | Property Type |
| Property Use / Occupancy | Occupancy |
| Annual Property Tax | Annual Property Taxes |

Additionally, **Estimated Property Value** (in the Property Valuation section) is pre-populated from the **Estimated Value** field in the Application tab.

Fields **not** pre-filled (LO must enter in Collateral tab): Number of Units, Current Mortgage Balance, Annual Insurance.


### 1. Form Level Sequence Interlocking Rules
To preserve data integrity across the file, the interface configures a hard chronological processing sequence block layout check.
*   **Initial Entry Controls**: Prior to clicking the primary `Save Property Details` operation button, the template highlights field constraints by presenting a persistent instruction text row directly beneath the saving button in red italics: *“Please fill all mandatory fields (*) before saving.”*
*   **Downstream Blocking Animation**: While this un-saved state is active, the application completely freezes subsequent vendor requests. The `Property Valuation` workspace block overlays a solid yellow alert banner block containing an exclamation triangle safety icon and an explicit text warning notice stating: *“⚠ Save Property Details first to enable valuations.”* While active, all valuation tools (`Order Tax Records`, `Fetch AVM Value`, `Order Appraisal`) are non-functional. Clicking `Save Property Details` resolves validation, removes the alerts, and unlocks down-screen actions.

### 2. Automated Address Verification Routing
Clicking **`Send Address to FFIEC`** extracts the context text parameters entered inside `STREET ADDRESS *`, `CITY *`, `STATE *`, and `ZIP *` fields. It streams them to the Federal Financial Institutions Examination Council (FFIEC) geocoding router tools to resolve census tract coordinates and regional designations needed for Home Mortgage Disclosure Act (HMDA) compliance reporting.

### 3. Third-Party Vendor Data Transitions
Upon executing an entry check by clicking `Order` or `Order Title`, rows toggle form configurations. The initial execution layout button switches into structured data text matrix grids displaying specific field results (e.g., matching the data responses `Zone X` or `Verified — Fee Simple`). Concurrently, file-view anchors (`View Report`, `View Preliminary Commitment`) are instantiated to link directly to document endpoints, and active webhooks are established to monitor manual user recalculation requests (`Reorder`).

### 4. Collateral Risk Snapshot Evaluation Mechanics
The `Collateral Risk Snapshot` is an automated aggregate status board mapping independent risk conditions across vendor endpoints. 
*   The primary panel condition tracking badge (positioned top right) evaluates to an active alert layout state reading `⚠ Pending` if *any* single underlying sub-card check is incomplete. 
*   In a scenario where the `TITLE RISK` sub-card evaluates to `Clear` and the `FLOOD RISK` sub-card evaluates to `None`, the unresolved status of the `PROPERTY RISK` sub-card (`Pending`) forces the overarching card status to remain locked to `⚠ Pending`. The master global footer **`Save`** button is blocked until all sub-cards resolve to clear configurations.

---

## API Integration Mapping

All third-party vendor integrations (FFIEC geocoding, Tax Records, AVM, Appraisal, Flood Report, Title Work) are routed through **ServiceLink**.

| Endpoint | UI Trigger | Vendor | Request Fields | Response Fields |
|---|---|---|---|---|
| `POST /api/v1/collateral/save-details` | `Save Property Details` | Internal | streetAddress, city, state, zip, propertyType, propertyUse, numberOfUnits, currentMortgageBalance, annualPropertyTax, annualInsurance, applicationId | applicationId, savedAt, valuationGateStatus: "UNLOCKED" |
| `POST /api/v1/collateral/send-ffiec-lookup` | `Send Address to FFIEC` | ServiceLink | applicationId, streetAddress, city, state, zip | msaMdCode (5-digit), stateCode (2-digit FIPS), countyCode (3-digit FIPS), censusTract (6-digit), incomeLevel (Low \| Moderate \| Middle \| Upper) |
| `POST /api/v1/collateral/order-tax-records` | `Order Tax Records` | ServiceLink | applicationId, streetAddress, city, state, zip | taxValue (number), valueUsedForDecision (number), completedAt (ISO 8601) |
| `POST /api/v1/collateral/fetch-avm` | `Fetch AVM Value` | ServiceLink | applicationId, streetAddress, city, state, zip | avmValue (number), valueUsedForDecision (number), completedAt (ISO 8601) |
| `POST /api/v1/collateral/order-appraisal` | `Order Appraisal` | ServiceLink | applicationId, streetAddress, city, state, zip, estimatedPropertyValue | orderReference (string), status (ordered \| completed), appraisalValue (number, present when status = completed), completedAt (ISO 8601) |
| `POST /api/v1/collateral/order-flood-report` | Flood `Order` | ServiceLink | applicationId, streetAddress, city, state, zip | floodZone (string), specialHazardArea (Yes \| No), insuranceRequired (Yes \| No), nfipCommunity (string), vendor (string), completedAt (ISO 8601) |
| `POST /api/v1/collateral/order-title-work` | `Order Title` | ServiceLink | applicationId, streetAddress, city, state, zip | ownership (string), openMortgages (string), taxLiens (string), easements (string), milestones (array: name, status, note), vendor (string), completedAt (ISO 8601), referenceNumber (string) |
| `POST /api/v1/collateral/save-tab` | Global `Save` | Internal | applicationId | applicationId, savedAt, collateralRecordId |

---

## Code Reference
- Component: `heloc-lo-portal/src/components/collateral/`
  - `PropertyDetails`
  - `PropertyProfile`
  - `PropertyValuation`
  - `AdditionalServices`
  - `CollateralRiskSnapshot`

---

## Error Handling & Interface Warning States

*   **Mandatory Fields Omission Fault:** Attempting to commit property attributes via `Save Property Details` while any field marked with a red asterisk (`*`) is empty blocks backend data transmission and retains the alert row message text: *“Please fill all mandatory fields (*) before saving.”*
*   **Valuation Request Interception Error:** Attempting to programmatically call appraisal or AVM endpoints before clearing the primary property information data layer throws an interface validation error: *“Action Restricted: Primary property identifiers must be validated and saved before initiating appraisal vendor services.”*
*   **Vendor Communications Dropout Alert:** If background data lookups encounter delivery exceptions or server timeout faults while executing third-party actions (e.g., clicking Title section `Order Title`), the component blocks data table generation, preserves input selections, and displays a local error notification label: *“Vendor Service Communication Failure — Please verify system parameters and reorder.”*