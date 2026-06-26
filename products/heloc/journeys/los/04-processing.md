---
product: heloc
section: journeys/los
file: 04-processing
owner: Sunil Gaddi
status: stub
last-updated: 2026-06-11
---

# LOS Tab 04 — Processing

## Purpose
The Processing tab acts as the primary financial analysis hub where the Loan Officer (LO) evaluates debt metrics, manages credit liabilities, structures loan amortization math, and processes dynamic disclosure delivery. The module transitions from a high-level summary overview into execution sheets for structural calculations, pricing, and liability validation before final closing actions are completed.

## Sections
- **ProcessingDashboardOverview**: The default landing matrix rendering core credit indices, underwriting debt ratios, and income computations for the primary applicant.
- **LoanCalculationView**: Detailed sub-tab interface rendering loan parameters, interest rate structures, dynamic TILA (Truth in Lending Act) metrics, and product coverage grids.
- **DisclosuresDisbursementView**: Detailed sub-tab interface rendering the dual sub-navigation choices: `Disclosures` and `Disbursement` accessible via the `← Disclosures & Disbursement` view header. This view governs compliance package calculation checks, system-generated document validation rows, distribution scheduling matrices, and outbound electronic delivery triggers.
- **LiabilitiesView**: Detailed sub-tab workspace accessed via the `← Liabilities` section header. This interface manages credit bureau tradelines, logs manual liabilities, and calculates the cumulative financial overhead affecting debt ratios.

## Fields

### 1. Processing Dashboard Summary Data Grid
All fields on this landing dashboard layout are read-only summary fields derived from upstream documentation pipelines and active bureau pulls.

| Field | Type | Editable in LOS | Notes |
|---|---|---|---|
| **Liabilities (Card Header) →** | Navigation Link | Yes | Clickable action panel routing the user to the detailed liabilities workflow view. |
| **Loan Calculation (Card Header) →** | Navigation Link | Yes | Clickable action panel routing the user to the detailed loan math adjustment matrix. |
| **Disclosures & Disbursement (Card Header) →** | Navigation Link | Yes | Clickable action panel routing the user to disclosure delivery and disbursement controls. |
| **Applicant Title Header** | Text Label | No | Identifies applicant focus context. Example: `John Doe (Primary)`. |
| **Credit Score** | Alphanumeric | No | Displays active primary bureau score. Rendered as a hyphen (`-`) if bureau returns are unpulled. |
| **DOB** | Text Label | No | Mapped birthdate record from personal inputs. Value: `01/01/1990`. |
| **Proposed Debt to Income** | Percentage | No | Calculated dynamic future debt-to-income loading. Value: `42.06%`. |
| **Discretionary Income** | Currency | No | Available cash surplus post-liability reductions. Value: `$5,793.55`. |
| **Payment to Income** | Percentage | No | Metric tracking standalone loan payment strain against gross earnings. Value: `0.00%`. |
| **Total Monthly Income** | Currency | No | Summation total of employment plus validated other income. Value: `$10,000.00`. |
| **Unsecured Ratio** | Percentage | No | Proportion of unsecured liabilities vs total obligations. Value: `0.00%`. |
| **Total Monthly Liabilities** | Currency | No | Aggregate amount of all monthly recurring active debts. Value: `$4,206.45`. |
| **Current Debt to Income** | Percentage | No | Baseline debt-to-income ratio prior to line application loading. Value: `42.06%`. |
| **Unsecured Balance** | Currency | No | Summed volume of non-collateralized open credit lines. Value: `$0.00`. |
| **Revolving Balances** | Currency | No | Total outstanding volume of active card/revolving credit lines. Value: `$0.00`. |

### 2. Loan Calculation Workspace Fields
This block configures parameters accessed via the `← Loan Calculation` sub-navigation header.

