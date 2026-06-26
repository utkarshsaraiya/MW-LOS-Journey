---
product: heloc
section: journeys/los
file: _overview
owner: Sunil Gaddi
status: stub
last-updated: 2026-05-26
---

# HELOC — LOS Overview

## Tab sequence

| Tab | File | Purpose |
|---|---|---|
| 01 | `01-application.md` | Borrower application review |
| 02 | `02-membership.md` | CU membership verification |
| 03 | `03-collateral.md` | Property valuation and flood |
| 04 | `04-processing.md` | Trade lines, DTI, liabilities |
| 05 | `05-funding-instructions.md` | Disbursement and ACH routing |
| 06 | `06-documentation.md` | Document upload, eSign |
| 07 | `07-funding.md` | Core booking and funding |

## Statuses

`draft` → `pending_documents` → `document_review` → `underwriting` → `approved` / `rejected` → `funded` / `cancelled`

## Decision outcomes

| Outcome | Description |
|---|---|
| `approved` | Application approved as submitted |
| `counter` | Counter offer issued by LO |
| `declined` | Application declined |
| `pending` | Awaiting additional information or conditions |

## Tab access rules

<!-- TODO: Which tabs are locked/unlocked by status -->

## Code reference
- Entry: `heloc-lo-portal/src/App.tsx`
- Route: `/application/review/:applicationId`
