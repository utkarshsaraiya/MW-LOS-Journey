```markdown
---
product: heloc
section: journeys/los
file: 05-documentation
owner: Utkarsh Saraiya
status: Draft
last-updated: 2026-06-24
---

# LOS Tab 05 — Documentation

## Purpose
The Documentation tab serves as the central document collection, categorization, and verification repository within the Loan Origination System (LOS). This interface provides the Loan Officer (LO) with a structured checklist to request, upload, and monitor baseline compliance files for identity, address, and income validation. Additionally, it contains an integrated closing milestone pipeline tracker to manage the generation and delivery of regulatory disclosures, closing dates, and mandatory cooling-off windows required under federal lending guidelines.

## Sections
- **TabLevelNavigation**: Horizontal pinned header managing application sub-view rendering and lifecycle states.
- **PrimaryApplicantCard**: Collapsible accordion data grid containing core customer verification segments, document naming dropdown entries, manual upload drop-zones, review status selectors, expiry date fields, and automated ingestion timestamps.
- **CoApplicantCard**: Conditionally rendered mirror of PrimaryApplicantCard; appears automatically when a co-applicant exists on the application. Contains identity, address, and income document rows with the same review status controls and expiry date fields as the primary applicant section.
- **OtherDocumentsSubPanel**: Nested sub-accordion area within the primary applicant container that provides dropdown options to categorize non-standard auxiliary underwriting files.
- **DocumentSignSection**: Dedicated transaction logging panel to search, filter, and track outbound electronic signature disclosure envelopes.
- **ClosingWorkflowModule**: Horizontal four-phase milestone matrix detailing regulatory deadlines, document generation tracking elements, and status interlocks.

---

## Technical UI Layout & Field Specifications

### 1. Tab Level Navigation Framework
A pinned, screen-spanning horizontal tab panel positioned at the top of the workspace area to route the parent workflow sequence.
*   **Application**: Sub-tab link element.
*   **Collateral**: Sub-tab link element.
*   **Processing**: Sub-tab link element.
*   **Documentation**: Sub-tab link element. Features a highlighted background overlay indicating an active state.
*   **Membership**: Sub-tab link element.
*   **E-Sign**: Sub-tab link element.
*   **Funding Instructions**: Sub-tab link element.
*   **Funding**: Sub-tab link element.
*   **Summary**: Sub-tab link element.
*   **Audit / Audit Trail**: Sub-tab link element.

---

### 2. Primary Applicant Documentation Checklist Grid
Fields and controls rendered inside the expanded **Primary Applicant** accordion panel layer (dynamically labeled using the applicant's profile name, e.g., `Daniel Reyes (Primary applicant)`).

*   **Send document upload link to customer**: An action link styled with a left-aligned blue paper plane icon positioned at the far top-right edge of the checklist container. Clicking this triggers secure out-of-band consumer text/email communication routines. After the link is dispatched, the control surface updates to display the sent timestamp alongside a live delivery status badge cycling through three states: `Sent`, `Opened`, and `Uploaded`.
*   **Grid Columns**: The workspace is organized into six explicit tracking zones: `DOCUMENT TYPE` (Read-only category labels), `DOCUMENT NAME` (Interactive naming selectors), `UPLOAD` (Action buttons), `UPLOADED ON` (System audit status indicators), `STATUS` (Interactive review state selectors), and `EXPIRY DATE` (Document validity deadline fields).

#### Row 1: Identity Proof
*   `DOCUMENT TYPE`: Read-only text label: `Identity Proof *` (Red asterisk denotes a mandatory application gate).
*   `DOCUMENT NAME`: Dropdown menu wrapper defaulting initial active string to `Select`.
*   `UPLOAD`: Active button component labeled `Upload Document` featuring an upward-pointing upload tray arrow icon.
*   `UPLOADED ON`: Read-only system-populated cell displaying confirmation timestamps or a null indicator (`—`) when unfulfilled.
*   `STATUS`: Dropdown selector with options: `Received`, `Under Review`, `Approved`, `Rejected`. Selecting `Rejected` opens an inline reason prompt and triggers a re-upload notification to the borrower.
*   `EXPIRY DATE`: Date input field for recording document validity deadline. Cells where the recorded date precedes the current date render in red to indicate an expired document.

#### Row 2: POA (Proof of Address)
*   `DOCUMENT TYPE`: Read-only text label: `POA` (non-mandatory).
*   `DOCUMENT NAME`: Dropdown menu wrapper defaulting initial active string to `Select`.
*   `UPLOAD`: Active button component labeled `Upload Document` featuring an upward-pointing upload tray arrow icon.
*   `UPLOADED ON`: Read-only system-populated cell displaying confirmation timestamps or a null indicator (`—`) when unfulfilled.
*   `STATUS`: Dropdown selector with options: `Received`, `Under Review`, `Approved`, `Rejected`. Selecting `Rejected` opens an inline reason prompt and triggers a re-upload notification to the borrower.
*   `EXPIRY DATE`: Date input field for recording document validity deadline. Cells where the recorded date precedes the current date render in red to indicate an expired document.

#### Row 3: Income Proof
*   `DOCUMENT TYPE`: Read-only text label: `Income Proof` (non-mandatory).
*   `DOCUMENT NAME`: Dropdown menu wrapper defaulting initial active string to `Select`.
*   `UPLOAD`: Active button component labeled `Upload Document` featuring an upward-pointing upload tray arrow icon.
*   `UPLOADED ON`: Read-only system-populated cell displaying confirmation timestamps or a null indicator (`—`) when unfulfilled.
*   `STATUS`: Dropdown selector with options: `Received`, `Under Review`, `Approved`, `Rejected`. Selecting `Rejected` opens an inline reason prompt and triggers a re-upload notification to the borrower.
*   `EXPIRY DATE`: Date input field for recording document validity deadline. Cells where the recorded date precedes the current date render in red to indicate an expired document.

#### Row 4: Homeowner's Insurance Declaration Page
*   `DOCUMENT TYPE`: Read-only text label: `Homeowner's Insurance Declaration Page` (non-mandatory).
*   `DOCUMENT NAME`: Dropdown menu wrapper defaulting initial active string to `Select`.
*   `UPLOAD`: Active button component labeled `Upload Document` featuring an upward-pointing upload tray arrow icon.
*   `UPLOADED ON`: Read-only system-populated cell displaying confirmation timestamps or a null indicator (`—`) when unfulfilled.
*   `STATUS`: Dropdown selector with options: `Received`, `Under Review`, `Approved`, `Rejected`. Selecting `Rejected` opens an inline reason prompt and triggers a re-upload notification to the borrower.
*   `EXPIRY DATE`: Date input field for recording document validity deadline. Cells where the recorded date precedes the current date render in red to indicate an expired document.

