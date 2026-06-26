---
product: heloc
section: journeys/los
file: 06-funding-instructions
owner: Utkarsh Saraiya
status: Draft
last-updated: 2026-06-18
---

# LOS Tab 06 — Funding Instructions

## Purpose
The Funding Instructions tab provides the Loan Officer (LO) with a transaction ledger environment to define, structure, and allocate the disbursement of the approved Home Equity Line of Credit (HELOC) principal balance. This workspace manages outward routing channels to balance the line of credit proceeds between internal share account deposits, external electronic bank transfers, balance pay-offs for senior real estate liens/debts, and physical check generation.

## Sections
- **FundingSummaryBanner**: Read-only KPI status panel positioned at the top of the interface tracking credit limitations, currently designated distributions, and non-allocated margin limits.
- **DisbursementScheduleTable**: Interactive, row-based data matrix handling the distribution methods, payee targets, and precise dollar allocations.
- **SelectAccountDrawer**: Sliding right-hand panel interface triggered by account lookup routines to select verified target share vectors or outstanding credit obligations.
- **CheckDetailsDrawer**: Sliding right-hand panel interface managing manual or profile-mapped address structures required for draft instrument printing.

## Fields

### 1. Funding Summary Banner Matrix
All parameters in this top panel are read-only summary fields updated dynamically by transaction row inputs.

| Field | Type | Editable in LOS | Notes |
|---|---|---|---|
| **Approved Credit Limit** | Currency Label | No | Total credit limits established by underwriting tiers. Blue bold text layout. Active example: `$50,000.00`. |
| **Closing Disbursements** | Currency Label | No | Sum total of all monetary amounts set in active ledger rows. Blue bold text layout. Active example: `$50,000.00`. |
| **Available Credit Post-Closing** | Currency Label | No | The unassigned balance remaining to be structured. Blue bold text layout. Active example: `$0.00`. |

### 2. Disbursement Schedule Table Columns
| Field | Type | Editable in LOS | Notes |
|---|---|---|---|
| **Method** | Dropdown | Yes | Outbound funding vehicle selector. Selection options: `ACH`, `Pay-off`, `Deposit`, `Check`. *(Note: GAP and MRC must be filtered out entirely for HELOC loan type — they are auto loan product options and do not belong in this screen)*. |
| **Share / Payee** | Interactive Input | Conditional | Grid workspace button displaying action strings based on selection states. Formats: `"Select method first"`, `"GL ACH"`, `"Select Account"`, or `"Enter payee & address"`. |
| **Amount** | Numeric Input | Conditional | Text entry cell with a dollar identifier prefix. Disabled with a grey background state until a valid Method is set. Active example: `$15,000.00`. |
| **Action** | Button Icon | Yes | Row-level delete tool rendering a blue trash bin icon to clear the corresponding allocation block. |
| **+ Add disbursement** | Button | Yes | Table-spanning structural control element used to generate an empty ledger row. |
| **Save** | Button | Conditional | Global footer layout action button located at bottom right. Renders disabled/greyed-out until the ledger balances completely. |

### 3. Select Account Slider Drawer (Deposit Context)
This panel slides out from the right interface edge when a row is configured to the `Deposit` method and the LO clicks the inner layout selector.
* **Back Navigation Control:** Left-facing arrow (`← Select Account`) icon located directly adjacent to the main component header title block.
* **Search Box:** Text input field with a right-aligned magnifying glass icon indicator. Placeholder string: `"Search by account number, share ID or type"`.
* **Owner Identifier Header:** Alphanumeric bold text label highlighting core profile match. Value: `"LATONYA JOHNSON"`.
* **Volume Tracking Sub-Label:** Small tracking string monitoring active profiles found. Value: `"1 Share Account"`.
* **Account Selection Tile Card:** Interactive structural layout component managing individual target parameters:
    * *Primary Badge:* Blue background status label text indicator. Value: `"Primary"`.
    * *Core ID Label:* Large bold numerical string representing core account reference. Value: `"0000165313"`.
    * *Radio Select:* Circular selection option radio component icon button.
    * *Share Type Text:* Sub-label identifying product description string. Value: `"PRIMARY SAVINGS ACCOUNT"`.
    * *Sub-ID Mask Tracking:* String mapping precise financial node suffix layers. Value: `"0000165313-0000"`.
    * *Available Balance:* Green bold currency indicator text field. Active example: `$1,250.45`.
