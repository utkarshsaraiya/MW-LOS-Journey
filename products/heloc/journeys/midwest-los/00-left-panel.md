---
product: heloc
section: journeys/los
file: 00-left-panel
owner: Utkarsh Saraiya
status: Draft
last-updated: 2026-06-26
---

# LOS Left Panel — Global Navigation & Slide-Over System

## Purpose

The Left Panel is a persistent vertical navigation strip fixed to the left edge of every screen in the HELOC Loan Origination System. It is always visible regardless of which main tab the Loan Officer (LO) is on. The panel provides quick access to seven underwriting and workflow functions: Credit Report, Decision Outcome, Risk Status, Tasks, Conditions, Notes, and an expandable Other Actions section for administrative mutations. A "Go to Dashboard" button anchored at the bottom navigates back to the application queue without losing tab state.

Each of the first six items opens a dedicated right-side slide-over sheet without navigating away from the current main tab. The Other Actions section expands inline.

---

## Sections

- **LeftPanelContainer**: Vertical white card, fixed width, full viewport height. Navigation items are in a scrollable flex-column. The Go to Dashboard button is pinned below a border separator at the bottom.
- **CreditReportSlideOver**: Right-side sheet listing all three credit bureaus per applicant, with per-bureau fetch and select controls.
- **DecisionOutcomeSlideOver**: Right-side sheet showing the automated decision summary, a Loan Request & Decisioning collapsible, and a Modify Decision collapsible with LO edit controls.
- **RiskAnalysisSlideOver**: Wide right-side sheet (near full-screen width) with a three-column layout covering ID Records, External Fraud Indicators, and Bureau Alerts.
- **TasksSlideOver**: Right-side drawer listing pending and completed loan-officer tasks with checkbox toggles.
- **ConditionsSlideOver**: Right-side sheet with three accordion sections — Prior to Approval (PTA), Prior to Draw (PTD), Prior to Funding (PTF) — and an Add Condition dialog.
- **NotesSlideOver**: Right-side sheet with a message thread, an All Messages / To Me filter toggle, and a compose input with @-mention support.
- **OtherActionsExpander**: Inline collapsible section exposing Claim Application, Download LAR, and Withdraw Application actions.

---

## Technical UI Layout & Field Specifications

### 1. Left Panel Container

- **Width**: 260px, fixed.
- **Background**: White (`#ffffff`), rounded corners, subtle drop shadow.
- **Internal layout**: Flex column. Navigation items occupy the growing middle section (overflow-y scrollable). The Go to Dashboard button sits below the nav items section.
- **Dividers**: A 1px horizontal rule (`#E6E8EC`) separates every navigation item row from the next.
- **Go to Dashboard button**: Full-width, rounded border, blue outline, left-arrow icon, label `Go to Dashboard`. Positioned outside the scrollable nav area, after a border separator at the bottom of the panel. Navigates the LO back to the application queue dashboard.

---

### 2. Navigation Items — Top-Level Structure

Six items render in this fixed order, followed by the Other Actions expander:

| # | Label | Icon | Right Accessory | Interaction |
|---|---|---|---|---|
| 1 | Credit Report | Document/card icon | External link icon | Opens Credit Report slide-over |
| 2 | Decision Outcome | Award/medal icon | Status badge (color-coded by decision) + timestamp subtext | Opens Decision Outcome slide-over |
| 3 | Risk Status | Shield icon | Status badge (e.g., "Low Risk" in green) | Opens Risk Analysis slide-over |
| 4 | Tasks | Checkbox icon | `{completedCount}/{totalCount}` count embedded in label | Opens Tasks slide-over |
| 5 | Conditions | Clipboard icon | `{completedCount}/{totalCount}` count badge | Opens Conditions slide-over |
| 6 | Notes | File-text icon | Integer count badge (hidden when count = 0) | Opens Notes slide-over |
| 7 | Other actions | Settings/gear icon | ChevronDown (rotates 180° when expanded) | Expands inline sub-item list |

**Nav item layout:**
Each item is a full-width clickable row. It contains a left-side block (icon + label text, with optional subtext on a second line) and a right-side accessory aligned to the trailing edge. Hover state applies a light gray background. Active/selected state applies a primary-colored background tint with primary text color.

