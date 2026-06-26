---
product: heloc
section: journeys/los
file: 05-esign
owner: Utkarsh Saraiya
status: Draft
last-updated: 2026-06-17
---

# LOS Tab 05 — E-Sign

## Purpose
The E-Sign tab provides Loan Officers (LO) with a digital document packaging and delivery workspace to compile, structure, and dispatch outbound electronic signature envelopes to borrowers. This interface manages the transition from localized template directory selection grids to live transactional tracking, handling document-level PDF hyperlink lookups, multi-recipient disclosure configurations, and conditional compliance locks to enforce credit union underwriting rules.

## Sections
- **TabLevelNavigation**: Pinned horizontal header component routing active application sub-views across the origination workspace.
- **EDocSearchMain**: Initial center-screen landing card layout featuring an interactive search bar input frame that acts as the entry point to document compilation.
- **EDocDirectoryDrawer**: A full-height right-aligned sliding side panel triggered by the main search bar to manage template checkboxes, bundle folder nomenclature, and validation alerts.
- **ActiveEnvelopeLedger**: A wide data table matrix that replaces the initial blank state on the main screen once an outbound envelope package has been successfully generated.

---

## Technical UI Layout & Field Specifications

### 1. Tab Level Navigation Framework
A pinned horizontal tab panel running along the top edge of the loan processing workspace to manage routing states across separate modules.
*   **Application**: Sub-tab link button.
*   **Processing**: Sub-tab link button.
*   **Documentation**: Sub-tab link button.
*   **Membership**: Sub-tab link button.
*   **E-Sign**: Sub-tab link button. Features an active high-contrast white background overlay with structural font weighting to denote current page focus.
*   **Summary**: Sub-tab link button.
*   **Funding**: Sub-tab link button.
*   **Audit**: Sub-tab link button.

---

### 2. E-Doc Search Main View (Initial Empty State)
The default view structure presented to the user when no active document package has been initiated or sent for the application.

*   **Card Header Title**: Large, left-aligned bold heading text reading `E-Doc`.
*   **Global Document Search Input Bar**: A wide out-of-box text input field container spanning the card body width.
    *   *Magnifying Glass Icon*: Right-aligned internal search verification icon element inside the field borders.
    *   *Field Placeholder String*: `"Search by document package, document name..."`

---

### 3. E-Doc Directory Drawer Panel (Active Ingestion Selection State)
This workspace panel transitions into view by sliding out from the right interface edge immediately upon user click activation inside the global search input bar.

*   **Drawer Back Navigation Header**: Left-aligned arrow icon text link reading `← E-Doc` used to close the panel.
*   **Drawer Search Field Input**: Outlined text box centering a right-aligned magnifying glass icon. Text placeholder string reads: `"Search by document package, document name..."`.
*   **View Selected Control**: A standalone square checkbox component labeled `View Selected` positioned adjacent to the search input box.
*   **Clear Filter Control**: A neutral grey action text link positioned directly underneath the option group to wipe current search queries.

#### Document Selection Matrix Table
A structured data checklist grid used to isolate specific files for inclusion in the outbound delivery envelope.
*   *Table Columns (single-applicant)*: `Directory` and `Selection` only. The `Signer` column is suppressed — every document is implicitly signed by the primary applicant.
*   *Table Columns (co-applicant present)*: `Directory`, `Signer` (designating who must sign — `Primary`, `Co-Applicant`, or `Both`), and `Selection`.
*   *Mandatory Document Rows*:
    1.  `HELOC Agreement / Open-End Credit Agreement` — Signer: `Both`
    2.  `Mortgage / Deed of Trust` *(notarization required)* — Signer: `Both`
    3.  `Truth in Lending Disclosure (Open-End)` — Signer: `Both`
    4.  `Notice of Right to Cancel + Acknowledgment of Receipt` *(primary residence only)* — Signer: `Primary` for single-applicant. For co-applicant: each owner on title receives 2 copies and signs their own acknowledgment separately — Signer: `Both` (individual acknowledgments, not one shared signature).