#### Row 5: Existing Mortgage Statement
*   `DOCUMENT TYPE`: Read-only text label: `Existing Mortgage Statement` (non-mandatory).
*   `DOCUMENT NAME`: Dropdown menu wrapper defaulting initial active string to `Select`.
*   `UPLOAD`: Active button component labeled `Upload Document` featuring an upward-pointing upload tray arrow icon.
*   `UPLOADED ON`: Read-only system-populated cell displaying confirmation timestamps or a null indicator (`—`) when unfulfilled.
*   `STATUS`: Dropdown selector with options: `Received`, `Under Review`, `Approved`, `Rejected`. Selecting `Rejected` opens an inline reason prompt and triggers a re-upload notification to the borrower.
*   `EXPIRY DATE`: Date input field for recording document validity deadline. Cells where the recorded date precedes the current date render in red to indicate an expired document.

---

### 3. Co-Applicant Documentation Checklist Grid
Conditionally rendered accordion panel that mirrors the primary applicant checklist structure. The section header is dynamically labeled using the co-applicant's profile name (e.g., `Jane Reyes (Co-applicant)`). This section appears automatically when a co-applicant exists on the application; it is hidden when no co-applicant is present. Property-level documents (Rows 4–7 above) are application-scoped and do not repeat in this section.

*   **Send document upload link to customer**: Same action link behavior as the primary applicant panel — dispatches a secure out-of-band link to the co-applicant's contact channel. Displays sent timestamp and live delivery status (`Sent`, `Opened`, `Uploaded`) after dispatch.
*   **Grid Columns**: `DOCUMENT TYPE`, `DOCUMENT NAME`, `UPLOAD`, `UPLOADED ON`, `STATUS`, `EXPIRY DATE` — identical column structure to the Primary Applicant grid.

