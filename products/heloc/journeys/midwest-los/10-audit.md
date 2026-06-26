```markdown
---
product: heloc
section: journeys/los
file: 08-audit
owner: Sunil Gaddi
status: production-ready
last-updated: 2026-06-17
---

# LOS Tab 08 — Audit Trail

## Purpose
The Audit Trail tab serves as the immutable security ledger and activity logging workspace within the Loan Origination System (LOS). This view programmatically records every system transaction, data parameter modification, compliance status shift, automated third-party query execution, and communication event executed by the Loan Officer (LO), Underwriter, Processor, or System Automation engine regarding the specific Home Equity Line of Credit (HELOC) file.

## Sections
- **TabLevelNavigation**: Pinned horizontal header managing active folder tabs.
- **AuditFilterWorkspace**: Action toolbar containing global text filters, date-range selectors, multi-select criteria dropdowns, and reporting print mechanisms.
- **AuditLogMatrix**: Dynamic expandable tabular layout listing active timestamp events, logging agents, color-coded classification category badges, and contextual operational descriptions.

---

## Technical UI Layout & Field Specifications

### 1. Tab Level Navigation Framework
A pinned, screen-spanning horizontal tab panel positioned at the top of the workspace area to route the parent loan lifecycle sequence.
*   **Application**: Sub-tab link element.
*   **Collateral**: Sub-tab link element.
*   **Processing**: Sub-tab link element.
*   **Documentation**: Sub-tab link element.
*   **Membership**: Sub-tab link element.
*   **E-Sign**: Sub-tab link element.
*   **Funding Instructions**: Sub-tab link element.
*   **Funding**: Sub-tab link element.
*   **Summary**: Sub-tab link element.
*   **Audit / Audit Trail**: Sub-tab link element. Features a highlighted white background overlay indicating an active state.

---

### 2. Audit Filter Workspace
A single-row horizontal filter bar centered above the data matrix fields to restrict the scope of visible ledger logs.

| Field Element Name | Component Input Type | Target Operational Parameters |
|---|---|---|
| **Search events...** | Text Input Bar | Free-form search box filtering string matches against the entry body text. Includes an internal magnifying glass icon. |
| **Date Range** | Calendar Picker | Launches a dual-month calendar grid overlay enabling custom day tracking selections. Features a trailing calendar frame icon. |
| **Event Type** | Checkbox Dropdown | Launches a search-filtered dropdown list with multi-select checkboxes. |
| **User Role** | Checkbox Dropdown | Launches a search-filtered dropdown list with multi-select checkboxes. |
| **Clear Filters** | Action Text Link | Clear command reset link styled in neutral grey text to purge search terms and show default lists. |
| **Export (CSV)** | Operational Button | Outlined button positioned left of the Print button. Exports the currently filtered audit log rows as a CSV file for use in spreadsheet tools or submission during regulatory examinations. |
| **Print** | Operational Button | High-contrast filled blue background button right-aligned on the row with a printer icon. Generates a physical or PDF copy of the log matrix. |

#### Event Type Expandable Dropdown Configuration
Clicking the `Event Type` selection field opens a contextual multi-select overlay panel including an internal top search bar placeholder text string (`Search plans...`) and six distinct option rows:
*   `[ ] Status Change`
*   `[ ] Data Change`
*   `[ ] Communication`
*   `[ ] Comment`
*   `[ ] Compliance`
*   `[ ] System`

#### User Role Expandable Dropdown Configuration
Clicking the `User Role` selection field opens a contextual multi-select overlay panel including an internal top search bar placeholder text string and five explicit role entries:
*   `[ ] Loan Officer`
*   `[ ] Underwriter`
*   `[ ] Processor`
*   `[ ] Borrower`
*   `[ ] System`

---

### 3. Audit Log Matrix
The display grid lists a summary row label counting current operational rows matching filter conditions (e.g., `Showing 7 of events`). The main grid structure consists of explicit, data-driven transaction rows organized into five fixed vertical tracking zones.

#### Grid Column Matrix Setup
*   **Column 1: Expand Control Indicator**: A clickable chevron arrow icon (`>`) to display hidden field variables.
*   **Column 2: Timestamp Log**: Stacked double-row text block tracking the execution day and minute (e.g., `Jun 16, 2026, \n 10:57 PM`).
*   **Column 3: Operating Agent Profile**: Stacked double-row layout displaying the legal name of the performing user and their associated workflow role (e.g., `Sunil Gaddi \n Loan Officer`).
*   **Column 4: Category Classification Badge**: Color-coded, rounded pill container tags identifying the type of system event:
    *   *Orange Pill Badge Layout*: Labeled `Data Change`. Uses a left-aligned inline pencil icon tool element.
    *   *Blue Pill Badge Layout*: Labeled `Status Change`. Uses a left-aligned inline double horizontal swap arrow icon tool element.
    *   *Light Blue Pill Badge Layout*: Labeled `Communication`. Uses a left-aligned inline envelope message icon tool element.
    *   *Purple Pill Badge Layout*: Labeled `Compliance`. Uses a left-aligned inline shield icon element. Applied to all Reg Z, ECOA, and BSA/AML-driven events — including initial disclosure delivery, Right of Rescission notice delivery, adverse action notice issuance, and OFAC screening results.
    *   *Grey Pill Badge Layout*: Labeled `System`. Uses a left-aligned inline gear settings icon tool element.
*   **Column 5: Log Entry Context String**: Long-form description detail detailing exactly what parameters or attributes altered within the application folder database.

---

## Automated Ingestion Audit Log Ingestion (HELOC Context Scenarios)

The table below maps out seven standardized processing logs generated during a HELOC loan lifecycle, illustrating exactly how the column elements align sequentially inside the ledger layout:

| Exp | Timestamp | Operating Agent & Role | Category Badge | Description Event String Text |
|---|---|---|---|---|
| `>` | Jun 16, 2026, 10:57 PM | Tarun Kaneria <br> Underwriter | `Data Change` (Orange) | Primary Applicant - Monthly gross income adjusted from $4,000.00 to $5,500.00 |
| `>` | Jun 03, 2026, 06:32 PM | Tarun Kaneria <br> Underwriter | `Status Change` (Blue) | Assignee changed from Unassigned to tarun.kaneria@creditunion.com |
| `>` | Jun 03, 2026, 06:31 PM | Sunil Gaddi <br> Loan Officer | `Communication` (Light Blue) | Note added (note: Automated income tax verification payload verified manually) by LO |
| `v` | Jun 03, 2026, 06:31 PM | System <br> System | `System` (Grey) | Credit report pulled from Equifax Bureau Infrastructure by System |
| `>` | Jun 03, 2026, 06:31 PM | System <br> System | `Data Change` (Orange) | Property information updated: Street Address, Property Type, Occupancy, Property Value, Existing Mortgage Balance |
| `>` | Jun 03, 2026, 06:31 PM | System <br> System | `Compliance` (Purple) | Initial HELOC disclosures sent to applicant via email (Reg Z §1026.40(b)) |
| `>` | Jun 03, 2026, 06:31 PM | Sunil Gaddi <br> Loan Officer | `Status Change` (Blue) | HELOC Application received via Member Online Banking Portal channel |
| `>` | Jun 03, 2026, 08:15 PM | System <br> System | `Compliance` (Purple) | OFAC/Watchlist screening completed for John Doe — Result: Clear |
| `>` | Jun 17, 2026, 02:10 PM | Sunil Gaddi <br> Loan Officer | `Communication` (Light Blue) | Signing envelope "HELOC Closing Package" dispatched to applicant for e-signature |
| `>` | Jun 17, 2026, 04:45 PM | John Doe <br> Borrower | `Communication` (Light Blue) | Signing envelope "HELOC Closing Package" completed — all documents signed by all required signers |
| `>` | Jun 17, 2026, 04:45 PM | System <br> System | `Compliance` (Purple) | Right of Rescission notice delivered to John Doe. ROR period begins Jun 17, 2026. Expires Jun 21, 2026 (Reg Z §1026.23) |
| `>` | Jun 21, 2026, 12:00 AM | System <br> System | `Compliance` (Purple) | Right of Rescission period expired — application is Safe to Fund as of Jun 21, 2026 |
| `>` | Jun 16, 2026, 03:00 PM | System <br> System | `Compliance` (Purple) | Adverse action notice generated — application #6475817801871030A denied. Reason(s) stated. Notice sent to applicant (Reg B §1002.9) |

---

## Row Expansion Layout Detail (Calculated Calculator Variable Snapshots)

When an audit row tracking structural plan computations is toggled to an expanded state (indicated by a downward-pointing row chevron `v`), the system generates an inline, nested panel block directly beneath that specific row entry line.

*   **Sub-Panel Background Wrapper**: Solid light grey background tray panel with interior padding offsets to frame details clearly.
*   **Grid Content Container**: Groups altered parameters inside pill-shaped rounded inline badges with soft green backgrounds.
*   **Field Block 1 (Approved Credit Limit)**: Displays the approved HELOC credit line. Text block layout: `Approved Credit Limit: ` followed by soft green value container badge reading **$150,000.00**.
*   **Field Block 2 (Current APR)**: Displays the interest rate at the time of the event. Text block layout: `Current APR: ` followed by soft green value container badge reading **10.00%**.
*   **Field Block 3 (Draw Period Payment)**: Displays the monthly interest-only payment during the draw period. Text block layout: `Draw Period Payment: ` followed by soft green value container badge (e.g., **$1,250.00**).
*   **Field Block 4 (Repayment Period Payment)**: Displays the fully-amortized monthly payment after the draw period ends. Text block layout: `Repayment Period Payment: ` followed by soft green value container badge (e.g., **$1,647.33**).

---

## Core System Operations & Data Business Logic

### 1. Automated Lifecycle Event Tracking
The audit engine relies on database-level event hooks linked to the data models of each tab sheet. Any submission action (e.g., clicking the final global `Save` on Tab 03 Collateral or Tab 04 Processing) executes an asynchronous tracking loop thread. This routine serializes the target before-and-after attributes, captures the logged user context token parameters, handles timestamp generation from synchronized system clocks, and appends the outcome to the ledger log matrix without manual user entry.

### 2. Filter Interlocking and Search Token Query Execution
The toolbar filters operate interactively as a unified boolean query structure.
*   Typing an alphanumeric text string (e.g., searching an identifier text like `tarun`) limits active grid rendering instantly.
*   Simultaneously selecting item checkboxes inside the `Event Type` dropdown (e.g., checking `Data Change`) modifies the parent string filter to match both rules. The summary text field recalibrates continuously to track the current list count (e.g., `Showing 2 of events`).

### 3. Expanded Field Parameter Auditing
The sub-panel tray snapshot logic runs a specific historical comparison routine. When an application field experiences an execution recalculation (such as changing a calculator value inside Tab 04 processing), the system caches a micro-record of the key financial fields. Expanding the row injects these values directly into the green pill components, giving underwriters a clear picture of exactly what math variables shifted during that transaction milestone without distorting the current operational baseline metrics.

---

## API Integration Mapping

| Endpoint Uniform Resource Tracker | Operational Network Trigger | Technical Notes |
|---|---|---|
| `GET /api/v1/audit/application-history?id={id}` | Sub-Tab Target Selection | Pulls full historical database logs matching the current application ID to render the log list. |
| `GET /api/v1/audit/event-delta-details?eventId={id}` | Clicking Row Expand Chevron Arrow | Queries historical backup cache snapshots to extract the specific numeric loan variables displayed inside the light grey expanded tray view. |
| `GET /api/v1/audit/export-pdf?id={id}&filters={params}` | Clicking `Print` Action Button | Dispatches active filter strings to standard report rendering engines to compile printable landscape document summaries. |
| `GET /api/v1/audit/export-csv?id={id}&filters={params}` | Clicking `Export (CSV)` Button | Returns the currently filtered audit log rows as a comma-separated values file for use in spreadsheet tools or submission during regulatory examinations. |

---

## Code Reference
- Component: `heloc-lo-portal/src/components/audit/`
  - `TabLevelNavigation`
  - `AuditFilterWorkspace`
    - `DateRangePickerOverlay`
    - `FilterSelectDropdown`
  - `AuditLogMatrix`
    - `LogMatrixRow`
    - `HistoricalVariableExpansionTray`

---

## Error Handling & Interface Warning States

*   **Database Lookup Connectivity Drop**: If database communication lapses while navigating to the tab or filtering logs, the main log card body panel locks, preserves search bar selections, hides empty lists, and populates a warning text message block: *“Audit Sync Error: Failed to pull folder activity records database lines. Check your network state and retry the filter selection.”*
*   **Print Compilation Queue Failure**: Clicking `Print` during background calculating sequences or reporting service drops flags an inline error notification under the filter row: *“Export Warning: System failed to compile the active print log stream. Close background windows and retry printing.”*
*   **Null Search Result Fallback State**: If custom text entries typed into the search events bar fail to match any entries in the history logs, the list items collapse and display a fallback notification layout: *“No matching system events found for the entered filter conditions.”*

```