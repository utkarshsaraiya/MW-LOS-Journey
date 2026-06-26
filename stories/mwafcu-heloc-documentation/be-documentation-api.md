# BE: HELOC LOS — Documentation Tab API

**Spec reference:** `products/heloc/journeys/los/06-documentation.md`
**Client:** MidWest America FCU
**Engineering Group:** Backend

---

## User Story

As the HELOC LOS backend, I want to expose all Documentation tab API endpoints — checklist retrieval, document upload, delivery link dispatch and tracking, document status updates, and the 6-step Reg Z–compliant closing workflow — so that document collection is enforced and the closing pipeline is gated correctly before funding.

---

## Business Context

- **Current pain:** No HELOC LOS documentation or closing workflow API exists in the Algebrik platform for MWAFCU.
- **Post-implementation state:** The backend serves the full document checklist (primary + co-applicant), handles binary uploads, dispatches secure borrower upload links with live delivery tracking, persists review statuses (triggering borrower notifications on Rejection), enforces expiry date validation, and manages the 6-step Reg Z closing workflow with hard pipeline gates at each step.
- **Regulatory note:** TRID does not apply to HELOCs. Step 1 is governed by Reg Z §1026.40(b); Step 5 by Reg Z §1026.23(a).
- **Scope IN:** All 7 endpoints defined in `06-documentation.md`, server-side gate enforcement for all 6 closing workflow steps, Identity Proof mandatory validation, rejected document notification, expiry date gate, Reg Z §1026.40(b) initial disclosure gate, Reg Z §1026.23 rescission logic.
- **Scope OUT:** Document PDF rendering engine, underwriting decision, any other LOS tab.
- **Impact:** All MWAFCU HELOC applications.

---

## Acceptance Criteria

```
AC1: Checklist page load — GET /api/v1/documentation/heloc-checklist?id={applicationId}

Request:
  Query param: applicationId (string)

Response:
{
  "applicationId": "string",
  "primaryApplicant": {
    "applicantId": "string",
    "name": "string",
    "documents": [
      {
        "documentType": "string",     // "Identity Proof" | "POA" |
                                      //  "Income Proof" |
                                      //  "Homeowner's Insurance Declaration Page" |
                                      //  "Existing Mortgage Statement"
        "mandatory": true | false,    // true only for "Identity Proof"
        "documentName": "string | null",
        "uploadedAt": "ISO 8601 | null",
        "status": "string | null",    // "Received" | "Under Review" |
                                      //  "Approved" | "Rejected" | null
        "rejectionReason": "string | null",
        "expiryDate": "MM/DD/YYYY | null",
        "expired": true | false
      }
    ],
    "otherDocuments": [
      {
        "documentType": "Others",
        "documentName": "string | null",  // "Payoff Statement" |
                                          //  "Trust Documents" | null
        "uploadedAt": "ISO 8601 | null",
        "status": "string | null",
        "rejectionReason": "string | null",
        "expiryDate": "MM/DD/YYYY | null",
        "expired": true | false
      }
    ],
    "uploadLinkStatus": {
      "sentAt": "ISO 8601 | null",
      "deliveryStatus": "Sent" | "Opened" | "Uploaded" | null
    }
  },
  "coApplicant": {              // null if no co-applicant on application
    "applicantId": "string",
    "name": "string",
    "documents": [              // Identity Proof, POA, Income Proof only
      { ... }                   // same structure as primaryApplicant.documents
    ],
    "uploadLinkStatus": { ... }
  }
}

Given the Documentation tab loads
Then the backend returns the full checklist for the primary applicant
  (5 document rows + other documents)
And if a co-applicant exists, returns the co-applicant checklist
  (3 document rows — Identity Proof, POA, Income Proof only)
And mandatory = true only for Identity Proof rows
And all persisted field values (documentName, status, uploadedAt,
  expiryDate, rejectionReason, expired) are returned
```