#### Row 1: Identity Proof
*   `DOCUMENT TYPE`: Read-only text label: `Identity Proof *`.
*   `DOCUMENT NAME`: Dropdown menu wrapper defaulting initial active string to `Select`.
*   `UPLOAD`: Active button component labeled `Upload Document`.
*   `UPLOADED ON`: Read-only system-populated timestamp cell.
*   `STATUS`: Dropdown selector: `Received`, `Under Review`, `Approved`, `Rejected`. Selecting `Rejected` opens inline reason prompt and notifies the co-applicant.
*   `EXPIRY DATE`: Date input field. Expired dates render in red.

#### Row 2: POA (Proof of Address)
*   `DOCUMENT TYPE`: Read-only text label: `POA` (non-mandatory).
*   `DOCUMENT NAME`: Dropdown menu wrapper defaulting initial active string to `Select`.
*   `UPLOAD`: Active button component labeled `Upload Document`.
*   `UPLOADED ON`: Read-only system-populated timestamp cell.
*   `STATUS`: Dropdown selector: `Received`, `Under Review`, `Approved`, `Rejected`. Selecting `Rejected` opens inline reason prompt and notifies the co-applicant.
*   `EXPIRY DATE`: Date input field. Expired dates render in red.

#### Row 3: Income Proof
*   `DOCUMENT TYPE`: Read-only text label: `Income Proof` (non-mandatory).
*   `DOCUMENT NAME`: Dropdown menu wrapper defaulting initial active string to `Select`.
*   `UPLOAD`: Active button component labeled `Upload Document`.
*   `UPLOADED ON`: Read-only system-populated timestamp cell.
*   `STATUS`: Dropdown selector: `Received`, `Under Review`, `Approved`, `Rejected`. Selecting `Rejected` opens inline reason prompt and notifies the co-applicant.
*   `EXPIRY DATE`: Date input field. Expired dates render in red.

---

### 4. Other Documents Sub-Panel
A secondary nested collapsible accordion structure layer positioned within the applicant's file checklist card to organize miscellaneous or supporting documentation.

*   **Section Title Label**: `Other Documents`. Features a right-aligned collapse/expansion toggle chevron icon.
*   `DOCUMENT TYPE`: Read-only text label: `Others`.
*   `DOCUMENT NAME`: Dropdown menu wrapper defaulting initial active string to `Select`. Expanding this option selection list exposes the following HELOC-specific non-mandatory document classifications:
    *   `Payoff Statement`
    *   `Trust Documents`
*   `UPLOAD`: Active button component labeled `Upload Document` featuring an upward-pointing upload tray arrow icon.
*   `UPLOADED ON`: Read-only system-populated cell displaying confirmation timestamps or a null indicator (`—`) when unfulfilled.
*   `STATUS`: Dropdown selector with options: `Received`, `Under Review`, `Approved`, `Rejected`. Selecting `Rejected` opens an inline reason prompt and triggers a re-upload notification to the borrower.
*   `EXPIRY DATE`: Date input field. Expired dates render in red.

---

### 5. Document Sign Section
A workspace segment dedicated to auditing electronic signature transaction history packages linked to the active application file.

*   **Section Title Label**: Bold text heading row: `Document Sign`.
*   **Global Document Search Input Bar**: A screen-spanning outlined text input box container used to filter signature histories.
    *   *Magnifying Glass Icon*: Right-aligned internal search verification icon element inside the field borders.
    *   *Field Placeholder String*: `"Search by document package, document name..."`

---

### 6. Closing Workflow Module
A horizontal milestone progression component positioned at the lower baseline of the page view. It tracks disclosure delivery and regulatory timelines across a six-step linear sequence.

> **Regulatory note:** TRID (TILA-RESPA Integrated Disclosure) does NOT apply to HELOCs. The applicable regulation is Reg Z §1026.40 (initial disclosures) and Reg Z §1026.23 (right of rescission). All step labels and deadlines in this module reflect HELOC-specific requirements.

