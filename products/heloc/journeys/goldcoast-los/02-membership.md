---
product: heloc
section: journeys/los
file: 02-membership
owner: Utkarsh
status: draft
last-updated: 2026-06-24
---

# LOS Tab 02 — Membership

## Purpose

Because US Credit Unions are member-owned financial cooperatives, federal and state regulations mandate that an applicant must be an active member of the credit union to legally close and receive a Home Equity Line of Credit (HELOC). 

The Membership tab provides the Loan Officer (LO) with an automated interface to verify the applicant's current institutional standing in core processing systems, check critical regulatory compliance flags (such as Office of Foreign Assets Control/OFAC screening), select the appropriate Field of Membership (FOM) eligibility path, and coordinate the execution of standard legal disclosures necessary to open a primary share account.

## Sections

- **ApplicantCard**: Read-only workspace rendering primary applicant personal data, credit pull indicators, compliance states, and core action launchers.

- **InitiateMembershipDialog**: An interactive pop-up modal configuration triggered by the loan officer via the primary action button to formally select the membership type and check specific community, vocational, or relationship eligibility bounds.

- **EligibilityFields**: Dynamically generated input fields housed inside the initiation modal that alter context and validation mandates based on the selected eligibility category.

- **EDocSignature**: A sub-workspace container hosting electronic document records, dual distribution controls (`Send to Member` and `Sign in Branch`), and digital signing status logs for mandatory compliance forms.

## Fields

### Main Screen Workspace Fields

| Field | Type | Editable in LOS | Notes |
|---|---|---|---|
| **Applicant Name** | Text | No | Read-only; mapped from the Primary Applicant identification entry fields. |
| **SSN** | Masked Text | No | Read-only; 9-digit tax identifier masked for security purposes (e.g., `123456789`). |
| **Credit Score** | Alphanumeric | No | Displays the extracted primary credit bureau score (VantageScore 3.0 via TransUnion — MWA-R008 model upload pending). Defaults to a hyphen (`-`) if the credit pull has not been processed. |
| **Phone** | Masked Text | No | Read-only; standard contact phone number format (`(XXX) XXX-XXXX`). |
| **Email** | Text | No | Read-only; applicant email address used for e-sign routing. |
| **Membership Status Badge** | Status Label | No | Displays real-time core database status: `Non-Member` (Orange warning state) or `Member` (Green success state). |
| **OFAC Status Badge** | Status Label | No | Displays the real-time compliance screening engine outcome (e.g., `✔ OFAC Clear`). |
| **Additional Details** | Accordion | No | Collapsible element containing supplementary core customer information. |
| **Uploaded Docs (Count)** | Button | No | Displays the current number of uploaded structural membership verification files (e.g., `Uploaded Docs (0)`). |
| **Member Number** | Text | No | Read-only; displays the member's assigned account number returned from the core system. Visible only when the applicant is a confirmed member. Defaults to a hyphen (`-`) until membership is confirmed. |
| **Member Since** | Date | No | Read-only; displays the date the member's share account was opened, returned from the core system. Format: `MM/DD/YYYY`. Defaults to a hyphen (`-`) until membership is confirmed. |
| **Initiate Membership \*** | Button | Yes | Core action trigger to launch the modal workflow. Marked with a red asterisk as mandatory for non-members. Hidden entirely when the applicant is already a confirmed member. |

### Co-Applicant Block Fields (Conditional — visible only when a co-applicant exists on the application)

| Field | Type | Editable in LOS | Notes |
|---|---|---|---|
| **Co-Applicant Name** | Text | No | Read-only; mapped from the co-applicant identification entry fields. |
| **Co-Applicant SSN** | Masked Text | No | Read-only; 9-digit tax identifier masked for security purposes. |
| **Co-Applicant Membership Status Badge** | Status Label | No | Displays real-time core database status for the co-applicant: `Non-Member` (Orange warning state) or `Member` (Green success state). |
| **Co-Applicant OFAC Status Badge** | Status Label | No | Displays the real-time OFAC screening outcome for the co-applicant (e.g., `✔ OFAC Clear`). |
| **Co-Applicant Member Number** | Text | No | Read-only; displays the co-applicant's assigned account number returned from core. Visible only when the co-applicant is a confirmed member. Defaults to a hyphen (`-`) until confirmed. |
| **Co-Applicant Member Since** | Date | No | Read-only; displays the date the co-applicant's share account was opened. Format: `MM/DD/YYYY`. Defaults to a hyphen (`-`) until confirmed. |
| **Initiate Membership (Co-Applicant) \*** | Button | Yes | Same modal workflow as the primary applicant. Marked mandatory when the co-applicant is a non-member. Hidden when the co-applicant is already a confirmed member. |

### Initiate Membership Modal Base Fields

