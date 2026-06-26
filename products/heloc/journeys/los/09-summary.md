---
product: heloc
section: journeys/los
file: 06-summary
owner: Utkarsh Saraiya
status: Draft
last-updated: 2026-06-17
---

# LOS Tab 06 — Summary

## Purpose
The Summary tab provides a single, read-only dashboard overview that captures all data points collected throughout the Home Equity Line of Credit (HELOC) loan lifecycle. This workspace consolidates application numbers, borrower attributes, automated credit decisions, finalized loan mechanics, and core funding configurations into an organized master reference sheet that can be reviewed or printed prior to final booking.

## Sections
- **TabLevelNavigation**: Horizontal pinned header managing navigation and loan processing states.
- **ApplicationNoCard**: Accordion container holding the primary application identifiers, submission date, purpose, and originating LO.
- **BorrowerDetailsCard**: Collapsible card tracking applicant and co-applicant demographics, credit scoring, income, and legal residency parameters.
- **PropertyCard**: Collapsible card displaying subject property address, type, appraised value, existing lien balance, CLTV, and available equity.
- **LoanDecisionCard**: Collapsible data block showing decision outcome, final approver, and decision date.
- **LoanInformationCard**: Overview matrix showing approved credit limit, draw and repayment periods, APR, draw and repayment period payments, CLTV, and debt ratios.
- **FundingInformationCard**: Collapsible summary tracking closing date, first payment date, ROR dates, Safe to Fund status, credit limit, CLTV, and post-close ratios.

---

## Technical UI Layout & Field Specifications

### 1. Tab Level Navigation Framework
A pinned, screen-spanning horizontal tab panel positioned at the top of the workspace area to route the parent loan lifecycle sequence.
*   **Application**: Sub-tab link element.
*   **Collateral**: Sub-tab link element.
*   **Programs**: Sub-tab link element.
*   **Processing**: Sub-tab link element.
*   **Documentation**: Sub-tab link element.
*   **Membership**: Sub-tab link element.
*   **E-Sign**: Sub-tab link element.
*   **Funding Instructions**: Sub-tab link element.
*   **Summary**: Sub-tab link element. Features a highlighted white background overlay indicating an active, focused state.
*   **Funding**: Sub-tab link element.
*   **Audit**: Sub-tab link element.

---

### 2. Global View Actions
*   **Print Button**: Positioned at the far top-right margin of the main page body, directly aligned with the main screen heading. Features an outlined white container with a blue border, a left-aligned printer icon, and the text label `Print`. This button triggers browser print utilities to render the fully expanded data cards.

---

### 3. Application No Section
A wide accordion block panel with a right-aligned collapse chevron icon.

| Field Row Label | Column Value Output Type | Active Value Representation |
|---|---|---|
| **Algebrik App #** | Plain alphanumeric text label | `6475817801871030A` |
| **Application Date** | Date string | Date the application was submitted. Format: MM/DD/YYYY. |
| **Loan Purpose** | Text string | Pulled from Application tab (e.g., `Home Improvement`, `Debt Consolidation`, `Other`). |
| **Loan Officer** | Text string | Name of the originating LO pulled from the application record. |

---

### 4. Borrower Details Section
A wide accordion block panel with a right-aligned collapse chevron icon that aggregates consumer credit attributes. Displays primary applicant rows first. If a co-applicant exists, a second set of rows renders below with the co-applicant's name as a sub-header.

| Field Row Label | Column Value Output Type | Active Value Representation |
|---|---|---|
| **Name** | Text string label | `John Doe` |
| **Date of Birth** | Date string | Pulled from Application tab. Format: MM/DD/YYYY. |
| **Credit Score** | Numeric readout / Null marker | `—` (displays `-` if credit has not yet been pulled) |
| **Marital Status** | Text string label / Null marker | `—` (Unpulled or cached state placeholder hyphen) |
| **Residency Status** | Text string label | `Us Citizen` |
| **Total Verified Income** | Currency readout | Sum of all verified income sources from the Application tab. Format: `$X,XXX.00 / month`. |
| **Co-Applicant Name** | Text string label / Hidden | Conditional — renders only when a co-applicant exists on the application. Displays co-applicant's full name. |
| **Co-Applicant Credit Score** | Numeric readout / Hidden | Conditional — renders only when a co-applicant exists. Displays `-` if credit not yet pulled. |

---