#### Section Controls & Meta Headers
*   **Module Icon & Heading**: Left-aligned blue icon text block: `Closing Workflow`.
*   **Progress Step Tracking Label**: Small bold alphanumeric indicator: `↗ Closing Workflow` accompanied by an inline step counter badge reading `Step 1 of 6`.
*   **Send Initial Disclosures**: An interactive text action link positioned on the right-aligned header margin used to trigger initial disclosure dispatch.
*   **Section Collapse Toggle**: Far right-aligned accordion chevron icon.
*   **No Reset button**: The Closing Workflow module does not include a Reset control. Workflow state is managed through step progression only.

#### Horizontal Step Tracking Cards
The workflow moves sequentially from left to right through six distinct structural blocks:

1.  **STEP 1: Send Initial Disclosures Card**
    *   *Card Header Layout*: Styled with a blue page icon accompanied by the bold title: `Send Initial Disclosures`.
    *   *Active State Styling*: Enclosed within an active green highlight border outline.
    *   *Regulatory Deadline Block*: A yellow background high-visibility card body positioned at the bottom of the card block. Displays a clock icon next to the regulatory reference: `Reg Z §1026.40(b) — Must be sent before application submission`.
    *   *Documents to Send*: (1) *"When Your Home Is On the Line"* brochure and (2) HELOC Initial Disclosure (APR, rate index, margin, rate caps, fees, payment terms).
    *   *Gate*: Application cannot move forward until initial disclosures are sent. No nonrefundable fee may be collected before this step is complete.
2.  **STEP 2: Process & Approve Card**
    *   *Card Header Layout*: Styled with a blue checklist icon accompanied by the bold title: `Process & Approve`.
    *   *System Prerequisite Label*: Bottom descriptive tracking text string: `Underwriting reviews income, collateral, AVM/appraisal, title, flood. All conditions must be cleared.`
    *   *Gate*: Closing cannot be scheduled until approval is confirmed and all conditions are met. No disclosure deadline in this stage.
3.  **STEP 3: Schedule Closing Card**
    *   *Card Header Layout*: Styled with a blue calendar icon accompanied by the bold title: `Schedule Closing`.
    *   *Regulatory Constraint Label*: Bottom descriptive text: `Generate Account Opening Disclosure (HELOC Credit Agreement) and deliver to borrower before closing. Best practice: deliver at least 1–2 days before closing.`
    *   *Gate*: Borrower must acknowledge receipt of Account Opening Disclosure before closing proceeds.
4.  **STEP 4: Closing / Account Opening Card**
    *   *Card Header Layout*: Styled with a blue document text icon accompanied by the bold title: `Closing / Account Opening`.
    *   *Regulatory Constraint Label*: Bottom descriptive text: `Borrower signs: (1) HELOC Account Agreement, (2) Deed of Trust or Mortgage, (3) Right of Rescission Notice. 2 copies of ROR Notice per co-owner (Reg Z §1026.23(b)(1)).`
    *   *Gate*: All closing documents must be fully executed before rescission period begins.
5.  **STEP 5: 3-Business-Day Rescission Card**
    *   *Card Header Layout*: Styled with a blue shield check icon accompanied by the bold title: `3-Business-Day Rescission`.
    *   *Regulatory Constraint Label*: Bottom descriptive text: `Funding locked. Borrower may cancel by midnight of the 3rd business day. Saturday = business day. Sunday and federal public holidays do NOT count. Clock starts on the latest of: closing date, Account Opening Disclosure delivery, or ROR Notice delivery. Applies to primary residence only — skip for second home (Reg Z §1026.23(a)).`
    *   *Waiver Exception*: Borrower may waive the rescission period only for a bona fide personal financial emergency by signing a written waiver (Reg Z §1026.23(e)).
    *   *Gate*: Funding released only after rescission period expires — or if a signed financial emergency waiver is on file.
6.  **STEP 6: Fund Card**
    *   *Card Header Layout*: Styled with a blue currency icon accompanied by the bold title: `Fund`.
    *   *Prerequisite Label*: Bottom descriptive text: `Rescission period has expired (or waiver signed). Release HELOC credit line. If initial draw requested at closing, disburse via selected method: ACH, Payoff, Deposit, or Check.`