| Field | Type | Editable in LOS | Notes |
|---|---|---|---|
| **Modal Applicant Name** | Text | No | Header summary card within the modal matching the primary applicant. |
| **Modal Zip Code** | Text | No | Extracted baseline postal code from application records (e.g., `35125-7918`). |
| **Modal County** | Text | No | System-resolved or core-provided regional county indicator (defaults to a hyphen `-` if unassigned). |
| **Membership Type** | Dropdown | Yes | Defines the high-level onboarding classification. Pre-selected option: `General`. |
| **Eligibility** | Dropdown | Yes | Core dynamic trigger path containing exactly: `WORK`, `WORSHIP`, `STUDY`, `FAMILY`, `LIVE`. |
| **Check Eligibility** | Button | Yes | Operational action button positioned to validate the entered credentials against the credit union's legal asset boundaries. |
| **Membership Group \*** | Text Input | No | Read-only field populated automatically by the system post-validation check. Marked with a red asterisk mandatory indicator. Placeholder: `Membership Group`. |
| **Cancel** | Button | Yes | Closes the modal dialogue, rolls back entered text inputs, and returns focus to the main tab screen. |
| **Confirm Membership** | Button | Yes | Submission execution control. Remains inactive/greyed out until all mandatory structural input fields are validated. |

### Initiate Membership Modal Dynamic Views

| Eligibility Dropdown Option | Field Label | Type | Requirement | Placeholder / Initial Value |
| :--- | :--- | :--- | :--- | :--- |
| **LIVE** | `Live ZIP Code *` | Text Input | **MANDATORY** | "ZIP code of where you live" |
| **WORK** | `Work ZIP Code *` | Text Input | **MANDATORY** | "ZIP code of where you work" |
| **WORSHIP** | `Worship ZIP Code *` | Text Input | **MANDATORY** | "ZIP code of where you worship" |
| | `Church Name *` | Text Input | **MANDATORY** | "Type Here" |
| **STUDY** | `University *` | Dropdown | **MANDATORY** | "Select Here" |
| **FAMILY** | `First Name *` | Text Input | **MANDATORY** | "Type Here" |
| | `Last Name *` | Text Input | **MANDATORY** | "Type Here" |
| | `Relationship to Member *` | Dropdown | **MANDATORY** | "Select Here" |
| | `Email ID` | Text Input | **NON-MANDATORY**| "Type Here" |

## Business logic

### 1. Membership Status Verification & Pipeline Constraints

*   **Existing Members:** If the baseline core database query matches the applicant's SSN to an open, active share account, the status badge updates to `Member`, the `Initiate Membership *` button is hidden entirely, and the system auto-populates the read-only **Member Number** and **Member Since** fields from the core lookup response. The loan is permitted to advance seamlessly through downstream underwriting stages.

*   **Non-Members:** If the core query fails to find a match, the status badge defaults to `Non-Member`. The system converts the `Initiate Membership *` button into a mandatory compliance gate. The loan officer cannot proceed to final application summary, documentation signing, or funding stages until this onboarding workflow is executed.

*   **Post-Membership Confirmation:** When the loan officer completes the `Confirm Membership` workflow and the core system creates the share account, the core response must return the newly assigned **Member Number** and the **Member Since** date. The LOS must auto-populate both read-only fields from this response, update the status badge from `Non-Member` to `Member`, and hide the `Initiate Membership *` button.

### 2. Conditional Field of Membership (FOM) Entry Sub-Journeys

When the loan officer clicks the `Initiate Membership *` action control, they must specify how the applicant meets eligibility rules via the `Eligibility` dropdown menu. Selecting an option modifies the sub-journey interface and input validation parameters dynamically:

*   **Path A: Eligibility = `LIVE`**

    *   *UI Execution:* Hides unrelated inputs and renders the `Live ZIP Code *` field.

    *   *Validation Rules:* Requires a valid zip code format matching the location where the primary applicant resides. Clicking `Check Eligibility` programmatically runs a geographic check to confirm the zip code is within the credit union's community charter boundaries.

*   **Path B: Eligibility = `WORK`**

    *   *UI Execution:* Hides unrelated inputs and renders the `Work ZIP Code *` field.

    *   *Validation Rules:* Requires a valid zip code input corresponding to the applicant's place of employment. Clicking `Check Eligibility` evaluates if the workplace location falls within the legal field of membership footprint.

*   **Path C: Eligibility = `WORSHIP`**

    *   *UI Execution:* Reveals two stacked fields: `Worship ZIP Code *` and `Church Name *`.

    *   *Validation Rules:* Both fields are strictly mandatory. The user must provide the postal zip code where the house of worship is located along with its official name before clicking the `Check Eligibility` verification trigger.

*   **Path D: Eligibility = `STUDY`**

    *   *UI Execution:* Removes text layout elements and displays the `University *` selection dropdown.

    *   *Validation Rules:* The loan officer must select an authorized educational institution from the structured drop-down options map before executing the `Check Eligibility` request.