### 5. Property Section
A wide accordion block panel with a right-aligned collapse chevron icon. Displays subject property details pulled from the Collateral tab. All fields are read-only.

| Field Row Label | Column Value Output Type | Active Value Representation |
|---|---|---|
| **Property Address** | Text string | Full subject property address pulled from the Collateral tab. |
| **Property Type** | Text string | Property type from the Collateral tab (e.g., `Single Family`, `Condo`, `PUD`). |
| **Appraised Value** | Currency readout / Null marker | Appraised value or AVM value from the Collateral tab. Displays `—` if not yet entered. |
| **First Mortgage Balance** | Currency readout / Null marker | Outstanding first mortgage balance from the Application tab. Displays `—` if not yet entered. |
| **CLTV** | Percentage readout / Null marker | Calculated: (All lien balances + HELOC credit limit) ÷ Appraised Value. Displays `—` if credit limit or appraised value not yet set. |
| **Available Equity** | Currency readout / Null marker | Calculated: Appraised Value − All current lien balances. Displays `—` if appraised value not yet set. |

---

### 6. Loan Decision Section
A wide accordion block panel with a right-aligned collapse chevron icon that logs decision authority metrics.

| Field Row Label | Column Value Output Type | Active Value Representation |
|---|---|---|
| **Final Approver** | Text string | `BRE` (Business Rules Engine) or the name of the LO/underwriter who made the final decision. |
| **Status** | Status string | One of: `Pending` / `Approved` / `Denied` / `Withdrawn`. Displays `Pending` until a decision is recorded. |
| **Decision Date** | Date string / Null marker | `—` (displays `-` until a decision is recorded. Format: MM/DD/YYYY.) |

---

### 7. Loan Information Section
A wide accordion block panel with a right-aligned collapse chevron icon that reflects structured HELOC lending terms and ratio checks.

