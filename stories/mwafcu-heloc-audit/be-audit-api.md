# BE: HELOC LOS — Audit Trail Tab API

**Spec reference:** `products/heloc/journeys/los/10-audit.md`
**Client:** MidWest America FCU
**Engineering Group:** Backend

---

## User Story

As the HELOC LOS backend, I want to expose all Audit Trail tab API endpoints — application history retrieval with server-side filtering, row expansion delta details, PDF export, and CSV export — so that the FE renders a complete, filterable, immutable audit ledger for every HELOC application.

---

## Business Context

- **Current pain:** No HELOC LOS audit history API exists on the Algebrik platform for MWAFCU.
- **Post-implementation state:** Backend serves the full chronological event log for any application, supports server-side filtering by text, date, event type, and user role, returns expansion snapshots of financial variables captured at event time, and generates filtered CSV and PDF exports.
- **Scope IN:** All 4 endpoints in `10-audit.md` — application-history, event-delta-details, export-csv, export-pdf.
- **Scope OUT:** Any write operations to the audit log (audit entries are appended by event hooks in other tabs, not from this endpoint set). All other LOS tabs.
- **Impact:** All MWAFCU HELOC applications.

---

## Acceptance Criteria

**AC1: Application history — GET /api/v1/audit/application-history?id={applicationId}&search={text}&startDate={date}&endDate={date}&eventType={types}&userRole={roles}**

Response:
```json
{
  "totalCount": "number",
  "filteredCount": "number",
  "events": [
    {
      "eventId": "string",
      "timestamp": "ISO 8601",
      "agent": {
        "name": "string",
        "role": "Loan Officer | Underwriter | Processor | Borrower | System"
      },
      "category": "Status Change | Data Change | Communication | Comment | Compliance | System",
      "description": "string",
      "hasExpansionData": "boolean"
    }
  ]
}
```

- Returns all events for the application when no filters are passed
- `search` — case-insensitive substring match against `description` field
- `startDate` / `endDate` — inclusive date range filter on `timestamp`
- `eventType` — comma-separated list; filters to matching `category` values
- `userRole` — comma-separated list; filters to matching `agent.role` values
- All filters combine as boolean AND
- `hasExpansionData: true` only for rows that have a cached financial variable snapshot
- Results ordered chronologically descending (most recent first)

**AC2: Event delta details — GET /api/v1/audit/event-delta-details?eventId={id}**

Response:
```json
{
  "eventId": "string",
  "approvedCreditLimit": "number | null",
  "currentApr": "number | null",
  "drawPeriodPayment": "number | null",
  "repaymentPeriodPayment": "number | null"
}
```

- Only valid for events where `hasExpansionData = true` — returns 404 otherwise
- Values reflect the financial variable state captured at the moment the event was recorded (historical snapshot, not current application values)
- All 4 fields may be null if the snapshot was recorded before that value was calculated

**AC3: CSV export — GET /api/v1/audit/export-csv?id={applicationId}&filters={params}**

- Accepts the same filter params as AC1
- Returns a `.csv` file with headers: `Timestamp`, `Agent Name`, `Agent Role`, `Category`, `Description`
- Applies all active filters before generating the file
- Response headers: `Content-Type: text/csv`, `Content-Disposition: attachment; filename="audit-log-{applicationId}.csv"`

**AC4: PDF export — GET /api/v1/audit/export-pdf?id={applicationId}&filters={params}**

- Accepts the same filter params as AC1
- Returns a `.pdf` file formatted as a landscape document — application ID in header, timestamp of export, filtered log rows
- Response headers: `Content-Type: application/pdf`, `Content-Disposition: attachment; filename="audit-log-{applicationId}.pdf"`

**AC5: Audit log immutability**
The audit history endpoints are read-only. No endpoint in this set accepts POST, PUT, PATCH, or DELETE. Audit entries are appended exclusively by event hooks registered in other tabs (Application, Collateral, Processing, Membership, E-Sign, Funding). Any attempt to write via these endpoints returns 405.

**AC6: Database unavailable**
If the audit log database is unreachable → return 503 with message: `"Audit Sync Error: Failed to pull folder activity records database lines. Check your network state and retry the filter selection."`

**AC7: Export service failure**
If PDF/CSV compilation fails → return 502 with message: `"Export Warning: System failed to compile the active print log stream. Close background windows and retry printing."`

---

## Definition of Done

- [ ] AC1: application-history returns correct schema; all 4 filters work independently and combined; ordered descending by timestamp
- [ ] AC1: `hasExpansionData` correctly set only for rows with cached financial snapshots
- [ ] AC2: event-delta-details returns historical snapshot values; 404 for events without expansion data
- [ ] AC3: CSV export applies active filters; correct headers and filename
- [ ] AC4: PDF export applies active filters; landscape format with application ID and export timestamp
- [ ] AC5: all audit endpoints reject write methods with 405
- [ ] AC6: 503 with exact message on database failure
- [ ] AC7: 502 with exact message on export compilation failure

---

## Open Items

None — Audit API is fully specced.

---

## Audit Trail Events

No audit trail events — the Audit tab API only reads the audit log; it does not write to it.

---

## Error Messages

| Error Scenario | User Message |
|----------------|--------------|
| Database unreachable on history fetch | Audit Sync Error: Failed to pull folder activity records database lines. Check your network state and retry the filter selection. |
| PDF or CSV compilation failure | Export Warning: System failed to compile the active print log stream. Close background windows and retry printing. |