---

## Business Logic & Execution Rules

### 1. Document Dropdown Ingestion Staging
The file-uploading logic enforces a strict relationship between dropdown selection options and backend document categorization. Selecting a document type from the `Others` sub-menu dropdown (e.g., `Flood Insurance Certificate`) updates the metadata tag parameters of the target row. When a file is subsequently uploaded, the document storage engine binds that specific classification tag to the file to ensure the mortgage underwriting system routes it to the correct validation queue.

### 2. Initial Disclosure Delivery — Reg Z §1026.40(b)
TRID does NOT apply to HELOCs. The applicable regulation is Reg Z §1026.40(b), which requires that the initial HELOC disclosures be delivered to the consumer at or before the time the application is submitted — and before any nonrefundable fee is collected.
*   **Documents required in Step 1**: (1) *"When Your Home Is On the Line"* consumer brochure (required by Reg Z) and (2) HELOC Initial Disclosure covering APR, rate index, margin, rate caps, fees, and payment terms.
*   **The Dispatch Trigger**: Clicking **`Send Initial Disclosures`** packages both required documents and dispatches them to the borrower. Once dispatched, Step 1 marks as complete and execution focus passes to Step 2.
*   **Pipeline Gate**: The application cannot advance past Step 1 until the initial disclosures are confirmed sent.

### 3. Closing Pipeline Dependency Interlocks
The horizontal workflow enforces a strict linear milestone sequence:
*   **Step 2 — Process & Approve**: Internal underwriting stage. No disclosure deadline. Closing cannot be scheduled until the application is approved and all conditions are cleared.
*   **Step 3 — Schedule Closing**: The Account Opening Disclosure (HELOC Credit Agreement) must be generated and delivered to the borrower before closing. No mandated advance delivery window exists for HELOCs (unlike closed-end mortgages), but best practice is to deliver at least 1–2 days before closing. Step 4 is gated on borrower acknowledgment of receipt.
*   **Step 4 — Closing / Account Opening**: The borrower signs three documents: (1) HELOC Account Agreement, (2) Deed of Trust or Mortgage, and (3) Right of Rescission Notice. Per Reg Z §1026.23(b)(1), two copies of the ROR Notice must be delivered at closing to every applicant who holds an ownership interest — each keeps one copy and signs one. All closing documents must be fully executed before the rescission period begins.
*   **Step 5 — 3-Business-Day Rescission**: Funding is locked during the rescission window. Per Reg Z §1026.23(a), the borrower may cancel in writing by midnight of the third business day. Saturday counts as a business day; Sunday and federal public holidays do NOT. The clock starts on the LATEST of: (a) the closing date, (b) the date the Account Opening Disclosure was delivered, or (c) the date the ROR Notice was delivered. **This step applies to primary residence only — it is skipped entirely for second homes.** Exception: the borrower may waive the rescission period for a bona fide personal financial emergency by signing a written waiver per Reg Z §1026.23(e).
*   **Step 6 — Fund**: Funding is released after the rescission period expires (or a valid financial emergency waiver is on file). If an initial draw was requested at closing, it is disbursed via the method selected: ACH, Payoff, Deposit, or Check.

### 4. Co-Applicant Section Visibility
The CoApplicantCard renders automatically when the application record contains a co-applicant. If no co-applicant is present, the section is hidden entirely. The section header dynamically adopts the co-applicant's profile name. Property-level HELOC documents (Homeowner's Insurance Declaration Page, Existing Mortgage Statement) are scoped to the application, not to individual borrowers, and appear only in the Primary Applicant section.

### 5. Document Review Status Workflow
Each document row carries a `STATUS` dropdown initialized to a blank/unset state. The LO updates this field as they review received files:
*   Selecting `Rejected` opens an inline text prompt requiring the LO to record a rejection reason before the selection can be saved.
*   On save, the system dispatches a notification to the borrower (via their registered communication channel) requesting a replacement upload for the specific document row.
*   The `UPLOADED ON` cell resets to a null indicator (`—`) when a rejection is confirmed, clearing the prior upload record to prompt a clean re-submission.