```
AC2: Document upload — POST /api/v1/documentation/upload-binary

Request (multipart/form-data):
{
  "applicationId": "string",
  "applicantId": "string",
  "documentType": "string",
  "documentName": "string",
  "file": binary
}

Response (success):
{
  "documentId": "string",
  "uploadedAt": "ISO 8601 timestamp"
}

Response (failure — 400):
{
  "error": "string"
}

Given the LO uploads a file via any document row
Then the backend stores the binary and links it to applicationId,
  applicantId, documentType, and documentName
And returns documentId and uploadedAt
And accepted file formats and size limits: see Open Item 1
```

```
AC3: Send borrower upload link —
  POST /api/v1/documentation/send-customer-portal

Request:
{
  "applicationId": "string",
  "applicantId": "string"
}

Response (success):
{
  "sentAt": "ISO 8601 timestamp",
  "deliveryStatus": "Sent"
}

Given the LO clicks "Send document upload link to customer"
Then the backend generates a secure, expiring token scoped to
  applicationId and applicantId
And dispatches the link to the borrower's contact channel
  (channel: see Open Item 2)
And persists sentAt and initial deliveryStatus = "Sent"
```

```
AC4: Upload link delivery status poll —
  GET /api/v1/documentation/upload-link-status?id={applicationId}&applicantId={applicantId}

Request:
  Query params: applicationId (string), applicantId (string)

Response:
{
  "deliveryStatus": "Sent" | "Opened" | "Uploaded",
  "sentAt": "ISO 8601 timestamp"
}

Given the frontend polls for delivery status
Then the backend returns the current delivery state:
  "Sent"     — link dispatched, no consumer activity yet
  "Opened"   — consumer loaded the upload portal
  "Uploaded" — consumer submitted at least one document
And state transitions are persisted as they occur
```

```
AC5: Document status update — PATCH /api/v1/documentation/document-status

Request:
{
  "applicationId": "string",
  "applicantId": "string",
  "documentType": "string",
  "status": "Received" | "Under Review" | "Approved" | "Rejected",
  "rejectionReason": "string"   // required when status = "Rejected"
}

Response (success):
{
  "documentType": "string",
  "status": "string",
  "updatedAt": "ISO 8601 timestamp",
  "uploadedAtReset": true | false
}

Response (failure — 400):
{
  "error": "Rejection reason required before this status can be saved."
}

Given the LO sets status to any value other than "Rejected"
Then the status is persisted and returned
Given the LO sets status to "Rejected"
Then rejectionReason is required — 400 returned if missing
And on success:
  - rejectionReason is persisted
  - uploadedAt for that document row is reset to null
  - A notification is dispatched to the borrower requesting re-upload
    (channel: see Open Item 2)
And uploadedAtReset = true is returned to signal the UI to clear
  the UPLOADED ON cell
```

```
AC6: Expiry date gate
Given the LO submits the application for underwriting review
Then the backend checks all document rows for expired EXPIRY DATEs
And if any row's expiryDate is earlier than today's date
Then the backend rejects the submission with 400:
  "One or more documents have expired. Update expiry dates or re-upload
   current versions before proceeding."
```

```
AC7: Identity Proof mandatory gate
Given the LO submits the application for underwriting review
Then the backend checks that Identity Proof has been uploaded
  (uploadedAt is non-null) for all applicants
And if Identity Proof is missing for any applicant
Then the backend rejects the submission with 400:
  "Identity Proof is required for all applicants before the application
   can advance."
And all other document rows (POA, Income Proof, Homeowner's Insurance,
  Existing Mortgage Statement) are non-mandatory and do not block submission
```

