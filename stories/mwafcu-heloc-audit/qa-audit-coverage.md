# QA: HELOC LOS — Audit Trail Tab Test Coverage

**Spec reference:** `products/heloc/journeys/los/10-audit.md`
**Client:** MidWest America FCU
**Engineering Group:** QA

---

## User Story

As a QA engineer, I want comprehensive test coverage for the HELOC LOS Audit Trail tab, so that all log matrix rendering, filter behaviors, row expansion, category badge logic, CSV/PDF export, and all error states are verified before MWAFCU UAT.

---

## Business Context

- **Current pain:** No HELOC LOS audit trail view exists on the Algebrik platform for MWAFCU — net-new functionality with no existing regression baseline.
- **Scope IN:** All behaviors in `10-audit.md` — filter toolbar (text, date range, event type, user role), log matrix (5 columns), row expansion tray, 5 category badge types, Export CSV, Print/PDF, all 3 error states, immutability of the audit log.
- **Scope OUT:** Any write operations, all other LOS tabs.
- **Impact:** MWAFCU Loan Officers, Underwriters, Processors — UAT readiness gate.

---

## Acceptance Criteria

**AC1: Tab load — filter bar and matrix render**
Audit Trail tab opens → filter bar renders with all 7 controls: Search input, Date Range, Event Type, User Role, Clear Filters, Export (CSV), Print. Audit log matrix renders with all application history rows.

**AC2: Log matrix — 5 columns present**
Each row contains: expand chevron (`>`), timestamp (two-line: date + time), agent (two-line: name + role), category badge (color-coded pill + icon), description string. All 5 columns verified on at least one row of each category type.

**AC3: Category badge — all 5 types**
Verify color and icon for each badge type present in the log:
- `Data Change` — orange pill, pencil icon
- `Status Change` — blue pill, double-arrow icon
- `Communication` — light blue pill, envelope icon
- `Compliance` — purple pill, shield icon
- `System` — grey pill, gear icon

**AC4: Row count label — dynamic**
On load: `Showing X of events` matches total row count. After any filter → label updates to reflect filtered count in real time.

**AC5: Row expansion — tray renders**
Click `>` on a row with `hasExpansionData = true` → chevron rotates to `v` → light grey tray expands inline. Tray contains 4 green pill badges: `Approved Credit Limit`, `Current APR`, `Draw Period Payment`, `Repayment Period Payment`. Click `v` → tray collapses. Multiple rows can be expanded simultaneously.

**AC6: Row expansion — no expansion data**
Click `>` on a row with `hasExpansionData = false` → no tray renders. Verify chevron is non-interactive or absent for rows without financial snapshots.

**AC7: Search filter — text match**
Type `tarun` in search bar → only rows with "tarun" in the description render. Row count updates. Clear search → all rows re-render.

**AC8: Date Range filter**
Select a start and end date → only rows within that range render. Row count updates. Clear Filters → full log re-renders.

**AC9: Event Type filter — single select**
Select `Compliance` only → only purple-badged Compliance rows render. Row count updates.

**AC10: Event Type filter — multi-select**
Select `Data Change` + `Status Change` → rows of both types render; all other types hidden. Row count reflects combined count.

**AC11: User Role filter — multi-select**
Select `System` + `Loan Officer` → rows for both roles render. Row count updates.

**AC12: Combined filters**
Apply text search + date range + event type + user role simultaneously → only rows matching ALL criteria render (boolean AND). Row count reflects intersection.

**AC13: Clear Filters**
With multiple active filters → click `Clear Filters` → text cleared, date range reset, all checkboxes unchecked, full unfiltered log re-renders.

**AC14: Export CSV**
Click `Export (CSV)` with no filters → CSV downloads with columns: Timestamp, Agent Name, Agent Role, Category, Description. Apply filters then export → CSV contains only filtered rows. Filename = `audit-log-{applicationId}.csv`.

**AC15: Print**
Click `Print` → browser print dialog opens. Print output is formatted as a landscape document with application ID in header and filtered log rows.

**AC16: No results state**
Apply filter that matches zero rows → matrix body collapses → message reads exactly: `"No matching system events found for the entered filter conditions."`

**AC17: Audit Sync Error state**
Simulate database unavailable on tab load → full-width error message reads exactly: `"Audit Sync Error: Failed to pull folder activity records database lines. Check your network state and retry the filter selection."`

**AC18: Print/Export failure state**
Simulate export service failure → inline error below filter bar reads exactly: `"Export Warning: System failed to compile the active print log stream. Close background windows and retry printing."`

**AC19: Audit log immutability**
Attempt POST/PUT/PATCH/DELETE to any audit endpoint → 405 returned. No audit log entry can be created, modified, or deleted via the audit tab endpoints.

**AC20: Compliance events — correct badge and description**
Verify at least 3 Compliance events log correctly end-to-end: initial HELOC disclosure sent (Reg Z §1026.40(b)), ROR notice delivered (Reg Z §1026.23), adverse action notice generated (Reg B §1002.9). All render with purple Compliance badge.

---

## Definition of Done

- [ ] All 20 ACs have written test cases with pass/fail criteria
- [ ] All 5 category badge colors and icons verified
- [ ] Row expansion tray renders correct 4 green pill values from historical snapshot (not current values)
- [ ] All 4 filters verified independently and in combination
- [ ] Row count label updates dynamically on every filter change
- [ ] CSV export verified: correct columns, correct filename, filtered rows only
- [ ] PDF export verified: landscape format, application ID in header
- [ ] All 3 error states render with exact message text
- [ ] Audit log immutability verified — no write operations accepted
- [ ] QA lead sign-off before MWAFCU UAT begins

---

## Open Items

None — Audit tab is fully specced.

---

## Audit Trail Events

No separate audit events for QA — the Audit tab is the audit log viewer; it does not write to itself.

---

## Error Messages

No separate error messages for QA — error message accuracy is validated against the exact text specified in the FE and BE stories.
