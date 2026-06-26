# FE: HELOC LOS — Audit Trail Tab

**Spec reference:** `products/heloc/journeys/los/10-audit.md`
**Client:** MidWest America FCU
**Engineering Group:** Frontend

---

## User Story

As a Loan Officer or Underwriter, I want a filterable Audit Trail tab in the HELOC LOS, so that I can review the complete immutable activity ledger for a HELOC application including all data changes, status transitions, compliance events, and system actions.

---

## Business Context

- **Current pain:** No HELOC LOS audit trail view exists on the Algebrik platform for MWAFCU.
- **Post-implementation state:** All stakeholders can view the full chronological event log for any HELOC application, filter by text, date range, event type, and user role, expand individual rows to see financial variable snapshots, and export the log as CSV or PDF.
- **Scope IN:** All UI in `10-audit.md` — filter toolbar, audit log matrix (5 columns), row expansion tray, 5 category badge types, Export CSV, Print, all 3 error states.
- **Scope OUT:** Any editable inputs, all other LOS tabs.
- **Impact:** MWAFCU Loan Officers, Underwriters, Processors.

---

## Acceptance Criteria

**AC1: Tab load — filter bar and log matrix render**
Given the LO navigates to the Audit Trail tab
Then the filter bar renders with all 7 controls: Search events text input (magnifying glass icon), Date Range picker (calendar icon), Event Type dropdown, User Role dropdown, Clear Filters link, Export (CSV) outlined button, Print filled blue button
And the audit log matrix renders below with all rows from the application history

**AC2: Audit log matrix — 5 columns**
Each row contains:
- Column 1: `>` expand chevron (clickable)
- Column 2: Timestamp — stacked two-line block (date on line 1, time on line 2, e.g., `Jun 16, 2026` / `10:57 PM`)
- Column 3: Agent — stacked two-line block (name on line 1, role on line 2, e.g., `Sunil Gaddi` / `Loan Officer`)
- Column 4: Category badge (color-coded pill — see AC3)
- Column 5: Long-form description string

**AC3: Category badge colors and icons**
- `Data Change` — orange pill, pencil icon
- `Status Change` — blue pill, double-arrow swap icon
- `Communication` — light blue pill, envelope icon
- `Compliance` — purple pill, shield icon
- `System` — grey pill, gear icon

**AC4: Row count label**
Above the matrix: `Showing X of events` — updates dynamically as filters are applied.

**AC5: Row expansion — expand tray**
Given the LO clicks `>` chevron on a row with expansion data
Then the chevron rotates to `v` and a light grey tray panel expands inline beneath the row
And the tray contains 4 green pill value badges: `Approved Credit Limit: $X,XXX.XX`, `Current APR: X.XX%`, `Draw Period Payment: $X,XXX.XX`, `Repayment Period Payment: $X,XXX.XX`
And clicking `v` again collapses the tray

**AC6: Search filter — free-text**
LO types in the search bar → log rows filter in real time to show only entries whose description string contains the typed text. Row count label updates (e.g., `Showing 2 of events`).

**AC7: Date Range picker**
LO clicks Date Range → dual-month calendar overlay opens. LO selects start and end date → log rows filter to the selected date range. Clear Filters resets the date range.

**AC8: Event Type dropdown — multi-select**
LO clicks Event Type → overlay opens with internal search bar (placeholder: `Search plans...`) and 6 checkbox options:
`Status Change`, `Data Change`, `Communication`, `Comment`, `Compliance`, `System`
LO checks one or more → log rows filter to selected types. Row count label updates.

**AC9: User Role dropdown — multi-select**
LO clicks User Role → overlay opens with internal search bar and 5 checkbox options:
`Loan Officer`, `Underwriter`, `Processor`, `Borrower`, `System`
LO checks one or more → log rows filter to selected roles. Row count label updates.

**AC10: Combined filters**
All active filters (text + date range + event type + user role) apply simultaneously as a boolean AND. Row count reflects the combined result.

**AC11: Clear Filters**
LO clicks `Clear Filters` link → all active filters reset (text cleared, date range cleared, all checkboxes unchecked) → full unfiltered log re-renders.

**AC12: Export (CSV) button**
LO clicks `Export (CSV)` → browser downloads a CSV file of the currently filtered audit log rows.

**AC13: Print button**
LO clicks `Print` → browser print dialog opens. Print output renders the filtered log matrix as a formatted landscape document.

**AC14: No results state**
Active filters match zero log entries → matrix body collapses and displays exactly: `"No matching system events found for the entered filter conditions."`

**AC15: Audit Sync Error state**
Database unavailable on tab load or filter apply → full-width error message reads exactly: `"Audit Sync Error: Failed to pull folder activity records database lines. Check your network state and retry the filter selection."`

**AC16: Print/Export failure state**
Print or Export fails → inline error notification below filter bar reads exactly: `"Export Warning: System failed to compile the active print log stream. Close background windows and retry printing."`

---

## Definition of Done

- [ ] All 16 ACs implemented and verified
- [ ] All 5 category badge colors and icons correct
- [ ] Row expansion tray renders 4 green pill values
- [ ] All 4 filters work independently and combined
- [ ] Row count label updates dynamically
- [ ] CSV export downloads file; Print opens dialog
- [ ] All 3 error states render with exact message text

---

## Open Items

None — Audit tab is fully specced.

---

## Audit Trail Events

No audit trail events — the Audit tab is the audit log viewer; it does not write to itself.

---

## Error Messages

| Error Scenario | User Message |
|----------------|--------------|
| Database unavailable on load or filter | Audit Sync Error: Failed to pull folder activity records database lines. Check your network state and retry the filter selection. |
| Print/Export service failure | Export Warning: System failed to compile the active print log stream. Close background windows and retry printing. |
| No log entries match active filters | No matching system events found for the entered filter conditions. |