*   **Path E: Eligibility = `FAMILY`**

    *   *UI Execution:* Displays an expanded layout with four distinct tracking fields: `First Name *`, `Last Name *`, `Relationship to Member *`, and `Email ID`.

    *   *Validation Rules:* The relative's `First Name *`, `Last Name *`, and family dependency/relationship status (`Relationship to Member *`) are strictly mandatory. The relative's `Email ID` field does not contain a red asterisk and remains non-mandatory for finalizing this verification path.

#### Global Control Execution (All Sub-Journeys)

*   **Verification Mapping (`Check Eligibility`):** For all 5 sub-journeys, clicking the `Check Eligibility` action button validates the dynamic inputs. Upon validation, the system resolves the corresponding asset tier data and populates the read-only, mandatory `Membership Group *` box.

*   **Gate Constraint:** The final `Confirm Membership` submission button remains disabled and unclickable until a successful response fills the `Membership Group *` field.

### 3. Co-Applicant Membership Verification

When a co-applicant is present on the application, the co-applicant block renders below the primary applicant block. The co-applicant's membership status is verified independently using the same lookup and initiation workflow as the primary applicant:

*   **Existing Co-Applicant Members:** If the core database query matches the co-applicant's SSN to an active share account, the co-applicant status badge updates to `Member`, the co-applicant `Initiate Membership *` button is hidden entirely, and the **Co-Applicant Member Number** and **Co-Applicant Member Since** fields are auto-populated from the core response.

*   **Non-Member Co-Applicants:** If no match is found, the co-applicant status badge defaults to `Non-Member` and the co-applicant `Initiate Membership *` button becomes a mandatory compliance gate. The loan cannot advance to funding until the co-applicant's membership is confirmed.

*   **Pipeline Gate:** Both the primary applicant and the co-applicant must have a `Member` status before the loan can proceed to downstream stages. A single unresolved `Non-Member` status on either party blocks the pipeline.

### 4. Document Signature Automation & Status Webhooks

When membership initiation procedures are confirmed, the document rendering engine creates a dedicated, multi-document electronic signature bundle containing:

1.  **Membership Application Form** (Standard application agreement card)

2.  **Account Disclosure Statement** (Truth-in-Savings Act compliance document)

> **Document provider (MWAFCU):** All home equity documents are managed through **Synergy (DRS)** (Rep: Doug Hawkins). CTI values, BatchtemplateId, and SmartIndexing configuration are pending from MWAFCU — build cannot start on document generation until these are received.

*   **Distribution Workflow:** Two dispatch controls are presented:
    *   `Send to Member` — locks the fields and dispatches an electronic envelope link to the borrower's verified email address on file.
    *   `Sign in Branch` — routes the envelope to a pre-configured journal email ID loaded on a branch iPad. The member signs on the device; signed documents are automatically emailed back to the borrower. *(MWAFCU: journal email ID pending from Erin Mason — MWA-R026.)*

*   **Real-time Tracking:** The document tracking dashboard utilizes automated electronic webhooks to listen for status changes. Rows initialize at `Not Signed` and must automatically switch to `Signed` the moment the applicant fulfills their digital execution steps.

## API calls

| Endpoint | Trigger | Notes |
|---|---|---|
| `GET /api/v1/membership/lookup?ssn={ssn}` | Page Initialization / `Refresh` | Queries the core database by SSN to verify active accounts. Response must include `memberStatus` (`Member` or `Non-Member`), `memberNumber`, and `memberSince` when a match is found; these populate the read-only Member Number and Member Since fields. Called once per applicant (primary + co-applicant if present). |
| `GET /api/v1/compliance/ofac-check?id={applicantId}` | Page Initialization / `Refresh` | Sends applicant identifiers to the compliance vendor to check against the SDN list and set the OFAC Status Badge. Called once per applicant (primary + co-applicant if present). |
| `POST /api/v1/membership/check-eligibility` | Clicking `Check Eligibility` | Submits the dynamically provided eligibility strings to verify geometric or institutional boundary compliance and returns the corresponding legal string to fill the `Membership Group *` input box. |
| `POST /api/v1/membership/confirm` | Clicking `Confirm Membership` | Submits selected FOM eligibility parameters to create the share account in core. Response must return the newly assigned `memberNumber` and `memberSince` date, which the LOS uses to auto-populate the read-only fields and transition the status badge from `Non-Member` to `Member`. |
| `POST /api/v1/documents/membership/send-packet` | Clicking `Send to Member` or `Sign in Branch` | Packages required regulatory compliance disclosures and dispatches an out-of-band electronic signature invitation. `Send to Member` routes to the borrower's email; `Sign in Branch` routes to the institution's journal email ID. |
| `GET /api/v1/documents/status?applicationId={id}` | Clicking `Refresh` icon (E-Doc section) | Checks the status of the signature packet and updates the UI status indicators from `Not Signed` to `Signed`. |

