```markdown
---
product: heloc
section: journeys/los
file: 04-processing
owner: Utkarsh Saraiya
status: Draft
last-updated: 2026-06-17
---

# LOS Tab 04 — Processing

## Purpose
The Processing tab acts as the primary hub for credit underwriting, liability analysis, financial metric parsing, and loan structuring. Within this view, the Loan Officer (LO) works through a sequential horizontal sub-navigation system to evaluate debt indices, exclude or include specific consumer liability lines, manually inject missing debts through an unrecorded liability dialog pop-up modal, inspect system-derived borrower debt ratios, apply manual pricing concessions with mandatory rate reason rules, and render multi-phase repayment breakdown widgets.

## Sections
- **TabLevelNavigation**: Horizontal pinned header managing application sub-view rendering and lifecycle states.
- **LiabilitiesView**: Data grid interface listing bureau-extracted credit line structures, collection records, and manual entry controls.
- **AddingALiabilityModal**: Centered modal overlay pop-up form allowing manual creation of client debt obligations.
- **RatiosView**: Read-only tracking summary grid mapping historical scoring datasets and calculated underwritten debt ratios.
- **LoanCalculationView**: Configuration console processing line parameters, conditional exception selection dropdowns, product coverage add-ons, itemized closing fees, and dynamic amortization summary footer blocks.

---

## Technical UI Layout & Field Specifications

### 1. Tab Level Navigation Framework
A pinned, screen-spanning horizontal tab panel positioned at the top of the processing lifecycle container to control sub-section rendering.

*   **Liabilities Sub-Tab**: Includes a left-aligned green validation checkmark icon when liability lists are saved and active. Includes a right-aligned navigation directional chevron arrow pointing toward the downstream workflow.
*   **Ratios Sub-Tab**: Displays with a solid blue accent outline wrapper component when active. Includes a right-aligned navigation directional chevron arrow pointing toward the downstream workflow.
*   **Loan Calculation Sub-Tab**: Displays with an unfulfilled circular icon indicator. Includes a right-aligned navigation directional chevron arrow pointing toward downstream steps.

---

### 2. Liabilities Sub-Tab View
Renders an automated financial overview stack followed by individual collection and debt line component grids.

#### Top KPI Balance Summary Banner
A horizontal data row containing six independent read-only metric monitoring containers:
*   **Total Monthly Liabilities**: Large blue text display tracking compilation sum. Value: **$3,546.00**. Subtext message string: `Across 7 included tradelines + 2 collections`.
*   **Combined Income**: Value text layout: **$4,000.00**.
*   **Tradeline Debt**: Value text layout: **$3,546.00**. Dynamic composition subtext label: `Secured: $2,525.00 · Unsecured: $1,021.00`.
*   **Excluded**: Tracks excluded liabilities omitted from ratio metrics. Value: **$0.00**.
*   **Proposed DTI**: Running Debt-to-Income percentage indicator that includes the HELOC qualifying payment. Calculated as: (All included monthly obligations + HELOC qualifying payment) ÷ Gross Monthly Income. Updates in real time as the LO includes or excludes tradelines. Value: **88.65%** (example — does not yet reflect HELOC qualifying payment in prototype).
*   **UDTI Ratio**: Unsecured Debt-to-Income proportion summary. Value: **25.52%**.

#### Collections Grid Panel
*   *Panel Header Label*: `Collections (2) Total Balance: $1,870.00`. Right-aligned collapse toggle chevron icon.
*   *Columns*: `From`, `Classification`, `Balance`, `Original Balance`, `Original Creditor`, `Date Opened`, `Rating`, `Action`, `Notes`, `Last Edited`.
*   *Row 1 Ingestion Mapping*:
    *   `From`: `HWINFIELD / 10071614`
    *   `Classification`: Grey background badge text layout: `Rental or Leasing`
    *   `Balance`: `$1,292.00`
    *   `Original Balance`: `$1,292.00`
    *   `Original Creditor`: `ROUND HILL PACIFIC`
    *   `Date Opened`: `05/19/2025`
    *   `Rating`: Soft pink-colored oval status pill badge container text: `9B`
    *   `Action`: Select dropdown box defaulting active option to: `Included`
    *   `Notes` / `Last Edited`: Default unpopulated state placeholder string: `-`
*   *Row 2 Ingestion Mapping*:
    *   `From`: `CAINE WEINER / 23347291`
    *   `Classification`: Grey background badge text layout: `Personal Services`
    *   `Balance`: `$578.00`
    *   `Original Balance`: `$578.00`
    *   `Original Creditor`: `VCA ANTECH INC CARE CLUB`
    *   `Date Opened`: `04/08/2025`
    *   `Rating`: Soft pink-colored oval status pill badge container text: `9B`
    *   `Action`: Select dropdown box defaulting active option to: `Included`
    *   `Notes` / `Last Edited`: Default unpopulated state placeholder string: `-`

#### Included Tradelines Grid Panel
*   *Panel Header Label*: `Included Tradelines (7) Total Monthly Payment: $3,546.00`. Right-aligned collapse toggle chevron icon.
*   *Columns*: `Liability`, `Creditor`, `Portfolio Type`, `Applicant`, `Balance`, `Monthly Payment`, `Action`, `Notes`, `Last Edited`.
*   *Applicant Attribution Rule*: The `Applicant` column must identify which borrower owns the tradeline: `Primary Applicant`, `Co-Applicant`, or `Joint`. For joint applications, tradelines must be attributed correctly so that per-borrower DTI can be computed. A tradeline owned solely by the co-applicant must not be attributed to the primary applicant.
*   *Row Items Structural Details*:
    1.  **Housing Row**: `Housing` | `Housing Monthly Payment` | Status label: `NA` | `Primary Applicant` | `$0.00` | `$2,100.00` | Dropdown: `Included` | Notes/Edited: `-`
    2.  **Bk Of Amer Row**: `Credit Card` | `Bk Of Amer` | Status label: `Revolving` | `Primary Applicant` | `$13,703.00` | `$368.00` | Dropdown: `Included` | Notes/Edited: `-`
    3.  **Mellon Bk Row**: `Line of Credit` | `Mellon Bk - e` | Status label: `Revolving` | `Primary Applicant` | `$657.00` | `$0.00` | Dropdown: `Included` | Notes/Edited: `-`
    4.  **Toyota Financial Row**: `Auto Loan` | `Toyota Financial` | Status label: `Installment` | `Primary Applicant` | `$18,500.00` | `$425.00` | Dropdown: `Included` | Notes/Edited: `-`
    5.  **Chase Row**: `Credit Card` | `Chase` | Status label: `Revolving` | `Primary Applicant` | `$4,250.00` | `$128.00` | Dropdown: `Included` | Notes/Edited: `-`
    6.  **Navient Row**: `Student Loan` | `Navient` | Status label: `Installment` | `Primary Applicant` | `$32,000.00` | `$280.00` | Dropdown: `Included` | Notes/Edited: `-`
    7.  **SoFi Row**: `Personal Loan` | `SoFi` | Status label: `Installment` | `Primary Applicant` | `$8,200.00` | `$245.00` | Dropdown: `Included` | Notes/Edited: `-`

#### Manual Tradelines Controls Area
*   **+ Add Tradeline Button**: Outlined control button right-aligned on the sub-section panel area to instantiate the creation form popup dialog window.
*   **Save Button**: High-contrast block action control button located at the bottom right corner edge of the screen container to permanently lock liability changes.

---

### 3. Adding a Liability Modal Dialog Form
A layout container that centers on the screen and blurs the main view. It handles manual data inputs.

*   **Modal Header Window Text**: `Adding a Liability`
*   **Liability \***: Form text input box. Mandatory data field requirement indicator. Character entry context: Free-form name. Placeholder text string: `"Type Here"`.
*   **Applicants \***: Dropdown selection container field. Mandatory field. Placeholder string: `"Select Here"`.
*   **Debt Type \***: Dropdown selection container field. Mandatory field. Options: Secured / Unsecured. Determines whether the tradeline is classified as secured or unsecured — feeds the KPI banner Secured/Unsecured breakdown and the UDTI calculation. Placeholder string: `"Select Here"`.
*   **Balance**: Numeric input block box configured with an integrated left-aligned inline currency symbol layout element (`$`). Optional field layer.
*   **Monthly Payment \***: Numeric input box configured with an integrated left-aligned inline currency symbol layout element (`$`). Mandatory field.
*   **Add Notes**: Multiline structural text area window block. Optional field layer. Placeholder text string: `"Type here"`.
*   **Cancel Button**: Outlined layout border button located left-aligned in the footer row control group to clear parameters and close the modal.
*   **Add Button**: Solid filled background command button located right-aligned in the footer control group. Renders disabled and unclickable until all three fields marked with red asterisks (`*`) clear validation constraints.

---

### 4. Ratios Sub-Tab View
A read-only table summary tracking grid displaying borrower debt ratio computations when selected. The right column header displays the applicant's name and role (e.g., `{First Last} (Primary)`). All values update in real time when liabilities are included/excluded or loan calculation inputs are saved.

|  | **{Applicant Name} (Primary)** |
|---|---|
| **CLTV** | Calculated: (All lien balances + HELOC credit limit) ÷ Appraised Value. Displayed as the first and most prominent metric. Policy CLTV ceiling displayed alongside the calculated value so the LO can see headroom at a glance. |
| **Available Equity** | Calculated: Appraised Value − All current lien balances. Displayed directly below CLTV as the starting point for credit limit decisions. |
| **Max Approvable Credit Line** | Calculated: (Appraised Value × Max CLTV%) − All current lien balances. Hard ceiling on the credit limit the LO may enter. |
| Credit Score | Pulled from credit bureau at time of hard pull. Displays `-` if credit has not yet been pulled. |
| DOB | Date of birth from the Application tab. Format: MM/DD/YYYY. |
| Proposed Debt to Income | Calculated: (All included monthly obligations + **new HELOC qualifying payment**) ÷ Gross Monthly Income. The qualifying HELOC payment must be the fully-indexed, fully-amortized payment on the full credit limit — not the initial draw amount and not the interest-only draw period payment. |
| Discretionary Income | Calculated: Gross Monthly Income − Total Monthly Obligations (including the new HELOC qualifying payment). Must recalculate whenever the HELOC credit limit or APR changes. |
| Payment to Income | Calculated: (Housing PITI + new HELOC payment) ÷ Gross Monthly Income. PITI = Principal + Interest + Taxes + Insurance. Front-end housing expense ratio only — must not equal Proposed DTI. |
| Total Monthly Income | Sum of all verified income sources from the Application tab. |
| Unsecured Ratio | Calculated: Unsecured monthly payments only ÷ Gross Monthly Income. |
| Total Monthly Liabilities | Sum of all included tradeline monthly payments from the Liabilities sub-tab. |
| Current Debt to Income | Calculated: Total Monthly Liabilities ÷ Gross Monthly Income. Excludes the new HELOC payment — reflects debt burden before this loan. |
| Unsecured Balance | Total outstanding balance across all unsecured tradelines. |
| Revolving Balances | Total outstanding balance across all revolving credit accounts. |

---

### 5. Loan Calculation Sub-Tab View

#### Rate Structure

| Field | Requirement | Notes |
|---|---|---|
| **Rate Index** | Mandatory | Dropdown. Options: WSJ Prime Rate / SOFR / Manual entry. When a preset index is selected, APR auto-calculates as Index + Margin. |
| **Margin (%)** | Mandatory | Numeric input. Lender's fixed spread above the index. APR = Index + Margin. |
| **Current APR (%)** | Mandatory | Numeric input. Auto-calculated from Index + Margin. Field is read-only unless Rate Exception is active. |
| **Rate Exception** | Non-Mandatory | Toggle checkbox. When checked, unlocks APR for manual override and reveals Rate Exception Reason and Override APR fields. |
| **Rate Exception Reason** | Conditional — Mandatory when Rate Exception is checked | Dropdown. Options: Rate Match / Other. Gates the Calculate button until a value is selected. |
| **Override APR (%)** | Conditional — Mandatory when Rate Exception is checked | Numeric input. Replaces the auto-calculated APR when Rate Exception is active. |
| **Periodic Rate Cap (%)** | Mandatory | Numeric input. Maximum APR change per adjustment period (e.g., ±2% per year). Pre-populated from product configuration. Reg Z §1026.40(d)(12)(ix). |
| **Lifetime Rate Cap / Maximum APR (%)** | Mandatory | Numeric input. Highest APR the plan can ever reach (e.g., 18%). Pre-populated from product configuration. Reg Z §1026.40(d)(12)(ix). |
| **Floor Rate (%)** | Conditional — Mandatory if the product has a minimum rate | Numeric input. Lowest APR the plan can ever reach. Pre-populated from product configuration. |
| **Introductory Rate (%)** | Conditional — Mandatory if the product offers an intro rate | Numeric input. Promotional rate below Index + Margin for a defined period. Leave blank if no intro rate applies. Reg Z §1026.40(d)(12). |
| **Introductory Rate Duration (months)** | Conditional — Mandatory when Introductory Rate is entered | Numeric input. Number of months the introductory rate applies before reverting to Index + Margin. |

#### Loan Structure

| Field | Requirement | Notes |
|---|---|---|
| **Credit Limit ($)** | Mandatory | Numeric input. Maximum approved credit line. Must not exceed the Max Approvable Credit Line calculated in the Ratios sub-tab. |
| **Draw Period (years)** | Mandatory | Numeric input. Length of the period during which the borrower can draw and repay freely. Typically 5–10 years. Replaces the previous single "Term (# of months)" field. Reg Z §1026.40(d)(5)(i). |
| **Repayment Period (years)** | Mandatory | Numeric input. Length of the period after the draw period ends — no new draws; outstanding balance amortizes on P+I. Typically 10–20 years. Reg Z §1026.40(d)(5)(i). |
| **Draw Period Payment Type** | Mandatory | Dropdown. Options: Interest-Only / Principal + Interest / Minimum Payment (per policy). Determines the draw period payment calculation. Reg Z §1026.40(d)(5)(ii). |
| **Contract Date** | Mandatory | Date picker. Format: MM/DD/YYYY. |
| **First Payment Date** | Mandatory | Date picker. Format: MM/DD/YYYY. Auto-suggests Contract Date + 1 month. |

#### Fees & Closing Costs

| Field | Requirement | Notes |
|---|---|---|
| **Loan Origination Fee ($)** | Conditional — Mandatory if the CU charges one | Numeric input. Flat dollar fee charged at closing. |
| **Appraisal Cost ($)** | Conditional — Mandatory if a full appraisal is ordered; $0 if AVM is used | Numeric input. |
| **Recording Fee ($)** | Mandatory | Numeric input. County charge to record the lien against the property. Cannot be omitted from disclosed closing costs. |
| **Title Search Fee ($)** | Mandatory | Numeric input. Fee for title examination prior to closing. |
| **Annual Fee ($)** | Conditional — Mandatory if the CU charges one | Numeric input. Recurring yearly fee to keep the HELOC open (typically $50–$250/year). Reg Z §1026.40(d)(7). |
| **Early Closure Fee ($)** | Conditional — Mandatory if the CU charges one | Numeric input. Fee charged if the line is closed before the specified period (typically 2–3 years). Reg Z §1026.40(d)(7). |
| **Relationship Pricing Discount ($)** | Non-Mandatory | Numeric input. Negative adjustment applied when the member qualifies. Displayed as a deduction from gross closing costs. |
| **Net Closing Costs** | Read-only — auto-calculated | (Origination Fee + Appraisal Cost + Recording Fee + Title Search Fee) − Relationship Pricing Discount. |

#### Calculate Button
Filled blue primary action button. Disabled until all mandatory fields are populated and, if Rate Exception is active, a Rate Exception Reason is selected.

---

### 6. Payment Summary Output
Displayed inline below the Calculate button after calculation completes. Replaces the previous single monthly payment output with three separate payment figures and three supporting display fields.

#### Payment Outputs

| Output | Requirement | Formula | Notes |
|---|---|---|---|
| **Draw Period Payment** | Mandatory | Interest-Only: (Credit Limit × APR) ÷ 12. If payment type = P+I during draw: Credit Limit × [r(1+r)^N] ÷ [(1+r)^N − 1] where r = APR ÷ 12, N = Draw Period months | Displayed with a "Draw" badge. The payment the borrower makes during the draw period. |
| **Repayment Period Payment** | Mandatory | P × [r(1+r)^N] ÷ [(1+r)^N − 1] where P = Credit Limit, r = APR ÷ 12, N = Repayment Period months | Displayed with a "Repayment" badge. Fully-amortizing P+I payment after the draw period ends. Represents payment shock — the LO must disclose both draw and repayment payments to the borrower before closing. |
| **Qualifying Payment for DTI** | Mandatory | Same as Repayment Period Payment — fully-indexed, fully-amortized on the full credit limit over the repayment period | Highlighted. Feeds directly into Proposed DTI in the Ratios sub-tab. Must represent the worst-case repayment scenario on the full credit limit regardless of actual drawn amount. |

#### Supporting Display Fields

| Output | Requirement | Source | Notes |
|---|---|---|---|
| **Net Closing Costs** | Mandatory | (All fee inputs) − Relationship Pricing Discount | One-time at closing. |
| **Draw Period End Date** | Non-Mandatory | Contract Date + Draw Period (years) | Read-only calculated display. No new draws permitted after this date. |
| **Available Credit Post-Closing** | Mandatory | Full credit limit | Read-only display. Reflects the full approved credit line (no initial draw in scope). |

---

## Business Logic & Execution Rules

### 1. Liability Inclusion Calculations & DTI Updates
The `Action` column dropdown controllers default to an `Included` configuration. Adjusting an item's status selector to `Excluded` runs a background equation recalculation that deducts that specific line item's `Monthly Payment` from the overall **Total Monthly Liabilities** KPI banner. This instantly updates the **Proposed DTI** and **UDTI Ratio** data nodes before clicking `Save`. The **Proposed DTI** in the KPI banner must always reflect the fully-indexed, fully-amortized HELOC qualifying payment in its numerator — it must not equal the Current DTI (which excludes the HELOC payment). If the Loan Calculation sub-tab has not yet been completed, the Proposed DTI displays as pending until the qualifying payment is available.

### 2. Manual Liability Injection Workflow Validation
Clicking `+ Add Tradeline` shifts view focus, bringing up the `Adding a Liability` modal overlay.
*   **Field Dependencies**: The `Add` execution button is programmatically locked via form field validation event listeners. The template keeps the control button disabled until strings are parsed into `Liability *`, an option is assigned inside `Applicants *`, and a non-zero financial metric is registered inside the `Monthly Payment *` input field.
*   **Data Passing Engine**: Activating `Add` packages the form field strings, updates local cache states to append a new item row to the `Manual Trade lines` component table array, closes the window dialog, and recalculates the central summary panels. Clicking `Cancel` instantly terminates state generation and closes the view with zero rollbacks recorded.

### 3. Ratios Sub-Tab Synchronizations
The data rows inside the `Ratios` sub-tab view operate under a strict global read-only condition. The rows reflect automated real-time backend updates whenever data changes occur inside the `Liabilities` grid sheets or `Loan Calculation` models, ensuring ratio correctness across sub-views.

### 4. Rate Structure Auto-Calculation and Exception Logic
By default, the Current APR field is read-only and auto-calculates as Rate Index + Margin. The LO cannot manually edit the APR unless the Rate Exception toggle is checked.
*   **APR Auto-Calculation**: When Rate Index or Margin is updated, APR recalculates immediately and the APR field displays an "Index + Margin" badge confirming the source.
*   **Rate Exception Flow**: Checking the Rate Exception toggle unlocks the APR field for manual entry and reveals two additional mandatory fields — Rate Exception Reason (dropdown: Rate Match / Other) and Override APR (%). The Calculate button remains disabled until Rate Exception Reason is selected.
*   **Gate Logic**: If Rate Exception is checked but Rate Exception Reason is not selected, the Calculate button is disabled and the Reason field border highlights in red.

### 5. Payment Calculation Logic
Clicking Calculate runs three independent payment computations and populates the Payment Summary Output section.
*   **Draw Period Payment**: Calculated as (Credit Limit × APR) ÷ 12 when Draw Period Payment Type = Interest-Only. If payment type = P+I, uses the standard amortization formula over the draw period months.
*   **Repayment Period Payment**: Calculated as P × [r(1+r)^N] ÷ [(1+r)^N − 1] where P = Credit Limit, r = APR ÷ 12, N = Repayment Period months. This is the fully-amortizing P+I payment the borrower makes after the draw period ends.
*   **Qualifying Payment for DTI**: Uses the same formula as Repayment Period Payment — fully-indexed, fully-amortized on the full credit limit. This value is passed to the Proposed DTI calculation in the Ratios sub-tab. Using the interest-only draw payment for DTI is not permitted as it understates the borrower's future debt burden.
*   **Net Closing Costs**: Calculated as (Origination Fee + Appraisal Cost + Recording Fee + Title Search Fee) − Relationship Pricing Discount.
*   **Draw Period End Date**: Calculated as Contract Date + Draw Period (years). Read-only display field.

---

## API Integration Mapping

| Endpoint Uniform Resource Tracker | Operational Network Trigger | Technical Notes |
|---|---|---|
| `GET /api/v1/processing/liabilities-ledger?id={id}` | Sub-Tab Navigation Initialization | Fetches core bureau datasets tracking collection rows and included tradelines for the account. |
| `POST /api/v1/processing/update-liabilities` | Clicking Liabilities view `Save` | Commits inclusion changes and manual entries to recalculate active underwriting debt margins. |
| `POST /api/v1/processing/validate-manual-liability` | Clicking Modal `Add` Button | Dispatches input parameters from the dialog box to verify context rules before modifying the table layout. |
| `GET /api/v1/processing/borrower-ratios?id={id}` | Navigating to Ratios View | Requests calculated financial metrics and DTI/UDTI records arrays from underwriting storage. |
| `POST /api/v1/processing/generate-amortization-results` | Clicking Main Card `Calculate` Button | Submits loan boundaries, fee itemizations, exceptions, and protection options to compile the breakdown footer totals. |
| `POST /api/v1/processing/save-calculator-workspace` | Clicking far bottom right Footer `Save` | Permanently locks structural payment buckets, exception reasons, and breakdown matrices into central database logs. |

---

## Error Handling & Visual Warning States

*   **Mandatory Field Empty**: If any mandatory field is unpopulated when Calculate is clicked, the Calculate button remains disabled and each empty mandatory field border highlights in red with an inline label error.
*   **Rate Exception — Reason Not Selected**: If Rate Exception is checked but Rate Exception Reason is not selected, the Calculate button stays disabled and the Reason dropdown border highlights in red.
*   **Override APR Exceeds Lifetime Rate Cap**: If the Override APR entered during a Rate Exception exceeds the Lifetime Rate Cap, an inline error displays on the Override APR field: “APR cannot exceed the lifetime rate cap of X%.” Calculate is blocked until resolved.
*   **Override APR Below Floor Rate**: If the Override APR entered during a Rate Exception is below the Floor Rate, an inline error displays: “APR cannot be set below the floor rate of X%.” Calculate is blocked until resolved.
*   **Credit Limit Exceeds Max Approvable Credit Line**: If the Credit Limit entered exceeds the Max Approvable Credit Line calculated in the Ratios sub-tab, a warning badge displays on the Credit Limit field: “Exceeds CLTV-based ceiling of $X.” Calculate is not blocked — this is a warning, not a hard gate — but the LO must acknowledge before saving.
*   **Proposed DTI Exceeds Threshold**: If the Qualifying Payment for DTI causes Proposed DTI to exceed the CU's policy ceiling, a soft warning badge displays in the Ratios sub-tab: “Proposed DTI exceeds policy threshold.” The LO is not hard-blocked but the condition must be cleared before the loan can be approved.
*   **Introductory Rate Without Duration**: If Introductory Rate is entered but Introductory Rate Duration is left blank, an inline error displays on the Duration field: “Duration is required when an introductory rate is entered.” Calculate is blocked until resolved.
*   **Calculation Engine Failure**: If the payment calculation fails due to a network or server error, an error toast displays: “Calculation failed. Check your connection and try again.” The Payment Summary Output section does not populate and the previous values are cleared.

---

## Open Items

| # | Section | Question | Context |
|---|---|---|---|
| 1 | Loan Calculation — Payment Logic | When an introductory rate is active, which rate does the **Repayment Period Payment** use — the intro rate or the fully-indexed rate (Index + Margin)? | The intro period typically ends during the draw period, so repayment would begin at the regular rate. Needs product/policy confirmation before the calculation engine is built. |
| 2 | Loan Calculation — Payment Logic | When an introductory rate is active, which rate does the **Qualifying Payment for DTI** use — the intro rate or the fully-indexed rate (Index + Margin)? | Reg Z requires qualifying at the fully-indexed rate, but the spec does not currently state this explicitly. Needs confirmation before DTI calculation logic is finalized. |
| 3 | Ratios | What is MWAFCU's maximum CLTV ceiling? (e.g., 80%, 85%, 90%) | Needed to calculate Max Approvable Credit Line and trigger the CLTV warning threshold on the Credit Limit field. |
| 4 | Ratios | What is MWAFCU's DTI policy ceiling? | Needed to fire the "Proposed DTI exceeds threshold" warning in the Ratios sub-tab. Currently placeholder "CU's policy ceiling." |
| 5 | Ratios | What is MWAFCU's UDTI policy ceiling? | UDTI is displayed in the KPI banner and Ratios sub-tab but no threshold or warning is specified anywhere in the spec. |
| 6 | Liabilities | For a joint application, does MWAFCU compute a combined DTI or individual per-borrower DTI? | The spec supports per-borrower tradeline attribution but the underwriting policy (combined vs. individual) is unconfirmed. |
| 7 | Liabilities | Should collections default to Included or Excluded? | Currently defaults to Included. Needs client policy confirmation — this directly affects the DTI shown to the LO when they first land on the tab. |
| 8 | Loan Calculation — Rate Structure | Which rate index does MWAFCU use — WSJ Prime Rate or SOFR? Or do LOs choose per loan? | Determines whether the Rate Index dropdown is a single pre-set value or a selectable field. |
| 9 | Loan Calculation — Rate Structure | What are MWAFCU's Periodic Rate Cap and Lifetime Rate Cap values? | Spec says "pre-populated from product configuration" but the actual values are not defined. Needed before product config can be built. |
| 10 | Loan Calculation — Rate Structure | Does MWAFCU have a Floor Rate on their HELOC product? If yes, what is it? | Determines whether the Floor Rate field is shown and what value is pre-populated. |
| 11 | Loan Calculation — Rate Structure | Does MWAFCU offer introductory rates on HELOCs? | If no, the Introductory Rate and Introductory Rate Duration fields can be removed from the UI entirely. |
| 12 | Loan Calculation — Rate Structure | What are the valid Rate Exception Reasons for MWAFCU? | Currently specced as "Rate Match / Other" — may be incomplete. Needs confirmation before the dropdown is built. |
| 13 | Loan Calculation — Loan Structure | What draw period lengths does MWAFCU offer — fixed (e.g., 10 years only) or a selectable range? | Determines whether Draw Period is a free numeric input or a constrained dropdown. |
| 14 | Loan Calculation — Loan Structure | What repayment period lengths does MWAFCU offer — fixed or selectable range? | Same as above for Repayment Period. |
| 15 | Loan Calculation — Loan Structure | Which Draw Period Payment Types does MWAFCU support — Interest-Only, P+I, or both? | Determines the options available in the Draw Period Payment Type dropdown and which payment formulas the engine needs to support. |
| 16 | Loan Calculation — Fees | Does MWAFCU charge a Loan Origination Fee on HELOCs? If yes, is it a flat amount or a % of the credit limit? | Determines whether the field is shown and how it is calculated. |
| 17 | Loan Calculation — Fees | Does MWAFCU charge an Annual Fee on HELOCs? If yes, how much? | Determines whether the Annual Fee field is shown. |
| 18 | Loan Calculation — Fees | Does MWAFCU charge an Early Closure Fee? If yes, what is the minimum open period and the fee amount? | Determines whether the Early Closure Fee field is shown and what value to pre-populate. |
| 19 | Loan Calculation — Fees | What triggers Relationship Pricing Discount eligibility — automatic (e.g., existing checking account) or manually applied by the LO? | Determines whether the discount is system-applied or a manual LO entry, and whether eligibility logic needs to be built. |

```