* **Reset all:** Button layout component featuring blue text on a white background container to wipe selections.
* **Save:** Button layout control to map chosen share attributes to the table row and exit the slider view.

### 4. Select Account Slider Drawer (Pay-off Context)
This panel slides out from the right interface edge when a row is configured to the `Pay-off` method and the LO clicks the inner layout selector.
* **Search Box:** Text input field with a right-aligned magnifying glass icon indicator. Placeholder string: `"Search by loan account, ID or type"`.
* **Empty State Alert Text:** Centered layout notification string indicating zero active results resolved from the core liability logs database. Value: `"No matching loans found"`.
* **Creditor Name \*** | Text Input | **MANDATORY** — Name of the creditor or institution receiving the payoff. Placeholder: `"Type Here"`.
* **Account / Loan Number \*** | Text Input | **MANDATORY** — The specific account or loan number being paid off. Placeholder: `"Type Here"`.
* **Payoff Amount \*** | Numeric Input | **MANDATORY** — Dollar amount entered by the LO from the payoff statement in the loan documents. Placeholder: `"$0.00"`.
* **Mailing Address** | Address Block | Optional — Street Address Line 1, Street Address Line 2, City, State, Zip Code fields for mailing the payoff check or remittance. Placeholders: `"Type Here"` per field.

### 5. Check Details Slider Drawer (Check Context)
This panel slides out from the right interface edge when a row is configured to the `Check` method and the LO clicks the inner layout selector.
* **Payee \*** | Dropdown | **MANDATORY** — Top selector managing input methods. Options: Profile match name (e.g., `John Doe (Primary)`) accompanied by an inline address description string block, or manual creation text choice `Enter Manually`.
* **Payee Details Component Header:** Secondary grouping indicator visible only if the user sets the dropdown selection option directly to `Enter Manually`.
    * **Full Name \*** | Text Input | **MANDATORY** — Placeholder: `"Type Here"`.
* **Address Details Component Header:** Form alignment block sorting mailing vectors for physical draft checks.
    * **Street Address Line 1 \*** | Text Input | **MANDATORY** — Placeholder: `"Type Here"`.
    * **Street Address Line 2** | Text Input | Optional — Placeholder: `"Type Here"`.
    * **City** | Text Input | Optional — Placeholder: `"Type Here"`.
    * **State** | Text Input | Optional — Placeholder: `"Type Here"`.
    * **Zip Code** | Text Input | Optional — Placeholder: `"Type Here"`.
    * **Memo** | Text Input | Optional — Summary information row mapped to check margins. Placeholder: `"Type Here"`.

### 6. ACH Details Drawer (ACH Context)
This panel slides out from the right interface edge when a row is configured to the `ACH` method and the LO clicks the inner layout selector.
* **Routing Number \*** | Text Input | **MANDATORY** — 9-digit field. Validates format on entry and auto-populates Bank Name on successful lookup.
* **Bank Name** | Read-only Label | Auto-populated after routing number validates. Not editable.
* **Account Number \*** | Text Input | **MANDATORY** — Masked on entry.
* **Account Type \*** | Dropdown | **MANDATORY** — Options: `Checking`, `Savings`.
* **Account Holder Name \*** | Text Input | **MANDATORY** — Pre-filled from application data. Editable by LO.
* **Save:** Button layout control to confirm bank details and return to the disbursement table. Disabled until all mandatory fields pass validation.

---

## Business logic

### 1. Ledger Balance Computations
* **Closing Disbursements Row Logic:** Programmatically scans all active table rows and compiles a running summation of inputs inside the `Amount` text boxes.
* **Available Credit Post-Closing Logic:** Updates continuously through a real-time subtraction equation: 
    $$\text{Available Credit Post-Closing} = \text{Approved Credit Limit} - \text{Closing Disbursements}$$