## Code reference

- Component: `heloc-lo-portal/src/components/membership/`

  - `EligibilityFields`

  - `ApplicantCard`

  - `InitiateMembershipDialog`

  - `EDocSignature`

## Error states

*   **Core Systems Communications Timeout:** If the core database interface drops during initial verification lookups, the interface must render a clear warning status label stating: *"Core lookup timed out. Please check connectivity and use the manual Refresh tool."* Downstream submission pipelines remain locked.

*   **OFAC Compliance Alert Match:** If an exact or partial match is detected on the SDN tracking list, the OFAC status badge changes to a red, warning flag stating: *"OFAC Review Required — File Locked."* The system completely disables the membership processing options and prevents further progression until an authorized compliance officer logs a manual override.

*   **Geographic/Institutional Boundary Validation Failure:** If the entered criteria do not reside inside the credit union's legally defined charter areas during the `Check Eligibility` action check, the modal must return a distinct inline error: *"Criteria provided falls outside of credit union field of membership charter parameters."* The `Membership Group *` field remains blank and the `Confirm Membership` action continues to be blocked.

*   **E-Sign Delivery Failure:** If the electronic document vendor returns an invalid routing or mailbox bouncing code after the loan officer clicks `Send to Member` or `Sign in Branch`, the interface must throw a non-blocking toast warning stating: *"Delivery failure: please confirm email address formatting."* The status tracker updates to `Undelivered` to prompt corrections.

*   **Pipeline Gate — Incomplete Membership:** If the LO attempts to advance the application to downstream stages (application summary, documentation signing, funding) while any party shows `Non-Member` status, the backend rejects the request with: *"Membership verification is incomplete. All applicants must be confirmed Members before the loan can proceed."*

*   **Confirm Membership — Core Unavailable:** If the Symitar core system is unavailable when the LO clicks `Confirm Membership`, the interface shows: *"We couldn't create the membership account right now. Please try again. If the issue continues, contact your system administrator."* The ApplicantCard status does not update.

## Open Items

> OI-1 resolved: Membership initiation IS in scope. Account opening as a separate product is what MWAFCU opted out of — unrelated to this tab.

| # | Field / Section | Issue | Owner | Status |
|---|---|---|---|---|
| 2 | Eligibility dropdown | The spec defines five eligibility paths: `LIVE`, `WORK`, `WORSHIP`, `STUDY`, `FAMILY`. Are all five applicable to MWAFCU's Fort Wayne, Indiana charter? Should any be removed? Dropdown options, dynamic fields, and server-side validation all depend on this answer. | Paula Nickell | Values needed |
| 3 | OFAC badge fallback state | OFAC not yet enabled on MWAFCU's TransUnion account (MWA-R004 in progress). What should the `OFAC Status Badge` display before OFAC is live — `Pending`, `Not Configured`, or hidden entirely? Current spec assumes the badge is always populated at page load. | Paula Nickell | Values needed — MWA-R004 |
| 4 | Symitar version for core API | Membership lookup and confirmation must align with confirmed Symitar version (2022.1 vs 2023.1). Erin filed a case with Jack Henry to confirm. Build cannot start on core integration until resolved. | Erin Mason | Blocked — MWA-R010 |
| 5 | Membership Type dropdown | The spec pre-selects `General` as the default. Is `General` the correct and only membership type for MWAFCU, or are there additional types (e.g., business, trust)? Must be confirmed before the modal is built. | Paula Nickell / Mark Doepner | Values needed |
| 6 | University dropdown (STUDY path) | The STUDY path renders a `University *` dropdown. The authorized institution list for MWAFCU's Fort Wayne, Indiana charter is not documented. What institutions should appear? | Paula Nickell | Values needed |
| 7 | Relationship to Member dropdown (FAMILY path) | The FAMILY path renders a `Relationship to Member *` dropdown. Valid relationship types (e.g., spouse, child, sibling, parent) that MWAFCU recognizes for FOM family eligibility are not documented. | Paula Nickell | Values needed |
| 8 | Sign in Branch — journal email ID | Branch iPad journal email ID pending from Erin Mason (MWA-R026). Required before `Sign in Branch` dispatch can be implemented or tested. | Erin Mason | Blocked — MWA-R026 |
| 9 | EDoc generation (Synergy/DRS) | CTI values, BatchTemplateId, and SmartIndexing configuration not yet received from MWAFCU (Rep: Doug Hawkins). Document dispatch (AC6 in FE/BE stories) and status polling (AC7) cannot be built or tested until received. | MWAFCU / Doug Hawkins | Blocked — values needed |
