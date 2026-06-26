---
product: heloc
section: journeys/los
file: 07-funding
owner: Utkarsh Saraiya
status: Draft
last-updated: 2026-06-16
---

# LOS Tab 07 — Funding

## Purpose

The Funding tab acts as the final confirmation checkpoint and booking interface within the Loan Origination System (LOS) portal. This interface allows the Loan Officer (LO) to audit read-only financial amortization outputs, log auxiliary funding comments, verify approved collateral asset characteristics, input hazard insurance coverage configurations, and confirm compliance with the federal right of rescission period before formally committing the line of credit to the core system.

## Sections

* **LoanDetailsCard**: Collapsible accordion block consolidating primary borrower identifier profiles and manual credit decision routing metrics.
* **FundingCommentsCard**: Free-form text block workspace dedicated to recording internal processor notes or tracking journals.
* **FundingCard**: Matrix container grouping read-only mortgage loan parameters, calculated Truth-in-Lending data fields, and dynamic lifecycle dates.
* **ApprovedPropertyInformationCard**: Collapsible verification overview panel displaying the real estate property asset parameters locked during upstream underwriting workflows.
* **InsuranceDetailsCard**: Dedicated structural ingestion module utilized to document active hazard policy carriers, agency contacts, and account indexes tracking the real estate collateral.

## Fields

### 1. Loan Details Section (`image_3f3a20.png`)

All fields within this upper summary block are read-only metrics pulled from historical folder layers.

| Field | Type | Editable in LOS | Notes |
| --- | --- | --- | --- |
| **Borrower Profile Name** | Text Label | No | Displays legal name of applicant context. Value: `John Doe`. |
| **Borrower Phone** | Masked Text | No | Primary telephone link. Value: `(520) 448-7111`. |
| **Borrower Address** | Text Label | No | Full personal geographic location domicile string. Value: `837 E Drachman St, Tucson, AZ, 85719-44058`. |
| **Assigned To Credit Decision** | Alphanumeric | No | Tracks system configuration node status tracking. Value: `⊖ NA`. |
| **Credit Decision Subtext** | Text Label | No | Logs calculation engine refresh metrics. Value: `Updated by BRE on -`. |
| **Funding Date** | Text Label | No | Records the locked system core registration date stamp. Value: `-`. |

### 2. Funding Comments Section (`image_3f3a20.png`)

| Field | Type | Editable in LOS | Notes |
| --- | --- | --- | --- |
| **Funding Comments Window** | Text Area | Yes | Multiline input window used to record structural file details. Placeholder: `Type Here`. |

### 3. Funding Section Data Grid (`image_3f3753.png`)

| Field | Type | Editable in LOS | Notes |
| --- | --- | --- | --- |
| **Amount Financed \*** | Numeric Input | No | Read-only field displaying net financed principal balance. Grey background with a currency symbol (`$`) prefix. |
| **Origination Date \*** | Date Picker | Yes | Active white entry layout field mapping the formal closing event timeline. Icon element: Calendar grid. Placeholder: `MM/DD/YYYY`. |
| **First Payment Date \*** | Date Picker | Yes | Active white entry layout field mapping initial regular amortized billing cycles. Icon element: Calendar grid. Placeholder: `MM/DD/YYYY`. |
| **Finance Charge \*** | Numeric Input | No | Read-only field showing anticipated lifetime interest load. Grey background with a currency symbol (`$`) prefix. |
| **Term \*** | Alphanumeric | No | Read-only field echoing duration parameters synchronized from Tab 04 logic. Grey background. Value: `0 Months`. |
| **Monthly Payment \*** | Numeric Input | No | Read-only field displaying mandatory calculated periodic instalment layouts. Grey background with a currency symbol (`$`) prefix. |
| **Interest Rate (%) \*** | Alphanumeric | No | Read-only field reflecting the locked operational interest rate percentage index. Grey background. Value: `0.00 %`. |
| **Total Payments \*** | Numeric Input | No | Read-only field documenting aggregate transaction commitment cash outlays over structural life spans. Grey background with a currency symbol (`$`) prefix. |
| **Debt Protection Premium \*** | Numeric Input | No | Read-only field mapping premium calculations for active voluntary debt protection programs. Grey background with a currency symbol (`$`) prefix. |

### 4. Approved Property Information Section (`image_3f36b9.png`)

| Field | Type | Editable in LOS | Notes |
| --- | --- | --- | --- |
| **PROPERTY ADDRESS** | Text Input | No | Read-only string mapping the structural footprint location verified on Tab 03. Grey background. Value: `abc, abc, AZ, 40070`. |
| **PROPERTY TYPE** | Text Input | No | Read-only classification string identifying home architectural profile rules. Grey background. Value: `condo`. |

### 5. Insurance Details Section (`image_3f36b9.png`)