```
AC8: Closing workflow status — GET /api/v1/closing/workflow-status?id={applicationId}

Request:
  Query param: applicationId (string)

Response:
{
  "applicationId": "string",
  "currentStep": 1–6,
  "steps": [
    {
      "step": 1,
      "name": "Send Initial Disclosures",
      "status": "pending" | "complete",
      "completedAt": "ISO 8601 | null"
    },
    {
      "step": 2,
      "name": "Process & Approve",
      "status": "locked" | "pending" | "complete",
      "completedAt": "ISO 8601 | null"
    },
    {
      "step": 3,
      "name": "Schedule Closing",
      "status": "locked" | "pending" | "complete",
      "completedAt": "ISO 8601 | null"
    },
    {
      "step": 4,
      "name": "Closing / Account Opening",
      "status": "locked" | "pending" | "complete",
      "completedAt": "ISO 8601 | null"
    },
    {
      "step": 5,
      "name": "3-Business-Day Rescission",
      "status": "locked" | "pending" | "complete" | "skipped",
      "applicableTo": "primary-residence" | "second-home",
      "rescissionStartDate": "ISO 8601 | null",
      "rescissionExpiresAt": "ISO 8601 | null",
      "waiverOnFile": true | false
    },
    {
      "step": 6,
      "name": "Fund",
      "status": "locked" | "pending" | "complete",
      "completedAt": "ISO 8601 | null"
    }
  ]
}

Given the Closing Workflow Module loads
Then the backend returns current state of all 6 steps
```

```
AC9: Send Initial Disclosures — POST /api/v1/closing/send-initial-disclosures

Request:
{
  "applicationId": "string",
  "applicantId": "string"
}

Response (success):
{
  "step": 1,
  "status": "complete",
  "dispatchedAt": "ISO 8601 timestamp",
  "documentsDispatched": [
    "When Your Home Is On the Line brochure",
    "HELOC Initial Disclosure"
  ]
}

Given the LO clicks "Send Initial Disclosures"
Then both required Reg Z §1026.40(b) documents are dispatched to the borrower
And Step 1 is marked complete with dispatchedAt persisted
And the application pipeline gate for Step 1 is cleared
```

```
AC10: Reg Z §1026.40(b) pipeline gate — Step 1
Given Step 1 (Send Initial Disclosures) is NOT complete
When the backend receives a request to submit the application
  or collect a nonrefundable fee
Then the request is rejected with 400:
  "Compliance Alert: Initial HELOC disclosures must be sent before the
   application can be submitted or any nonrefundable fee collected
   (Reg Z §1026.40(b))."
```

```
AC11: Closing workflow step gate enforcement
Given Step 1 is not complete
Then any request touching Steps 2–6 returns 400:
  "Action Restricted: Prior closing workflow milestone requirements must
   be fully satisfied before generating subsequent disclosure sets."
Given Step 2 (Process & Approve) is not confirmed
Then Step 3 requests are rejected with the same 400 message
Given Step 4 (Closing) documents are not fully executed
Then Step 5 requests are rejected
Given Step 5 rescission period has not expired and no valid waiver is on file
Then Step 6 (Fund) requests are rejected
```

```
AC12: Reg Z §1026.23(a) rescission period calculation
Given Step 4 is complete and occupancy is "Primary Residence"
When the rescission period begins
Then the backend calculates rescissionStartDate as the LATEST of:
  (a) closing date
  (b) date Account Opening Disclosure was delivered
  (c) date ROR Notice was delivered
And rescissionExpiresAt = rescissionStartDate + 3 business days,
  where Saturday counts as a business day and Sunday and
  federal public holidays do NOT count
And Step 5 status = "pending" until rescissionExpiresAt is reached
  (or waiverOnFile = true)
And Step 6 is locked until Step 5 completes or waiver is on file
Given occupancy is "Second Home"
Then Step 5 status = "skipped"
And Step 6 gate opens directly after Step 4 completes
```

---

## Definition of Done