*   *Conditional / Optional Document Rows*:
    5.  `Debt Protection Agreement` *(shown only if debt protection was selected on the application)* — Signer: `Primary`
    6.  `Guarantee Agreement` *(shown only if a guarantor exists on the application)* — Signer: `Both`
    7.  `Notice to Cosigner` *(shown only if a co-applicant exists on the application; hidden for single-applicant files)* — Signer: `Co-Applicant`

#### Envelope Generation Inputs & System Warnings
*   **Envelope Name Input Box**: Form field section stacked beneath the checklist table grid.
    *   *Field Label Descriptor Text*: `Enter Envelope/Package Name (after selecting documents from above table)*` (Red asterisk denotes a mandatory data validation entry rule).
    *   *Input Box Placeholder String*: `"Type here"`.
*   **Signing Method Selector**: A radio button or segmented control field positioned beneath the Envelope Name input. Allows the LO to choose how the envelope will be executed. Options:
    *   `E-Sign` — standard remote electronic signature via DocuSign or equivalent vendor.
    *   `In-Branch` — borrower signs in person at the branch; paper or branch-tablet workflow.
    *   `Remote Online Notarization (RON)` — required for the Mortgage / Deed of Trust in states where wet-ink notarization is not mandated; triggers RON vendor flow.
    *   *Note*: If the envelope contains a `Mortgage / Deed of Trust` document, the `E-Sign` option is disabled and the LO must select `In-Branch` or `RON`.
*   **Interlock Warning Banner Container**: A wide notice card block highlighted by an orange border frame overlay. Includes a left-aligned warning triangle exclamation icon element.
    *   *Alert Status Message Text String*: `"Membership documents must be signed before loan documents can be generated. Please complete membership e-signing first."`
    *   *Visibility Rule*: Banner displays only when membership documents in the Membership tab do not yet show a fully signed status.
*   **Send for Signing Button**: A broad layout execution control button centered at the base of the sliding drawer panel. Toggles states between an inactive grey background (disabled) and a fully clickable filled action block container (enabled).
    *   *Enabled condition*: All three criteria must be met — (1) at least one document checkbox is checked, (2) the Envelope Name field is populated, and (3) all membership documents in the Membership tab show a signed status.
    *   *Disabled condition*: Button remains grey and non-interactive if any membership document in the Membership tab is unsigned, regardless of document selection or envelope name entry.

---

### 4. Active Envelope Ledger Grid (Post-Generation Summary State)
This data logging table replaces the initial search landing view on the primary E-Sign module card component after an LO saves a compiled document package folder from the slide drawer.

| Column 1: Envelope name | Column 2: Document names | Column 3: Status | Column 4: Action |
|---|---|---|---|
| **Envelope Title Label**<br>Displays bold text matching the user-entered folder string (e.g., **abc**).<br><br>**Created Timestamp**<br>Sub-text log: `Created — Jun 17, 2026, 03:10 PM`.<br><br>**Sent Timestamp**<br>Sub-text log: `Sent — —` (populates when paper plane is clicked).<br><br>**Expiration Date**<br>Sub-text log showing the date the signing link expires. Displayed in amber if within 7 days of expiry. Format: `Expires — MM/DD/YYYY`.<br><br>**ROR Tracker** *(visible only after envelope Status = Completed)*<br>Displays two read-only lines:<br>`ROR Start: MM/DD/YYYY`<br>`ROR Expires: MM/DD/YYYY` (Start Date + 3 business days, excluding Sundays and federal holidays). Displays a green `Safe to Fund` badge once the ROR expiry date has passed. | **Hyperlinked Document Stack**<br>Vertical stack tracking individual included files. Each row displays as a distinct blue text string linking directly to its underlying repository PDF file:<br><br>1. `HELOC Agreement`<br>2. `Notice of Right to Cancel` | **Envelope-Level Status Dropdown**<br>A single manual dropdown the LO updates as the process progresses. Options:<br><br>• `Ready to Send` — default state, envelope not yet dispatched<br>• `Sent` — LO has clicked the paper plane and dispatched to borrower<br>• `Partially Signed` — borrower has signed some but not all documents<br>• `Completed` — all documents signed by all required signers<br>• `Voided` — envelope cancelled by LO | **Management Control Group**<br>Stacked vertical action buttons located at the far right margin cell:<br><br>• *Send Button*: Dark slate grey square block with white paper plane icon. Dispatches the envelope to the borrower. Only active when Status = `Ready to Send`.<br>• *Remind Button*: Outlined square block with bell icon. Resends the signing request to the borrower without voiding the existing envelope. Active when Status = `Sent` or `Partially Signed`.<br>• *Void Button*: Outlined square block with a red X icon. Cancels the envelope and sets Status = `Voided`. Prompts LO to confirm before voiding.<br>• *Delete Button*: Outlined white square block with red trash bin icon. Only available when Status = `Ready to Send` or `Voided`. Removes the row entirely. |