#### Input Parameter Grid (Calculator Module)
| Field | Type | Editable in LOS | Notes |
|---|---|---|---|
| **Loan Amount \*** | Numeric Input | Yes | Configures total requested credit balance line value. Active value: `$300,000.00`. |
| **Term (# Of Months) \*** | Text/Numeric | Yes | Explicit amortization duration ceiling parameters. For MWAFCU HELOC: term is expressed as draw period + repayment period (10-year draw / 15-year repayment; 25-year max total per Member Advantage Guidelines 06/01/26). The example value `30 Months` is not representative of HELOC's phased term structure. |
| **Frequency \*** | Dropdown | Yes | Recurrence frequency of automated payment scheduling. Option: `Monthly`. |
| **Rate \*** | Numeric Input | Conditional | Active pricing matrix percentage. Displays an inline refresh icon trigger. Active value: `1.00 %`. For MWAFCU HELOC: reflects the current variable rate (Prime index + applicable margin), not a fixed tier rate. |
| **Rate Exception** | Checkbox | Yes | Toggle control allowing LO to override standard card rules with manual pricing structures. For MWAFCU: manual entry must not exceed the 18% maximum rate ceiling. |
| **First Due Date \*** | Date Picker | Yes | Maps target baseline initial billing date cycle (`MM/DD/YYYY`). Active value: `07/10/2026`. |
| **Calculate** | Button | Yes | Operational trigger button running the current parameters through the calculation matrix. |

#### Sub-Section: Selected Plan (Output Matrix Under "No Coverage")
All fields listed below are system-generated read-only outputs rendered post-execution of the `Calculate` trigger.

| Field | Type | Editable in LOS | Notes |
|---|---|---|---|
| **Amount Financed/Principal** | Currency | No | Net funded balance target sum. Base value: `$300,000.00`. |
| **Finance Charge/Interest** | Currency | No | Anticipated lifetime structural pricing interest load. Value: `$3,950.25`. |
| **Total Of Payments** | Currency | No | Aggregate transaction commitment value over loan span. Value: `$303,950.25`. |
| **Rate** | Percentage | No | Final synchronized operational rate percentage index. Value: `1.00%`. |
| **TILA APR** | Percentage | No | Federal Truth-in-Lending Act annualized processing rate indicator. Value: `1.015%`. |
| **Monthly Payment** | Currency | No | Mandatory regular periodic instalment layout obligation. Value: `$10,131.67`. |
| **First Payment Date** | Date Label | No | Initial system payment baseline structure. Value: `07/10/2026`. |
| **Final Payment** | Currency | No | Final terminal balance paydown installment structure. Value: `$10,131.82`. |
| **Final Payment Date** | Date Label | No | Maturity date timeline tracking framework. Value: `12/10/2028`. |
| **Term** | Text Label | No | Echoes active duration parameters validated by system logic. Value: `30 months`. |
| **Debt Protection Premium** | Currency | No | Voluntary financial protection add-on premium balance tracking. Value: `$0.00`. |
| **Proposed DTI** | Alphanumeric | No | Dynamic future debt-to-income threshold output. Defaults to hyphen (`-`) under open error states. |
| **Proposed LTV** | Alphanumeric | No | Combined loan-to-value percentage mapping. Defaults to hyphen (`-`) under open error states. For MWAFCU HELOC: max CLTV is 100% (Member Advantage Guidelines 06/01/26); a warning should surface if the calculated CLTV exceeds this threshold. PMI applies if CLTV > 80% or credit score < 680. |

### 3. Disclosures & Disbursement Workspace Fields (Shared Header Matrix)
This summary block persists across both the `Disclosures` and `Disbursement` sub-tabs under the parent view layout.

| Field | Type | Editable in LOS | Notes |
|---|---|---|---|
| **Line Amount** | Currency Label | No | Mapped total credit limit parameters. Blue text representation. Active value: `$10,000`. |
| **Draw Amount** | Currency Label | No | Set fund value execution parameters. Blue text representation. Active value: `$10,000`. |
| **Fees \>** | Interactive Row | No | Dynamic expansion sub-menu tracking internal fee itemization. Active summary value: `$0`. |
| **Debts to be paid** | Currency Label | No | Total sum of liability balances designated for payout distribution. Active value: `$0`. |
| **Total amount to be disbursed** | Currency Label | No | Net funding distribution footprint calculation output. Blue text representation. Active value: `$0`. |

### 4. Disclosures Sub-Tab Fields
This block maps the document workspace visible when the horizontal **Disclosures** tab is toggled active.

| Field | Type | Editable in LOS | Notes |
|---|---|---|---|
| **Generate Disclosures** | Button | Conditional | *Initial State Button:* Visible only when no documents exist. Right-aligned on the sub-section panel header. |
| **Regenerate** | Button | Conditional | *Post-Generation Button:* Features a cyclic refresh icon. Replaces the "Generate Disclosures" button once documents are active. |
| **Status Placeholder Text** | Text String | No | Renders layout warning state message when document payload is unpopulated. Value: `"No disclosure documents generated yet. Click "Generate Disclosures" to generate documents."` |
| **Document Selection Row(s)** | Interactive List | No | Lists generated regulatory compliance items. Renders a green status checkmark icon and text tracking tag string: `Generated`. For MWAFCU HELOC: state-specific documents (*HELOC IN*, *HELOC MI*, or *HELOC OH*; and *Indiana Notice to Borrower* when state = Indiana) are conditionally included based on property state captured in the Collateral tab. |
| **Document Timestamp Subtext** | Text Label | No | Dynamic logging string positioned directly below the Document Row titles. Format: `Generated: MM/DD/YYYY, HH:MM:SS`. Active example: `Generated: 04/09/2025, 11:23:20`. |
| **Send Disclosures** | Button | Conditional | Footer layout action button. Disabled/Greyed-out if documents are missing; turns active blue post-generation. |

### 5. Disbursement Sub-Tab Fields
This block maps the interactive planning tables visible when the horizontal **Disbursement** tab is toggled active.

| Field | Type | Editable in LOS | Notes |
|---|---|---|---|
| **+ Add Disbursement** | Button | Yes | Table control button positioned at top right of the Disbursement Schedule section card to generate a new manual ledger row. |
| **Method** | Dropdown | Yes | Execution distribution mechanism vector. Choices are explicitly: `ACH`, `Pay-off`, `Deposit`, `Check`, `GAP`, `MRC`. |
| **Amount** | Numeric Input | Yes | Text box configuration with dollar indicator (`$0.00`). Renders with a validation red border when un-computed or matching zero rules. |
| **Disbursement** | Text Input | Yes | Context metadata cell used to input distinct distribution descriptors or routing target details. |
| **+ Add (Action)** | Button | Yes | Row-level action button to validate and bind that single row allocation item into active calculations. |
| **Delete (Action)** | Button | Yes | Row-level action button containing a trashcan icon with blue text layout to drop the current allocation item row. |
| **Save** | Button | Conditional | Footer layout action button used to finalize transaction details. Renders disabled/greyed-out until the row ledgers balance out correctly. |

### 6. Liabilities Workspace Fields
This module structures the field tables visible under the detailed `← Liabilities` interface.

#### Summary KPI Block
*   **Total Monthly Liabilities**: Currency Label | Read-Only. Aggregates all monthly recurring payment rows across included accounts. Blue text. Active example: `$1,200.00`.
*   **Included Accounts Vol**: Text Sub-Label | Read-Only. Logs active volume count of counted items. Active example: `Across 1 included accounts`.

#### Sub-Section Table 1: Recent Application (Collapsible)
Lists credit applications processed recently within institutional channels.
*   *Columns*: `Product type`, `Application No.`, `Monthly payment`, `Date`, `Action`.
*   *Total Row*: Merges index columns; provides a read-only sum value under the `Monthly payment` tracking point (Active example: `$0.00`).

#### Sub-Section Table 2: Manual Trade lines (Collapsible)
Manages credit items logged manually by the loan officer.
*   **+ Add Tradeline**: Button | Active control to insert a blank entry row into the manual ledger grid.
*   *Columns*: `Liability`, `Portfolio Type`, `Applicant`, `Debt Type`, `Balance`, `Monthly Payment`, `Action`, `Notes`, `Last Edited`.
*   *Total Row*: Aggregates amounts under `Balance` (Active example: `$0.00`) and `Monthly Payment` (Active example: `$0.00`).

#### Sub-Section Table 3: Included Trade lines (Collapsible)
Displays credit lines extracted from the credit bureau file alongside core financial requirements (e.g., Housing).
*   *Columns*: `Liability`, `Portfolio Type`, `Applicant`, `Debt Type`, `Balance`, `Monthly Payment`, `Action`, `Notes`, `Last Edited`.
*   *Row Element Matrix Components*:
    *   `Liability`: Text label identifying source origin. Active example: `Housing Monthly Payment`.
    *   `Portfolio Type`: Status Badge tracking class categorization. Active entry: `NA`.
    *   `Applicant`: Double-row text block detailing name and system classification (Active example: `Jane Doe` / subtext: `Primary Applicant`).
    *   `Debt Type`: Dropdown menu selector classifying obligation structure. Active selection: `Unsecured`.
    *   `Balance`: Currency string tracking total outstanding principal. Active value: `$0.00`.
    *   `Monthly Payment`: Currency string tracking standard mandatory installment. Active value: `$12,100.00` (Displays inside total field as `$1,200.00`).
    *   `Action`: Dropdown menu governing inclusion status logic. Active selection: `Included`.
    *   `Notes` / `Last Edited`: Audit tracking strings.
*   *Total Row*: Aggregates calculations across all selected items, displaying the running sum of `Balance` (Active example: `$0.00`) and `Monthly Payment` (Active example: `$1,200.00`).

#### View Footer Action Control
*   **Save**: Button | Submits and saves the verified liabilities payload to update the main dashboard cache.

## Business logic

### 1. Financial Profile Aggregation
*   **Total Monthly Income Ingestion:** Pulls directly from Tab 01 (Application) inputs, combining verified baseline employment gross pay segments with active alternative income items.
*   **Total Monthly Liabilities Ingestion:** Derived mathematically from the automated credit file pull, matching recurring structural credit lines, auto installment debts, and real estate primary notes.
*   **Underwriting Calculations:**
    *   *Current Debt to Income (DTI):* Evaluated dynamically by dividing `Total Monthly Liabilities` by `Total Monthly Income`.
    *   *Proposed Debt to Income (DTI):* Simulates future line utilization impacts alongside existing baseline parameters to evaluate qualifying boundaries.

### 2. Pricing and Interest Rate Fetch Optimization
*   **Pricing Rate Synchronization:** The `Rate *` field relies on a structural lock mechanism tied to the central rate engine. The loan officer must click the integration refresh icon (`Click on refresh to get the applicable Rate`) to ping internal treasury arrays and extract active tier rates for the selected term. For MWAFCU HELOC: the rate returned is a variable rate (Prime index + applicable margin), not a term-tiered fixed rate. The `fetch-applicable-rate` API returns the current variable rate for the product; it is not computed from term or amount parameters.
*   **Rate Exception Logic:** Checking the `Rate Exception` box bypasses automated core limits, turning the read-only interest rate field into an open text-input box for approved pricing concessions.

### 3. Collateral Sequence Dependency Rules
*   **Dependency Alert Trigger:** If an LO attempts to run credit plan generation within `Loan Calculation` prior to completing the second step (`Collateral` tab), the interface enforces a structural blocking warning banner: **"Please add collateral first"**.
*   **Downstream Field Impacts:** While this alert banner state is active, the engine blocks system-derived LTV metrics. The calculation outputs for **Proposed DTI** and **Proposed LTV** immediately default to null hyphens (`-`) because equity parameters have not been resolved.

### 4. Disclosure Generation State Machine
The module controls document availability and validation processing through two explicit functional UI lifecycle states:
*   **State 1: Un-generated Documentation Lifecycle**
    *   *Condition:* System finds no transaction logs matching compliance PDF templates for the current application instance.
    *   *UI Handling:* Displays the empty informational placeholder text. The central command header exposes the blue **`Generate Disclosures`** button. Downstream pipeline action buttons **`Save`** and **`Send Disclosures`** are disabled (rendered grey and unclickable), preventing submission of incomplete packages.
*   **State 2: Generated Documentation Lifecycle**
    *   *Condition:* The LO executes the generation trigger, causing the backend rendering engine to compile required forms.
    *   *UI Handling:* The placeholder string is removed. The header action toggles to render the **`Regenerate`** refresh action element. The card block displays the compliant document entities showing successful generation metadata. For MWAFCU HELOC, generated documents include: *Real Estate Master Application*, *OE HE Disclosure (Open-End Home Equity Disclosure)*, *Fact Act Notice*, *Housing Counseling Agencies Notice*, *CFPB "What You Should Know About HELOC" Booklet (1-5-23)*, *Notice of Intent to Proceed*, *Loan Estimate*, *Right to Cancel*, and the applicable state-specific HELOC note (*HELOC IN*, *HELOC MI*, or *HELOC OH* — selected based on property state). When state = Indiana, *Indiana Notice to Borrower* is also included.
    *   *Validation Resolution:* Green confirmation validation indicators mark each item row as `Generated` with real-time generation timestamps. This state changes the footer buttons **`Save`** and **`Send Disclosures`** into active, blue, clickable elements.

### 5. Disbursement Scheduling & Routing Mechanics
*   **Distribution Matrix Allocation:** The LO designs payout distributions using the `+ Add Disbursement` action layout. Rows enforce dynamic data combinations where chosen funding routing options directly shift processing constraints (`ACH`, `Pay-off`, `Deposit`, `Check`, `GAP`, `MRC`).
*   **The Funding Balance Ledger Rule:** The cumulative total amount mapped across manual ledger rows must correspond to the calculated parameters tracking the overall financing footprint. If row totals fail to match or if active rows contain un-calculated blank values, the row inputs flash a warning red border and the global footer **`Save`** command stays greyed out and locked.
*   **Pre-Disbursement Flood Insurance Check:** Prior to enabling the Disbursement `Save` button, the system must confirm that a flood determination has been completed via ServiceLink. If the property is located in FEMA Zone A, flood insurance documentation must be on file before disbursement proceeds (MWAFCU policy; ServiceLink flood determination integration active as of UAT 05/20/26).

### 6. Liabilities Computation and Inclusion Logic
*   **Dynamic Summary Recalculation**: Changing the `Action` dropdown option on a tradeline row (e.g., toggling between `Included` and `Excluded`) triggers an immediate recalculation of the workspace data grid.
*   **Mathematical Flow**: Only rows marked as `Included` pass their values to the bottom `Total` sum row, which then updates the main **Total Monthly Liabilities** KPI banner at the top of the view.
*   **Dashboard Syncing**: Clicking the footer **`Save`** button commits the active liabilities payload to the database. This automatically syncs and overwrites the **Total Monthly Liabilities** and **Current/Proposed DTI** values on the main Processing tab landing dashboard view.

### 7. Right of Rescission Gate
*   **3-Day Rescission Period:** Per MWAFCU Home Equity stipulations and TILA, the borrower has a 3-day right of rescission following delivery of the *Right to Cancel* disclosure. The *Right to Cancel* form is generated as part of the disclosure package (see §4 State 2 above).
*   **Disbursement Lock:** The Disbursement `Save` button must remain locked — rendered disabled/greyed-out — until the 3-day rescission window has fully elapsed from the disclosure send date. The system tracks the send timestamp from the `POST /api/v1/processing/send-disclosures` response and enforces this gate programmatically.

## API calls

| Endpoint | Trigger | Notes |
|---|---|---|
| `GET /api/v1/processing/financial-summary?applicationId={id}` | Page Initialization | Fetches computed ratios, income aggregates, liability volumes, and DTI matrices to populate the read-only dashboard overview card. |
| `GET /api/v1/processing/fetch-applicable-rate?term={term}&amount={amount}` | Clicking Rate Refresh Icon | Connects to central product treasury matrices to pull verified non-exception interest rates based on duration thresholds. For MWAFCU HELOC: returns current variable rate (Prime index + applicable margin); rate is not term-tiered. |
| `POST /api/v1/processing/execute-amortization` | Clicking `Calculate` | Submits core principal numbers, rates, and due dates to compute periodic interest distributions, monthly payments, and TILA APR percentages. |
| `GET /api/v1/processing/disclosure-summary?applicationId={id}` | Navigating to Disclosures Sub-Tab | Fetches parameters for Line Amount, Draw Amount, fees, and current disclosure records status lists. |
| `POST /api/v1/processing/generate-disclosures` | Clicking `Generate Disclosures` or `Regenerate` | Compiles data onto standard compliance PDFs, records generation timestamps, and shifts the UI state tracker to active. |
| `POST /api/v1/processing/send-disclosures` | Clicking `Send Disclosures` | Transmits generated compliance disclosure packages out to the applicant's verified email address via e-sign delivery channels. |
| `GET /api/v1/processing/disbursement-schedule?applicationId={id}` | Navigating to Disbursement Sub-Tab | Fetches shared header matrices and any active distribution row records configured for the application. |
| `POST /api/v1/processing/save-disbursement-schedule` | Clicking Footer `Save` on Disbursement Tab | Commits itemized routing lines, payout descriptions, and distributed funding values to central loan management logs. |
| `GET /api/v1/processing/liabilities?applicationId={id}` | Navigating to Liabilities Sub-Tab | Pulls bureau-derived tradelines, manual entries, and application liabilities associated with the account. |
| `POST /api/v1/processing/save-liabilities` | Clicking Liabilities Footer `Save` | Commits inclusion adjustments, manual tradelines, and updated liability totals to the central database, triggering a refresh of primary DTI ratios. |

## Code reference
- Component: `heloc-lo-portal/src/components/processing/`
  - `ProcessingDashboardOverview`
  - `LoanCalculation`
  - `DisclosuresDisbursement`
    - `DisclosuresTab`
    - `DisbursementTab`
  - `Liabilities`

## Error states

*   **Calculation Out of Sync:** If upstream modifications occur (e.g., changes to income on Tab 01), and the summary cache fails to update, an out-of-sync mathematical warning alerts the user to recalculate parameters before navigating downstream.
*   **Missing Rate Ingestion Failure:** Attempting to trigger the `Calculate` mechanism before refreshing active core pricing parameters throws a field-level notification: *"Please fetch active treasury pricing before calculating repayment plans."*
*   **Invalid First Due Date Sequence:** Selecting an initial payment due date entry that violates standard programmatic booking parameters populates an active form error: *"First due date must reside within permissible forward lifecycle windows."*
*   **Document Generation Timeout Fault:** If communications with the document generation server break while clicking `Generate Disclosures`, the engine blocks state transitions, preserves the initial un-generated interface parameters, and throws an error alert: *"System failed to render compliance forms. Please verify line totals and try again."*
*   **Outbound Delivery Transmission Error:** Clicking `Send Disclosures` while the system is encountering internal delivery exceptions flags a processing alert: *"Transmission failed. E-delivery package could not be routed to consumer mailbox."*
*   **Disbursement Balancing Discrepancy Error:** If the aggregate sum total plotted inside individual row ledgers fails to align with the funding parameter criteria, individual text fields outline in red. The workspace flags an active processing message: *"Disbursement allocation schedule mismatch. Allocated totals must balance with final funding definitions."*
*   **Liabilities Save Dropout Fault**: If connectivity drops while committing changes via the Liabilities **`Save`** button, the view halts navigation and generates a warning banner: *"Failed to sync liability records. Ratios could not be re-calculated. Check network state and retry."*