- [ ] AC1 verified: checklist returned with all 5 primary rows, 3 co-applicant rows (when present), mandatory = true only for Identity Proof
- [ ] AC2 verified: binary upload stored and linked; uploadedAt returned
- [ ] AC3 verified: secure token generated and dispatched; initial status = "Sent"
- [ ] AC4 verified: delivery status poll returns correct state through all three transitions
- [ ] AC5 verified: Rejected status requires rejectionReason; uploadedAt reset; borrower notification triggered
- [ ] AC6 verified: expired documents block underwriting submission with exact error text
- [ ] AC7 verified: Identity Proof absence blocks submission; all other rows are non-blocking
- [ ] AC8 verified: workflow-status returns all 6 steps with correct statuses
- [ ] AC9 verified: both Reg Z §1026.40(b) documents dispatched; Step 1 marked complete
- [ ] AC10 verified: application submission and nonrefundable fee collection blocked until Step 1 complete
- [ ] AC11 verified: all downstream step gates enforced
- [ ] AC12 verified: rescission window calculated correctly; Saturday counts; Sunday/federal holidays do not; second home skips Step 5
- [ ] All error responses return exact message text per Error Messages spec
- [ ] Stakeholder validation: full documentation flow tested against MWAFCU test data

---

## Open Items

| # | Field / Section | Issue | Owner | Status |
|---|---|---|---|---|
| 1 | Upload file formats and size limits | Accepted file formats and maximum file size not documented. Required before upload validation can be configured server-side. | Tarun | Values needed |
| 2 | Notification channel for rejected documents and upload link | The spec says borrower is notified "via their registered communication channel." Email, SMS, or both — and template content — not specified. Required before AC3 and AC5 notification dispatch can be built. | Paula Nickell | Values needed |
| 3 | Rescission waiver upload | Reg Z §1026.23(e) waiver is referenced as a gate bypass in Step 5 but no endpoint or upload mechanism is defined. Required before waiverOnFile logic in AC12 can be implemented. | Tarun | Clarification needed |

---

## Audit Trail Events

| Trigger | Event | Audit Tab Message |
|---------|-------|-------------------|
| Document uploaded | Document Uploaded | {{documentType}} uploaded by {{userName}} for application #{{applicationId}} |
| Document status set to Rejected | Document Rejected | {{documentType}} rejected by {{userName}} for application #{{applicationId}}. Reason: {{rejectionReason}} |
| Upload link dispatched to borrower | Upload Link Sent | Document upload link sent to {{applicantName}} by {{userName}} for application #{{applicationId}} |
| Borrower uploads via portal | Document Received via Portal | {{documentType}} submitted by {{applicantName}} via portal for application #{{applicationId}} |
| Initial disclosures sent (Step 1) | Initial Disclosures Sent | Initial HELOC disclosures sent to {{applicantName}} by {{userName}} for application #{{applicationId}} (Reg Z §1026.40(b)) |
| Reg Z §1026.40(b) gate breached | Disclosure Compliance Breach | Compliance alert: initial disclosures not sent before application submission for application #{{applicationId}} |
| Rescission period begins (Step 5) | Rescission Period Started | 3-business-day rescission period started for application #{{applicationId}}. Expires: {{rescissionExpiresAt}} |
| Rescission period expires | Rescission Period Expired | Rescission period expired for application #{{applicationId}}. Funding gate cleared. |

---

## Error Messages

| Error Scenario | User Message |
|----------------|--------------|
| Rejected status saved without rejection reason | Rejection reason required before this status can be saved. |
| Initial disclosures not sent before application submission or fee collected | Compliance Alert: Initial HELOC disclosures must be sent before the application can be submitted or any nonrefundable fee collected (Reg Z §1026.40(b)). |
| LO attempts to advance a locked closing step | Action Restricted: Prior closing workflow milestone requirements must be fully satisfied before generating subsequent disclosure sets. |
| Document generation / dispatch engine times out | Document Generation Error: Compliance package failed to render. Check system configuration and retry generation. |
| Expired document blocks underwriting submission | One or more documents have expired. Update expiry dates or re-upload current versions before proceeding. |
| Identity Proof missing at submission | Identity Proof is required for all applicants before the application can advance. |
| File upload fails | The document could not be uploaded. Please try again. If the issue continues, contact your system administrator. |