---

## Business Logic & Functional Operations

### 1. Contextual Drawer Invocation Sequences
The global search input field container transitions form states based on user interaction. Clicking inside its bounding frame focuses the main interface screen, blurs secondary background links, and calls the right-hand **EDocDirectoryDrawer**. Checking individual item entries or clicking the master `Selection` header checkbox adds those items to the active document bundle cache.

On drawer open, the system reads the application's co-applicant flag:
*   **No co-applicant**: The `Signer` column is hidden. `Notice to Cosigner` is excluded from the document list entirely.
*   **Co-applicant present**: The `Signer` column renders with `Primary / Co-Applicant / Both` assignments. `Notice to Cosigner` appears as a conditional row.

### 2. Envelope Action Validation Gate Rules
The **`Send for Signing`** command button at the bottom of the drawer is protected by form validation logic. The system keeps this button disabled and non-interactive until all three criteria are met:
1.  At least one checkbox in the document selection table must be checked.
2.  Alphanumeric characters must be typed into the `Envelope/Package Name` input box.
3.  All membership documents in the Membership tab must show a signed status (verified via `GET /api/v1/esign/check-membership-status`).

Criteria 1 and 2 are evaluated client-side on input change. Criterion 3 is evaluated on drawer open and re-evaluated when the membership status API response updates. The button does not become active from criteria 1–2 alone if criterion 3 is unmet.

### 3. The Membership Sign Interlock
The orange warning banner and the `Send for Signing` button disable state act together as a hard compliance gate. The banner informs the LO of the unsigned membership status. The button is simultaneously locked (grey, non-interactive) so the LO cannot bypass the warning and proceed. Both the banner and the button lock resolve only after membership verification webhooks return a fully completed signature state for all membership documents.

### 4. Tabular Ledger Ingestion & Hyperlink Mapping
Executing the drawer-level `Send for Signing` command closes the panel view and populates the **ActiveEnvelopeLedger** grid row on the main tab dashboard with Status defaulting to `Ready to Send`.
*   **Document-Level PDF Routing**: The system maps each selected directory name into an individual blue hyperlinked line item. Clicking these labels opens the specific generated PDF file in a secure secondary browser tab.
*   **Action Workflow Triggers**:
    *   Clicking the **Paper Plane (Send) button** dispatches the envelope to DocuSign, records a Sent timestamp, and Status auto-updates to `Sent` via DocuSign webhook.
    *   Clicking the **Bell (Remind) button** resends the signing request email to the borrower without creating a new envelope. Available when Status = `Sent` or `Partially Signed`.
    *   Clicking the **Red X (Void) button** cancels the envelope. A confirmation prompt displays: *"Are you sure you want to void this envelope? The borrower's signing link will be deactivated."* On confirmation, Status updates to `Voided`.
    *   Clicking the **Trash Bin (Delete) button** removes the row. Only available when Status = `Ready to Send` or `Voided`.