---

#### 2a. Credit Report Nav Item

- **Subtext** (below "Credit Report" label): `Updated on {date}` — format `MMM DD, YYYY`. Date reflects the timestamp of the most recent bureau pull.
- **Right accessory**: External link icon indicating a document opens in the slide-over.
- **Click**: Opens Credit Report slide-over.

#### 2b. Decision Outcome Nav Item

- **Status badge** (color-coded pill, right of label):
  - `approved` → green background, white text
  - `review` or `pending_documents` → orange background, white text
  - `rejected` / `declined` → red background, white text
  - null / unset → gray background, white text
- **Subtext**: Timestamp of the most recent status update. Format: `MMM DD, YYYY h:mm AM/PM`.
- **Click**: Opens Decision Outcome slide-over.

#### 2c. Risk Status Nav Item

- **Status badge**: Static label driven by the automated risk engine output. Default: `Low Risk` (green). May reflect other risk tiers as determined by the underwriting engine.
- **Click**: Opens Risk Analysis slide-over.

#### 2d. Tasks Nav Item

- **Label format**: `Tasks` with `{completedCount}/{totalCount}` count embedded.
- **Count data source**: Fetched from the tasks table scoped to the current application.
- **Click**: Opens Tasks slide-over.

#### 2e. Conditions Nav Item

- **Label**: `Conditions`.
- **Count badge** (right accessory): `{completedCount}/{totalCount}`. Represents conditions that have been marked Approved or Waived out of the total condition set.
- **Click**: Opens Conditions slide-over.

#### 2f. Notes Nav Item

- **Label**: `Notes`.
- **Count badge** (right accessory): Integer count of messages in the application's conversation thread. Hidden when count = 0.
- **Click**: Opens Notes slide-over.

#### 2g. Other Actions Nav Item

- **Label**: `Other actions`.
- **Right accessory**: ChevronDown icon. Rotates 180° when the section is open.
- **Click**: Toggles the inline sub-item list. Does not open a slide-over.

**Expanded sub-items:**

**Claim Application**
- Renders as a full-width left-justified ghost button with a user-check icon.
- **State: unclaimed** — label `Claim Application`. Active and clickable.
- **State: claimed by current LO** — label `Claimed by you`. Disabled.
- **State: claimed by another LO** — label `Claim Application`. Active; clicking opens a reassignment confirmation dialog.
- **State: claim in progress** — label `Claiming…`. Disabled.
- **Confirmation dialog (initial claim)**:
  - Title: `Claim Application`
  - Body: `Are you sure you want to claim this application? This will assign you as the loan officer for this application.`
  - Buttons: `Cancel` (outlined) | `Claim Application` (primary; disabled while claim is processing)
- **Confirmation dialog (reassignment)**:
  - Title: `Reassign Application`
  - Body: `This application is currently assigned to another loan officer. Are you sure you want to reassign it to yourself?`
  - Buttons: `Cancel` (outlined) | `Reassign to Me` (primary; disabled while processing)
- **On confirm**: Updates `loan_officer_id` on the application record. Creates default LO task set if none exists. Opens Tasks slide-over on success.

**Download LAR**
- Visible only after a Loan Application Register (LAR) record has been submitted for this application (i.e., when `lar_submitted_at` is populated).
- Renders with a download icon. Right-aligned subtext shows the LAR submission date: `MM/DD/YYYY`.
- **Click**: Generates and downloads the HMDA LAR CSV file for the application. Used for HMDA reporting when an application is denied or withdrawn.

**Withdraw Application**
- Visible as an action item. See Open Items #3 for full specification of the confirmation dialog and downstream status effect.

---

## Slide-Over Panel Specifications

### 3. Credit Report Slide-Over

- **Width**: 60% of viewport (right-anchored sheet).
- **Header**: `Credit Reports` title + border-bottom. Close control at top right.
- **Body**: Accordion with one item per applicant. All accordion items are open by default. For joint applications, two accordion items render — primary applicant first, co-applicant second.

**Accordion trigger row** (applicant header):
- Left: applicant full name (bold) + currently-selected bureau score (large, green) + score model text (small, muted).
- Right: External link icon (opens PDF of the selected bureau report in a new tab) + selected bureau badge (e.g., `TransUnion is Selected`, green tint).