| Field | Type | Editable in LOS | Notes |
| --- | --- | --- | --- |
| **INSURANCE COMPANY** | Text Input | Yes | White background active input row tracking company name profiles. Placeholder: `Type here`. |
| **INSURANCE COMPANY PHONE #** | Masked Text | Yes | White background active input constrained to telephone formatting matrices. Placeholder: `(XXX) XXX-XXXX`. |
| **INSURANCE AGENT NAME** | Text Input | Yes | White background active input tracking personal point of contact details. Placeholder: `Type here`. |
| **INSURANCE POLICY #** | Text Input | Yes | White background active input tracking structural binder ledger references. Placeholder: `Type here`. |

### 6. Booking Verification Execution Footer (`image_3f36b9.png`)

| Field | Type | Editable in LOS | Notes |
| --- | --- | --- | --- |
| **Interlock Alert Message** | Text String | No | Compliance notification label tracking legal milestone tracking markers. Value: `🔒 Rescission period must end & funding instructions must be completed`. |
| **Book Loan** | Button | Conditional | Final master transaction engine deployment button. Toggles states dynamically between disabled grey and active blue layouts. |

## Business logic

### 1. Application Folder Synchronizations (Read-Only Injection Locks)

* To preserve documentation continuity and block calculation data mismatch errors between legal closing disclosures and system bookings, the fields **Amount Financed \***, **Finance Charge \***, **Term \***, **Monthly Payment \***, **Interest Rate (%) \***, **Total Payments \***, and **Debt Protection Premium \*** are automatically pulled from active calculation data matrices finalized inside Tab 04 (Processing).
* These parameters reflect a read-only state utilizing a solid grey background container layout layer, completely blocking manual over-typing adjustments within the funding workspace grid.

### 2. Collateral Parameter Verification Rules

* The system injects data directly into the **Approved Property Information** panel using metrics locked on Tab 03 (Collateral).
* The **PROPERTY ADDRESS** and **PROPERTY TYPE** metrics act as reference validation points for checking incoming homeowners insurance property coverage data.

### 3. Federal Regulation Z Right of Rescission Booking Constraints

* Under standard US consumer protection laws governing home equity line lending linked to primary residences, a mandatory three-business-day right of rescission period must be satisfied post-closing before credit line funds can be distributed.
* **The Validation Gate Interlock Loop:** The system maintains a hard processing interlocking control mechanism. The final action button **`Book Loan`** initializes as an inactive, unclickable grey element accompanied by the persistent lock indicator notice string: *"🔒 Rescission period must end & funding instructions must be completed."*
* **Active Status Resolution Rules:** The system keeps the primary action button blocked until two sequential background processing validations resolve to true:
  1. The structural funding calendar timeline surpasses the legal midnight threshold tracking the expiration of the applicant's three-day right of rescission period.
  2. The funding distribution ledger lines on Tab 06 balance perfectly with the principal framework limits, updating the `Remaining` balance row down to exactly `$0.00`.
* Once both criteria clear, the alert notice is cleared from view, and the **`Book Loan`** trigger switches states to active blue, permitting formal account onboarding to occur.

## API calls

| Endpoint | Trigger | Notes |
| --- | --- | --- |
| `GET /api/v1/funding/file-summary?applicationId={id}` | Page Initialization | Fetches verified client details, credit decisions records, read-only amortization arrays, and property values. |
| `POST /api/v1/funding/save-insurance` | Clicking `Book Loan` (Or navigating off-page) | Commits insurance carrier parameters, phone strings, and active policy markers to underlying file records logs. |
| `GET /api/v1/funding/check-compliance-gates?id={id}` | Continuous System Check / Recalculate | Queries backing transaction clocks and ledger states to verify rescission expiration bounds and funding instruction completions. |
| `POST /api/v1/funding/book-loan-account` | Clicking Active `Book Loan` Button | Executes terminal core integration routines to transition the file to booked status and open the active home equity credit lines database block. |

## Code reference

* Component: `heloc-lo-portal/src/components/funding/`
  * `LoanDetailsCard`
  * `FundingCommentsCard`
  * `FundingCard`
  * `ApprovedPropertyInformationCard`
  * `InsuranceDetailsCard`

## Error states

* **Compliance Gate Infraction Attempt:** Attempting to programmatically override the system framework to trigger loan booking before checking off rescission duration parameters or clearing remaining funding margins blocks submission and flags an error message: *"Booking Rejected: Federal rescission holding window must clear and funding instructions ledger must balance completely before account initialization."*
* **Mailing Configuration Fault:** Leaving fields within the `Insurance Details` panel partially completed or utilizing text characters that violate phone pattern structures filters an explicit validation notice layout modification below the target box: *"Invalid telephone structure pattern detected — verify phone parameters match standard format."*
* **Core Account Creation Network Timeout:** If core communication loops experience drops or latency during final engine execution steps after clicking `Book Loan`, the interface preserves workspace attributes, rolls back account generation routines to block duplicate cards data, and populates a high-priority warning message banner: *"Core account creation timeout encountered. Process rolled back securely to prevent record duplication. Check connection state and retry booking execution."*