### 5. DocuSign Status Sync
E-sign vendor: **DocuSign** (confirmed for MWAFCU). Status transitions are auto-synced via DocuSign webhooks — the LO does not manually update the status dropdown. The Status display is read-only; only Void is a manual LO action. Status values and their source:
*   `Ready to Send` — set by system on envelope creation
*   `Sent` — auto-updated by DocuSign webhook on dispatch confirmation
*   `Partially Signed` — auto-updated by DocuSign webhook when first (but not all) signers complete
*   `Completed` — auto-updated by DocuSign webhook when all required signers have signed all documents
*   `Voided` — set by LO clicking the Void button

### 6. ROR Countdown Logic
When DocuSign fires the **envelope-completed** event, the ROR Tracker auto-populates in Column 1 of the ledger row. The LO does not manually trigger or enter ROR dates.
*   **ROR Start Date**: Auto-stamped with the timestamp of the DocuSign envelope-completed webhook event.
*   **ROR Expiration Date**: Calculated as ROR Start Date + 3 business days. Business days exclude Sundays and federal holidays. Saturdays count as business days for ROR purposes per Reg Z §1026.23.
*   **Safe to Fund badge**: A green `Safe to Fund` badge displays once today's date is past the ROR Expiration Date. Before this date the badge shows `Rescission Period Active` in amber.

---

## API Integration Mapping

| Endpoint Uniform Resource Tracker | Operational Network Trigger | Technical Notes |
|---|---|---|
| `GET /api/v1/esign/directory-list?id={id}` | Search Bar Input Activation | Queries template databases to load available credit line applications and debt protection forms into the checkbox table. |
| `GET /api/v1/esign/check-membership-status?id={id}` | Drawer Panel Rendering Loop | Scans member profile folders to verify membership document closure logs and update interlock banner visibility rules. |
| `POST /api/v1/esign/create-envelope-package` | Clicking Drawer `Send for Signing` Button | Serializes chosen document types, maps input package labels, and generates the main dashboard tracking table grid row. |
| `POST /api/v1/esign/dispatch-vendor-package` | Clicking Ledger Action `Paper Plane` Tool | Transmits PDF file byte arrays to DocuSign and triggers outbound consumer signing links. |
| `POST /api/v1/esign/resend-envelope` | Clicking Ledger Action `Bell` Tool | Resends DocuSign signing request to borrower without creating a new envelope. |
| `POST /api/v1/esign/webhook` | DocuSign webhook callback | Receives DocuSign events (recipient-signed, envelope-completed, envelope-voided) and auto-updates envelope status and ROR dates. |
| `DELETE /api/v1/esign/purge-envelope?envelopeId={id}` | Clicking Ledger Action `Trash Bin` Tool | Terminates un-sent package entries and purges the row from the active ledger. |

---

## Code Reference
- Component: `heloc-lo-portal/src/components/esign/`
  - `TabLevelNavigation`
  - `EDocSearchMain`
  - `EDocDirectoryDrawer`
    - `DocumentSelectionMatrix`
  - `ActiveEnvelopeLedger`
    - `HyperlinkedDocumentStack`
    - `EnvelopeActionControls`

---

## Error Handling & Visual Warning States

*   **Missing Package Nomenclature Fault**: Attempting to advance the document drawer while leaving the `Enter Envelope/Package Name *` text input box unpopulated or empty blocks submission loops, retains a disabled state on the primary command button, and flags an alert warning text layer beneath the field: *“Validation Error: Envelope/Package name identifier cannot be left blank.”*
*   **PDF Binary Rendering Exception**: Clicking a blue document name hyperlink line item (e.g., `Membership Agreement`) if file generation sub-systems drop connection paths prevents new tab rendering and triggers an explicit warning toast: *“Document Link Unresolved: The requested PDF file artifact could not be retrieved from secure storage vaults. Please refresh parameters and retry link lookup.”*
*   **Vendor Delivery Timeout Alert**: If external document signing networks encounter processing drops or latency failures during execution paths after clicking the paper plane send tool, the row status locks to a failed state and generates an alert: *“Network Timeout: Failed to establish secure connection with remote e-sign dispatch nodes. Verify folder status parameters and re-transmit envelope file bundle.”*