**Bureau rows** (three per applicant: TransUnion, Experian, Equifax):

| State | Row background | Left content | Right button |
|---|---|---|---|
| Fetched + Selected | Blue tint (`bg-blue-50`) | Bureau name + model + score (green, large) + fetch date | `Selected` (solid blue, disabled) |
| Fetched, not selected | White | Bureau name + model + score + fetch date | `Select` (outlined) |
| Not yet fetched | White | Bureau name + model only | `Fetch` (outlined) |

- **Primary badge**: `Primary` outline badge shown next to the initially-fetched bureau name.
- **Fetch action**: Initiates a bureau pull for that bureau. On success, populates score and fetch date.
- **Select action**: Sets that bureau as the active score for the applicant. For the primary applicant, persists the selected score to local state so the right panel and Ratios sub-tab reflect the LO's chosen bureau score. For the co-applicant, persists to the application record.

**Footer**: Right-aligned `Done` button (primary fill). Closes the slide-over.

---

### 4. Decision Outcome Slide-Over

- **Width**: 60% of viewport (right-anchored sheet).
- **Header**: Back arrow (closes slide-over) + `Decision Outcome` title + border-bottom.
- **Body**: Three sections stacked vertically with spacing.

#### Section A — Final Decision Summary Banner

A gray card displaying the current approved state for the application.

| Field | Label | Notes |
|---|---|---|
| Final Credit Limit | `Final Credit Limit` | Populated from the approved sanction record. Displays `—` when status = `review`. |
| Final APR (TILA) | `Final APR (TILA)` | TILA-compliant APR from the loan calculation. Displays `—` when status = `review`. |
| Draw Period | `Draw Period` | Number of months. Sourced from the sanction record. |
| Repayment Period | `Repayment Period` | Number of months. Sourced from the sanction record. |
| Underwriter | `Underwriter` | Name of the LO who last modified the decision. Defaults to `BRE` (automated engine) until an LO edits the decision. |
| Final Decision | `Final Decision` | Color-coded status badge. States: `Review` (orange), `Approved` (green), `Denied` (red), `Pending` (gray). |

#### Section B — Loan Request and Decisioning (collapsible, default open)

Trigger: `Loan Request and Decisioning` heading + ChevronDown toggle.

Content:
- **Requested Amount**: Single read-only value row. Pulled from the application record.
- **Automated decisioning status**: Label (`Automated decisioning status`) + subtext (`You can modify the decision by specifying reason`) + status badge (right-aligned).
- **Approved Amount** and **APR (TILA)**: Two side-by-side read-only fields. Each shows `—` when automated status = `review`.
- **Decision Reason**: Bulleted list of the automated engine's decision factors (e.g., reason codes from the BRE output).

#### Section C — Modify Decision (collapsible, default closed)

Trigger: `Modify Decision` heading + ChevronDown toggle.

In read-only mode (default):
- All fields are disabled. Footer shows `Edit Decision` button.

In edit mode (after clicking `Edit Decision`):
- **Final Decision dropdown**: `Approved` | `Denied` | `Review` | `Pending`.
- **Amount**: Read-only display of the approved credit line (not editable for HELOC — amount is set in the Processing tab).
- **Rate (TILA APR)**: Read-only display.
- **Rate Exception Reason**: Bulleted list (default: `NA`).
- **Internal Decision Comments**: Multiline textarea. Placeholder: `Type Here`.

Footer button toggles between `Edit Decision` (read-only mode) and `Save` (edit mode).

**Save action**: Updates `loan_applications.status` to the selected decision value. Shows success toast. Attributes the decision to the current LO (sets underwriter name). Triggers application data refresh across all panels.

#### Section D — HMDA / LAR Submission (conditional)

Visible only when the final decision is `Denied` or `Rejected`.

- **Label**: `HMDA / LAR Submission`
- **Description**: `Submit Loan Application Register data for denied application`
- **Submit LAR button**: Generates and downloads the HMDA LAR CSV. Persists a submission timestamp to the application record. Disabled after submission.
- **Post-submission state**: Button replaced by a `Submitted` badge (green). Message: `LAR data has been submitted for this application.`