* **Submission Interlocking Gate:** The parent interface **`Save`** button is locked via strict calculation checks. It remains grayed out and unclickable unless the `Available Credit Post-Closing` metric balances exactly to `$0.00` (e.g., Approved Credit Limit of `$50,000.00` minus Closing Disbursements of `$50,000.00` equals Available Credit Post-Closing of `$0.00`). If any row contains an allocation amount matching `$0.00` or displays unfulfilled required entries, the submission is completely blocked.

### 2. Method Selection Sub-Journeys & Field State Behaviors
Selecting an active dropdown parameter in the `Method` column dynamically alters the cell properties and workflows of adjacent elements in that row:

* **Sub-Journey: ACH**
    * Selecting `ACH` configures the `Share / Payee` target cell to display an active button block.
    * Clicking this launches the ACH Details Drawer. The LO enters routing number (validated against bank lookup), account number, account type, and confirms account holder name. On drawer-level `Save`, the bank details are mapped back to the ledger row and the `Amount` field is unlocked (e.g., Allocating `$15,000.00`). System blocks save if routing number fails validation.
* **Sub-Journey: Deposit**
    * Selecting `Deposit` configures the `Share / Payee` target cell to display an active button block labeled `"Select Account"`.
    * Clicking this launches the right sliding account drawer, which queries the member's account matrix. The LO must click the primary savings tile radio element and hit drawer-level `Save`. This transfers the share account routing descriptors back onto the ledger grid row and unlocks the `Amount` field (e.g., Allocating `$10,000.00`).
* **Sub-Journey: Pay-off**
    * Selecting `Pay-off` updates the `Share / Payee` target cell to display an active button block labeled `"Select Account"`.
    * Clicking this displays the loans lookup slider drawer. If the member profile holds no existing open internal lending lines or auto notes to close out, the interface presents the empty statement text string `"No matching loans found"`.
* **Sub-Journey: Check**
    * Selecting `Check` configures the `Share / Payee` cell to show an operational target block labeled `"Enter payee & address"`.
    * Clicking it opens the `Check Details` sliding workspace panel. 
        * *Path 1 (Profile Match):* Selecting the pre-mapped borrower profile option (e.g., `John Doe (Primary)`) auto-fills the mailing fields from application memory cache structures.
        * *Path 2 (Manual Input):* Selecting `Enter Manually` clears the address layout fields and runs an animation layout change, making the `Full Name *` and `Street Address Line 1 *` fields mandatory data requirements before the drawer-level `Save` control can be executed.

---

## API calls

| Endpoint | Trigger | Notes |
|---|---|---|
| `GET /api/v1/funding/summary?applicationId={id}` | Page Initialization | Pulls approved financing parameters to calculate the base `Approved Credit Limit`. |
| `GET /api/v1/funding/member-shares?memberId={id}` | Clicking `Select Account` (Deposit rows) | Requests core credit union tracking systems to pull active share IDs and balances. |
| `GET /api/v1/funding/member-loans?memberId={id}` | Clicking `Select Account` (Pay-off rows) | Queries external and internal liability engines to display outstanding liens or cross-collateral loans. |
| `POST /api/v1/funding/commit-schedule` | Clicking Global Footer `Save` | Saves itemized disbursement method sets, payee routing details, and matching cash volumes to the database pipeline. |

---

## Code reference
- Component: `heloc-lo-portal/src/components/funding-instructions/`
  - `FundingSummaryBanner`
  - `DisbursementScheduleTable`
  - `SelectAccountDrawer`
  - `CheckDetailsDrawer`

---

## Error states

* **Ledger Balancing Discrepancy Error:** If the cumulative total mapped across manual rows doesn't balance out the overall financing limits, fields turn red. The parent screen keeps the global footer **`Save`** button locked and displays a warning status: *"Disbursement schedule configuration mismatch. Remaining balance must equal zero."*
* **Incomplete Drawer Parameter Fault:** Attempting to click the slider-level `Save` button inside the manual check drawer while leaving the mandatory text parameters `Full Name *` or `Street Address Line 1 *` empty stops the closing sequence and flags the target row field labels in red text.
* **Core Systems Lookup Timeout:** If database connections drop while pulling active member share account tiles, the sliding context screen displays an alert message: *"Failed to pull active institutional share structures. Verify network connection and retry lookup check."*