| Field Row Label | Column Value Output Type | Active Value Representation |
|---|---|---|
| **Credit Limit** | Currency readout / Null marker | `—` (Final approved HELOC credit line. Pulled from Loan Calculation sub-tab in Processing.) |
| **Draw Period** | Text readout / Null marker | `—` (Length of the draw period in years. E.g., `10 years`. Pulled from Loan Calculation sub-tab.) |
| **Repayment Period** | Text readout / Null marker | `—` (Length of the repayment period in years. E.g., `20 years`. Pulled from Loan Calculation sub-tab.) |
| **Rate Index** | Text string / Null marker | `—` (Index used for APR calculation, e.g., `WSJ Prime Rate`. Pulled from Loan Calculation sub-tab.) |
| **Margin** | Percentage readout / Null marker | `—` (Lender's fixed spread above the index. Pulled from Loan Calculation sub-tab.) |
| **APR** | Percentage readout / Null marker | `—` (Current APR = Index + Margin. Pulled from Loan Calculation sub-tab.) |
| **Draw Period Payment** | Currency readout / Null marker | `—` (Monthly payment during the draw period. Pulled from Payment Summary in Processing.) |
| **Repayment Period Payment** | Currency readout / Null marker | `—` (Fully-amortized monthly payment after the draw period ends. Pulled from Payment Summary in Processing.) |
| **CLTV** | Percentage readout / Null marker | `—` (Combined Loan-to-Value: (All lien balances + Credit Limit) ÷ Appraised Value.) |
| **Proposed DTI** | Percentage tracking string | `37.06%` (Includes HELOC qualifying payment. Pulled from Ratios sub-tab in Processing.) |
| **Proposed PTI** | Percentage tracking string | `0.00%` (Payment-to-Income. Pulled from Ratios sub-tab in Processing.) |

---

### 8. Funding Information Section
A wide accordion block panel with a right-aligned collapse chevron icon that captures core settlement data fields. All fields display `—` until the closing and funding steps are completed.

| Field Row Label | Column Value Output Type | Active Value Representation |
|---|---|---|
| **Closing Date** | Date string / Null marker | `—` (Date the HELOC documents were signed at closing. Format: MM/DD/YYYY.) |
| **ROR Start Date** | Date string / Null marker | `—` (Date the 3-business-day Right of Rescission period begins. Pulled from E-Sign tab when envelope is marked Completed.) |
| **ROR Expiration Date** | Date string / Null marker | `—` (ROR Start Date + 3 business days, excluding Sundays and federal holidays. Saturdays count.) |
| **Safe to Fund** | Status badge / Null marker | `—` (Displays amber `Rescission Period Active` before ROR Expiration Date; green `Safe to Fund` on or after ROR Expiration Date.) |
| **First Payment Date** | Date string / Null marker | `—` (First payment due date. Pulled from Loan Calculation sub-tab in Processing. Format: MM/DD/YYYY.) |
| **Funding Date** | Date string / Null marker | `—` (Date the credit line was activated and made available to the borrower. Format: MM/DD/YYYY.) |
| **Credit Limit** | Currency readout / Null marker | `—` (Final approved credit line at funding.) |
| **CLTV** | Percentage readout / Null marker | `—` (Final CLTV at funding.) |
| **DTI** | Percentage readout / Null marker | `—` (Post-close Debt-to-Income including HELOC qualifying payment.) |
| **PTI** | Percentage readout / Null marker | `—` (Post-close Payment-to-Income.) |

---

## Business Logic & Functional Operations

### 1. Absolute Ingestion Lock (Read-Only Integrity)
To guarantee compliance security and eliminate manual modification risks before final funding occurs, every data grid cell within the Summary workspace operates under an absolute read-only lock. Text input capabilities, dropdown alterations, and checkbox toggles are entirely absent from this tab. Data values are pulled asynchronously from the application folder's primary caching layers.

### 2. Comprehensive File Compilation
The user interface maps fields from prior tabs into explicit context boxes:
*   **Application No** fields (Application Date, Loan Purpose, Loan Officer) pull from Tab 01 (Application).
*   **Borrower Details** (Name, DOB, Credit Score, Marital Status, Residency Status, Total Verified Income, Co-applicant rows) pull from Tab 01 (Application). Co-applicant rows render only when a co-applicant exists on the application.
*   **Property** fields (Property Address, Property Type, Appraised Value, First Mortgage Balance, CLTV, Available Equity) pull from the Collateral tab.
*   **Loan Decision** fields (Final Approver, Status, Decision Date) pull from the decision engine output.
*   **Loan Information** fields (Credit Limit, Draw Period, Repayment Period, Rate Index, Margin, APR, Draw Period Payment, Repayment Period Payment, CLTV, Proposed DTI, Proposed PTI) pull from Tab 04 (Processing) — Loan Calculation and Ratios sub-tabs.
*   **Funding Information** fields (Closing Date, ROR Start Date, ROR Expiration Date, Safe to Fund, First Payment Date, Funding Date, Credit Limit, CLTV, DTI, PTI) remain unpopulated (displaying `—`) until closing and funding steps are completed. ROR dates pull from the E-Sign tab when the signing envelope is marked Completed.

### 3. Print Formatting Layout Rules
Clicking the global `Print` button calls localized print styling sheets (`@media print`). This rule temporarily forces all collapsible accordion card sections into an expanded layout view, overrides scroll containers, and strips out interactive navigation tab highlights to output a clean, formatted document asset page for physical files.

---

## API Integration Mapping

| Endpoint Uniform Resource Tracker | Operational Network Trigger | Technical Notes |
|---|---|---|
| `GET /api/v1/summary/master-file?id={id}` | View Tab Initialization | Queries database tables to aggregate consumer attributes, line items, underwriting ratios, and funding dates into a single payload. |
| `GET /api/v1/summary/stream-print-buffer?id={id}` | Clicking `Print` Action Button | Compiles active card properties into a normalized stream layout optimized for localized printer delivery. |

---

## Code Reference
- Component: `heloc-lo-portal/src/components/summary/`
  - `TabLevelNavigation`
  - `GlobalPrintHeader`
  - `ApplicationNoCard`
  - `BorrowerDetailsCard`
  - `LoanDecisionCard`
  - `LoanInformationCard`
  - `FundingInformationCard`

---

## Error Handling & Interface Warning States

*   **Summary Payload Assembly Exception**: If communication delays interrupt background data collation when loading the page, the accordion rows hidden states fail to populate. The main window layout blocks navigation off the tab and surfaces a clear status notification message across the screen center: *“Data Sync Failure: Summary compilation tables could not be completely fetched. Refresh your browser or check session authorization connectivity.”*
*   **Null Metric Placeholder Formatting**: If dependent fields (such as credit tiers or loan limits) are skipped or left un-calculated in upstream steps, the summary grid prevents application errors by falling back to render a clean, standardized neutral placeholder dash character (`—`) inside the target value text block.