---

### 5. Risk Analysis Slide-Over

- **Width**: Near full-screen (approximately 95–98% of viewport width). Minimum width: 1200px.
- **Header**: Back arrow (closes slide-over) + `Risk Analysis` title (left) | `Risk Score: Low Risk` badge (right, green).
- **Applicant tab bar**: One tab per borrower. Format: `{Full Name} (Primary)` and `{Full Name} (Co-borrower)`. Active tab: primary-colored background. Tab bar is hidden for single-applicant files (the single applicant's data fills the full width).
- **Body**: Three-column equal-width grid.

#### Column 1 — ID Records, Watchlist Screening, Selfie Verification

**ID Records card:**
- Header: `ID Records` + `Review Documents` link (opens document viewer).
- Row: `Identification` → `✓ Verified` (green) or `✗ Mismatch` (red + mismatch detail subtext).
- Row: `Address` → `✓ Verified` or `✗ Mismatch` with subtext (e.g., `Address on license differs from application`).
- Row: `Income` → `✓ Verified` or `✗ Mismatch`.

**Watchlist Screening card:**
- Header: `Watchlist Screening`.
- Row: `OFAC` → `✓ Clear` (green badge) or flagged state.

**Selfie Verification card:**
- Header: `Selfie Verification`.
- Row: `Face Matching` → percentage match result (e.g., `100% Matched`, green) or mismatch indicator.

#### Column 2 — External Fraud Indicators card

- Header: `External Fraud Indicators`.
- Three fraud score rows, each showing:
  - Score name (Bankcard Fraud Score / Retail Fraud Score / Synthetic Fraud Score)
  - Score value over max (e.g., `185/999`), green when in acceptable range
  - Warning code summary (`✓ No warning codes` in green, or a list of active warning codes)
- **Follow-up Actions**: `✓ No follow-up actions required` when clean; otherwise a list of required LO actions.

#### Column 3 — Bureau Alerts card

- Header: `Bureau Alerts` + `Finances` category badge.
- **Inquiries** (3-column mini-grid): counts for Last 30 days | Last 60 days | Last 90 days.
- **Late payments** (3-column mini-grid): counts for Last 30 days | Last 60 days | Last 90 days.
- **Credit Model Factors**: list of code + description pairs (e.g., `CF01 Length of credit history`).
- **Bankruptcy Model Factors**: bankruptcy score (right-aligned, large) + list of code + description pairs (e.g., `BK01 Low debt-to-income ratio`).

**Footer action buttons** (right-aligned, border-top):
- `Reject Application` (outlined, X-circle icon): see Open Items #5.
- `Sanction` (primary, warning icon): see Open Items #6.

---

### 6. Tasks Slide-Over

- **Width**: 400px right-anchored drawer (not a sheet component). Backdrop overlay behind it.
- **Header**: X close button + `Task` title.
- **Body** (scrollable):
  - Heading: `Things To Do`
  - **Completed section** (if any): heading `Complete` + list of task rows with a checked checkbox and strikethrough text.
  - **Pending section** (if any): heading `Pending` + list of task rows with an unchecked checkbox and regular text.
  - **Empty state**: `No tasks found for this application.` (centered, muted text).

**Task row**: checkbox (toggleable) + task title + optional description in parentheses.

**Checkbox toggle behavior**: Clicking a checkbox flips the task between `completed` and `pending` status. Persists the new status to the task record. Shows a success toast on toggle.

**Task data scope**: Fetches tasks for the current application where `assignee_role = loan_officer`, ordered by creation date ascending. If the application has not been claimed (no `loan_officer_id` set), the task list is empty.

**Default task set** (created automatically when an LO claims the application, only if no LO tasks already exist):

| # | Title | Status on creation |
|---|---|---|
| 1 | Confirm You Claimed the Loan | Completed (auto) |
| 2 | Review Application Details | Pending |
| 3 | Verify Income Documentation | Pending |
| 4 | Calculate Payment Terms | Pending |
| 5 | Finalize Loan Documentation | Pending |

*Note: See Open Items #9 for HELOC-specific task definitions.*

**Real-time sync**: Subscribes to `INSERT`, `UPDATE`, and `DELETE` events on the tasks table filtered by application ID. Task list updates live without requiring a panel close/reopen.

---

### 7. Conditions Slide-Over

- **Width**: 60% of viewport (right-anchored sheet).
- **Header**: Back arrow + `Conditions` title + border-bottom.
- **Sub-header**: Full-width search input. Placeholder: `Search by condition name…`. Filters all three accordion sections in real time as the LO types.
- **Body**: Accordion with three items, all open by default.

#### Three Accordion Sections

| Section key | Section label |
|---|---|
| PTA | Prior to Approval (PTA) |
| PTD | Prior to Draw (PTD) |
| PTF | Prior to Funding (PTF) |

Each section header row includes a right-aligned `+ Add Conditions` button (outlined, small). Clicking it opens the Add Condition dialog pre-set to that section, without collapsing the accordion.

**Condition table** (inside each accordion section):

| Column | Width | Content |
|---|---|---|
| Conditions | ~33% | Condition name text |
| Status | ~17% | Editable dropdown: `Pending` (orange text) / `Approved` (green text) / `Waived` (blue text) |
| Comment | ~33% | Inline editable text input |
| Action | ~17% | Edit icon + Eye icon + Delete icon (only for user-added conditions) |

- **Edit icon**: Opens an edit state for the condition row (full spec: see Open Items #7).
- **Eye icon**: Navigates to the Documentation tab to the matching document upload entry for this condition.
- **Delete icon**: Visible only for conditions added by the LO (not pre-existing system conditions). Removes the row immediately with no confirmation dialog.
- **Pre-existing conditions**: Status dropdown and Comment field are editable. The row cannot be deleted.

**Default conditions (system pre-populated for HELOC):**

*Prior to Approval (PTA):*
1. Primary Borrower Government Issued Photo ID
2. Paystubs for last 30 days
3. Bank statements for last 2 months
4. Property tax assessment
5. Homeowners insurance declaration page

*Prior to Draw (PTD):*
1. Appraisal Report
2. Title Commitment
3. Final Credit Report

*Prior to Funding (PTF):*
1. Clear to Close Letter
2. Hazard Insurance Binder
3. Final Walk-through Certification
4. Loan Closing Disclosure Review

#### Add Condition Dialog

- **Trigger**: `+ Add Conditions` button on any section header.
- **Title**: `Add New Condition`.
- **Fields**:
  - `Section` dropdown (pre-filled to the section the button was in): `Prior to Approval (PTA)` / `Prior to Draw (PTD)` / `Prior to Funding (PTF)`.
  - `Condition Name` text input.
- **Footer**: `Cancel` | `Add Condition`. The `Add Condition` button is disabled until both fields are populated.
- **On confirm**: Appends a new condition row to the selected section with `status: Pending`, empty comment, and `isPreExisting: false` (enabling the delete icon for LO-added rows).

---

### 8. Notes Slide-Over

- **Width**: 600px right-anchored sheet. No default close button in the top-right corner.
- **Header**:
  - Back arrow (closes slide-over) + `Notes & Messages` title.
  - Filter toggle (full-width, two options):
    - `All Messages` — displays every message in the application thread.
    - `To Me` — filters to messages where the LO is the explicit recipient.
- **Message thread** (scrollable, flex-grow):
  - Messages render in chronological order, oldest at top.
  - **Own messages**: right-aligned card, background `#F1F5FF`, left border, max-width 80% of panel.
  - **Other messages**: left-aligned card, background `#F1F5FF`, max-width 80%.
  - Below each message: sender name + optional directed-to indicator (`→ {recipient name}`) + timestamp (`h:mm:ss AM/PM`).
  - Applicant suffix: `(Applicant)` appended to name when the sender or recipient is the loan applicant.
  - `To you` microtext shown on incoming directed messages when filter = `All Messages`.
  - **Empty state (All Messages)**: `No messages yet. Start a conversation!`
  - **Empty state (To Me)**: `No messages addressed to you yet.`
- **Compose area** (border-top):
  - Resizable textarea (h-10 default). Placeholder: `Type your message… Use @ to mention someone`.
  - `Enter` (without Shift) sends the message.
  - Send button (send icon, right of textarea). Disabled when the message body is empty after stripping @-mention prefix.
  - **@-mention autocomplete**: Typing `@` opens a suggestion popup showing mentionable users on this application (other LOs, underwriters, the applicant). Arrow keys navigate the list, Enter selects, Escape dismisses.
  - **Mention chip**: Below the textarea, when a mention is selected: `Message will be sent to: {first name} {last name}`.
  - The @-mention prefix is stripped from the sent message body; the resolved recipient ID is stored separately as `receiver_id` on the message record.

---

## Business Logic & Execution Rules

### 1. Slide-Over Mutual Exclusivity
Only one slide-over is open at a time. Opening a new slide-over closes the currently open one. The Other Actions expander can be open simultaneously with a slide-over.

### 2. Credit Score Selection Persistence
When the LO selects a bureau in the Credit Report slide-over, the primary applicant's chosen score is persisted to browser local storage and a `credit-score-updated` DOM event is dispatched. Components consuming the credit score (the right panel summary, the Ratios sub-tab in Processing) listen for this event and re-read from local storage without requiring a full page reload.

### 3. Decision Status Propagation
Saving a modified decision in the Decision Outcome slide-over updates `loan_applications.status` in the database and triggers a full application data re-fetch. All components that show decision status — the Decision Outcome nav badge, the top bar status pill, the right panel — update automatically.

### 4. Claim Application Flow
1. LO clicks `Claim Application`.
2. Confirmation dialog renders with appropriate copy (initial claim vs. reassignment).
3. On confirm: `loan_officer_id` is patched to the current user's ID.
4. System checks whether any `loan_officer` tasks already exist for this application. If none exist, the default task set (5 tasks) is created.
5. Tasks slide-over opens automatically on success.
6. If another LO claimed between the dialog opening and confirmation, the system shows a "Already Claimed" error toast without changing state.

### 5. Conditions Count Badge
The count badge on the Conditions nav item reflects `{approved or waived conditions}/{total conditions}`. It is derived from the `condition_requirements` database table scoped to the current application. The badge updates when the LO changes a condition's status in the Conditions slide-over.

### 6. Notes Conversation Lifecycle
One conversation record exists per application. The Notes slide-over creates the conversation on first open if none exists. Messages are appended to that single thread throughout the loan lifecycle. Real-time subscription ensures incoming messages from other users appear without a page refresh.

### 7. Tasks Count Badge
The Tasks label in the nav (`Tasks {completed}/{total}`) is driven by a fresh fetch at panel mount time. The count reflects all tasks with `assignee_role = loan_officer` for this application.

### 8. Download LAR Visibility
The `Download LAR` button in Other Actions only appears once a LAR has been submitted for the application (`lar_submitted_at` is populated). It is not shown on open or active applications. The HMDA LAR CSV is generated client-side from the application record and supplemented by loan calculation data from local storage.

---

## API Integration Mapping

| Endpoint / Table | Trigger | Notes |
|---|---|---|
| `loan_applications` — read | Panel mount | Fetches claim status, decision status, applicant names, LAR submission timestamp. |
| `loan_applications` — read (credit fields) | Credit Report slide-over open | Fetches applicant names, co-applicant flag, credit score values. |
| `loan_applications` — write (`loan_officer_id`) | Claim Application confirm | Claims or reassigns the application to the current LO. |
| `loan_applications` — write (`status`) | Save in Decision Outcome edit mode | Updates decision status. |
| `loan_applications` — write (`co_applicant_credit_score`) | Bureau select for co-applicant | Persists co-applicant's chosen bureau score. |
| `loan_applications` — write (`lar_submitted_at`) | Submit LAR in Decision Outcome | Records HMDA LAR submission timestamp. |
| `loan_sanctions` — read | Decision Outcome slide-over open | Fetches `approved_credit_line`, `draw_period_months`, `repayment_period_months`, `apr`. |
| `tasks` — read (count) | Panel mount | Fetches task counts for the nav label badge. |
| `tasks` — read (full list) | Tasks slide-over open | Fetches all `loan_officer` tasks for the application. |
| `tasks` — write (insert) | Post-claim default task creation | Inserts 5 default LO tasks if none exist. |
| `tasks` — write (update status) | Checkbox toggle | Marks a task `completed` or `pending`. |
| `conversations` — read/insert | Notes slide-over open | Gets or creates the single conversation record for the application. |
| `messages` — read | Notes slide-over open | Fetches the full message thread. |
| `messages` — write (insert) | Send message | Persists the new message with optional `receiver_id`. |
| `condition_requirements` — read (count) | Panel mount | Fetches conditions count for the nav badge. |
| `supabase.rpc('search_mentionable_users')` | Notes slide-over open + @-mention | Returns list of mentionable users for this application. |
| Credit bureau pull API | `Fetch` button in Credit Report slide-over | Initiates a TransUnion / Experian / Equifax pull. See Open Items #8. |

---

## Error Handling & Visual Warning States

- **Claim Application — already claimed by another LO**: Toast: `Application already claimed by another loan officer.` (destructive). No state change.
- **Claim Application — permission denied**: Toast: `You must be a loan officer to claim applications.` (destructive).
- **Decision save failure**: Toast: `Failed to save decision. Please try again.` (destructive).
- **Tasks load failure**: Toast: `Failed to load tasks. Please try again.` (destructive).
- **Task toggle failure**: Toast: `Failed to update task. Please try again.` (destructive).
- **Notes message send failure**: Toast: `Failed to send message.` (destructive).
- **Notes conversation load failure**: Toast: `Failed to load conversation.` (destructive).
- **Credit Report — PDF unavailable**: External link click should show a toast if the PDF URL resolves to a 404 (production integration requirement; current implementation opens a placeholder URL).

---

## Open Items

| # | Section | Question | Context |
|---|---|---|---|
| 1 | Conditions nav label | Should this item be labeled `Conditions` or `Stipulations` in the HELOC LOS? | Source confirms `Conditions` as the panel title. HELOC context (PTA/PTD/PTF) aligns with `Conditions`. Confirm the preferred display label. |
| 2 | Decision Outcome — Draw Period and Repayment Period in banner | Should Draw Period and Repayment Period appear in the Final Decision Summary banner alongside Credit Limit and APR? | These values exist in `loan_sanctions` and are shown in the Summary tab. Confirm whether they belong in the Decision Outcome banner or only in the Summary tab. |
| 3 | Other Actions — Withdraw Application | What dialog copy, confirmation logic, and downstream status change does `Withdraw Application` produce? | The action exists as a product requirement but the full specification (dialog title, body, status effect, reversibility) has not been defined. Must be specced before implementation. |
| 4 | Other Actions — complete list for HELOC | Are there any HELOC-specific actions beyond Claim Application, Download LAR, and Withdraw Application that should appear in Other Actions? | Examples: Re-assign application, Lock rate, Send counter offer. Confirm the full intended action set. |
| 5 | Risk Analysis — Reject Application footer button | Clicking `Reject Application` in the Risk Analysis slide-over: what status is set on the application, and is this distinct from setting `Denied` in Decision Outcome? | Needs a defined status value and write operation. |
| 6 | Risk Analysis — Sanction footer button | What happens when the `Sanction` button is clicked? What dialog or workflow does it trigger? | Full specification needed. |
| 7 | Conditions — Edit icon behavior | What does clicking the Edit icon on a condition row do? Does it open an inline edit mode, a modal, or a slide-over? | Edit UI is not fully specified. |
| 8 | Credit Report — bureau pull integration | Which bureau aggregator does the platform use? What is the endpoint and authentication flow? When is an existing pull valid vs. requiring a re-pull? | Integration spec required from engineering. |
| 9 | Tasks — HELOC-specific default task set | The 5 default tasks created on claim are currently generic. What is the HELOC-specific task list that should be created when an LO claims a HELOC application? | HELOC tasks should map to the HELOC tab sequence (Application → Membership → Collateral → Processing → Documentation → E-Sign → Funding Instructions → Funding). |
| 10 | Applicant label consistency | For joint applications, should the co-applicant label be `Co-Applicant` or `Co-borrower`? | The Application tab and Risk Analysis slide-over use different conventions. Confirm the preferred label for display consistency. |