### 6. Send Upload Link Delivery Tracking
After the LO clicks `Send document upload link to customer`, the system records the dispatch timestamp and begins polling the borrower-facing portal for activity. The delivery status badge adjacent to the action link transitions through three sequential states:
*   `Sent` — link has been dispatched; no consumer activity recorded yet.
*   `Opened` — consumer has clicked the link and loaded the upload portal.
*   `Uploaded` — consumer has submitted at least one document through the portal.

### 7. Document Expiration Flagging
Each document row includes an `EXPIRY DATE` field. When the recorded expiry date precedes the current system date, the cell renders in red and the row receives a visual expired indicator. The LO must request and upload a replacement document and update the expiry date before the file can advance to underwriting review.

---

## API Integration Mapping

| Endpoint Uniform Resource Tracker | Operational Network Trigger | Technical Notes |
|---|---|---|
| `GET /api/v1/documentation/heloc-checklist?id={id}` | Sub-Tab Navigation Initialization | Pulls required row structures for all document types along with historical file attachments, active timestamps, status values, and expiry dates. |
| `POST /api/v1/documentation/upload-binary` | Triggering `Upload Document` | Streams raw file data binary arrays into secure document vaults and returns an updated timestamp code to the UI. |
| `POST /api/v1/documentation/send-customer-portal` | Clicking `Send document upload link to customer` | Generates a secure external token and routes an out-of-band communication link to the borrower's mobile/email channel. Returns initial delivery status. |
| `GET /api/v1/documentation/upload-link-status?id={id}` | Polling after link dispatch | Returns current delivery status (`Sent`, `Opened`, `Uploaded`) and sent timestamp for the active borrower portal link. |
| `PATCH /api/v1/documentation/document-status` | Updating `STATUS` dropdown on any document row | Persists the new review status and, when status is `Rejected`, records the rejection reason and triggers the borrower notification. |
| `GET /api/v1/closing/workflow-status?id={id}` | Closing Workflow Initialization | Queries active disclosure states, milestone tracking indexes, and Reg Z §1026.40 / §1026.23 compliance clock data blocks. Returns current step state across all 6 workflow steps. |
| `POST /api/v1/closing/send-initial-disclosures` | Clicking `Send Initial Disclosures` | Packages the "When Your Home Is On the Line" brochure and HELOC Initial Disclosure; dispatches them to the borrower; initializes Step 1 completion. Reg Z §1026.40(b) gate — no nonrefundable fee may be collected until this call succeeds. |

---

## Code Reference
- Component: `heloc-lo-portal/src/components/documentation/`
  - `TabLevelNavigation`
  - `PrimaryApplicantCard`
  - `CoApplicantCard`
  - `OtherDocumentsSubPanel`
  - `DocumentSignSection`
  - `ClosingWorkflowModule`

---

## Error Handling & Visual Warning States

*   **Initial Disclosure Not Sent Before Application Submission (Reg Z §1026.40(b))**: If the application is submitted or a nonrefundable fee is collected before Step 1 (Send Initial Disclosures) is completed, the system flags a compliance alert and blocks advancement: *"Compliance Alert: Initial HELOC disclosures must be sent before the application can be submitted or any nonrefundable fee collected (Reg Z §1026.40(b))."*
*   **Premature Sequence Execution Attempt**: Attempting to advance scheduling workflows or bypass milestone steps (e.g., trying to generate a Closing Disclosure before Step 2's approval constraints clear) blocks backend transmission loops and returns an instruction message banner: *"Action Restricted: Prior closing workflow milestone requirements must be fully satisfied before generating subsequent disclosure sets."*
*   **Disclosure Generation Engine Timeout**: If communications with document rendering arrays break while processing a disclosure creation path, the system freezes the input controls and generates an action toast: *"Document Generation Error: Compliance package failed to render. Check system configuration and retry generation."*
*   **Rejected Document Save Without Reason**: If the LO attempts to save a `Rejected` status without entering a rejection reason, the inline prompt displays a validation error: *"Rejection reason required before this status can be saved."*
*   **Expired Document Gate**: If a document row's `EXPIRY DATE` is in the past at the time of underwriting review submission, the system blocks advancement and displays: *"One or more documents have expired. Update expiry dates or re-upload current versions before proceeding."*
```
