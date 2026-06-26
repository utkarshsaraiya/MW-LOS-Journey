# BE: HELOC LOS — Membership Tab API

**Spec reference:** `products/heloc/journeys/los/02-membership.md`
**Client:** MidWest America FCU
**Engineering Group:** Backend

---

## User Story

As the HELOC LOS backend, I want to expose all Membership tab API endpoints — core membership lookup, OFAC compliance check, FOM eligibility validation, membership confirmation, and e-document dispatch — so that membership status is enforced as a hard pipeline gate before the loan advances to underwriting.

---

## Business Context

- **Current pain:** No HELOC membership verification or membership initiation API exists in the Algebrik platform for MWAFCU.
- **Post-implementation state:** The backend queries the core system (Symitar) for membership status on page load, runs OFAC screening, validates FOM eligibility against MWAFCU's charter boundaries, creates the share account on confirmation, dispatches e-document packets via Synergy (DRS), and enforces a pipeline gate blocking downstream stages until all parties are confirmed Members.
- **Scope IN:** All 6 endpoints in `02-membership.md` — membership lookup, OFAC check, FOM eligibility check, membership confirmation, document packet dispatch, document status polling. Core integration via Symitar (version pending OI-4). Document dispatch via Synergy/DRS (pending OI-9).
- **Scope OUT:** Credit decision, underwriting, any other LOS tab. Document generation config (CTI values, BatchTemplateId, SmartIndexing — blocked until received from MWAFCU).
- **Impact:** All MWAFCU HELOC applications.

---

## Acceptance Criteria

```
AC1: Membership lookup on page load — GET /api/v1/membership/lookup?ssn={ssn}

Request:
  Query param: ssn (string, 9-digit)

Response (member found):
{
  "memberStatus": "Member",
  "memberNumber": "string",
  "memberSince": "MM/DD/YYYY"
}

Response (no match):
{
  "memberStatus": "Non-Member",
  "memberNumber": null,
  "memberSince": null
}

Given the Membership tab loads for an application
Then the backend calls this endpoint once for the primary applicant SSN
And if a co-applicant exists, calls it once for the co-applicant SSN
And on Member match, memberNumber and memberSince are persisted
  and returned to the frontend to populate the read-only fields
And on Non-Member, memberNumber and memberSince are returned as null
And on core system timeout, a structured error response is returned
  (see Error Messages)
```

```
AC2: OFAC compliance check on page load —
  GET /api/v1/compliance/ofac-check?id={applicantId}

Request:
  Query param: applicantId (string)

Response (clear):
{
  "ofacStatus": "Clear",
  "badgeText": "✔ OFAC Clear"
}

Response (match):
{
  "ofacStatus": "Match",
  "badgeText": "OFAC Review Required — File Locked"
}

Given the Membership tab loads for an application
Then the backend calls this endpoint once for the primary applicant
And if a co-applicant exists, calls it once for the co-applicant
And on Match, the pipeline gate is locked:
  membership processing is disabled and the loan cannot advance
  until a compliance officer logs a manual override
And on OFAC service unavailability (MWA-R004 not yet live):
  fallback behavior: see Open Item 3
```

```
AC3: FOM eligibility check — POST /api/v1/membership/check-eligibility

Request (varies by eligibility path):

  LIVE:
  { "applicationId": "string", "eligibility": "LIVE",
    "liveZipCode": "string" }

  WORK:
  { "applicationId": "string", "eligibility": "WORK",
    "workZipCode": "string" }

  WORSHIP:
  { "applicationId": "string", "eligibility": "WORSHIP",
    "worshipZipCode": "string", "churchName": "string" }

  STUDY:
  { "applicationId": "string", "eligibility": "STUDY",
    "university": "string" }

  FAMILY:
  { "applicationId": "string", "eligibility": "FAMILY",
    "firstName": "string", "lastName": "string",
    "relationshipToMember": "string", "emailId": "string" (optional) }

Response (eligible):
{
  "eligible": true,
  "membershipGroup": "string"
}

Response (not eligible — 400):
{
  "eligible": false,
  "error": "Criteria provided falls outside of credit union field of
    membership charter parameters."
}

Given the LO clicks Check Eligibility in the modal
Then the backend validates the submitted eligibility data
  against MWAFCU's FOM charter boundaries
And on success, membershipGroup is returned and persisted
And on failure, the 400 error is returned with the exact message above
And all 5 eligibility paths are validated server-side:
  LIVE and WORK: zip code within geographic charter boundaries
  WORSHIP: zip code + church name
  STUDY: university from authorized institution list (see Open Item 6)
  FAMILY: first name, last name, relationship are all present
    and relationship is a valid value (see Open Item 7)
```

```
AC4: Confirm Membership — POST /api/v1/membership/confirm

Request:
{
  "applicationId": "string",
  "applicantId": "string",
  "membershipType": "string",   // e.g. "General" — see Open Item 5
  "eligibility": "string",      // LIVE | WORK | WORSHIP | STUDY | FAMILY
  "membershipGroup": "string",
  // eligibility-specific fields matching AC3 request structure
}

Response (success):
{
  "memberStatus": "Member",
  "memberNumber": "string",
  "memberSince": "MM/DD/YYYY"
}

Response (failure — 400):
{
  "error": "string"
}

Given the LO clicks Confirm Membership in the modal
Then the backend submits the FOM parameters to Symitar
  to create the share account (version: see Open Item 4)
And on success, memberNumber and memberSince are persisted
  and returned to the frontend to update the read-only fields
  and transition the badge from Non-Member to Member
And on failure, a structured error response is returned
```

```
AC5: Pipeline gate enforcement
Given the membership status for any party (primary or co-applicant) is Non-Member
When the backend receives a request to advance the loan to downstream stages
  (application summary, documentation signing, funding)
Then the backend rejects the request with a 400 error:
  "Membership verification is incomplete. All applicants must be confirmed
   Members before the loan can proceed."
Given all parties show Member status
Then the pipeline gate is cleared and downstream requests are permitted
```

```
AC6: Document packet dispatch —
  POST /api/v1/documents/membership/send-packet

Request:
{
  "applicationId": "string",
  "dispatchMethod": "send-to-member" | "sign-in-branch",
  "applicantEmail": "string",      // required when dispatchMethod = "send-to-member"
  "journalEmailId": "string"       // required when dispatchMethod = "sign-in-branch"
                                   // (value pending: see Open Item 8)
}

Response (success):
{
  "packetId": "string",
  "status": "Dispatched",
  "dispatchedAt": "ISO 8601 timestamp"
}

Response (delivery failure — 422):
{
  "error": "Delivery failure: please confirm email address formatting."
}

Given the LO clicks Send to Member or Sign in Branch
Then the backend packages the two required documents via Synergy (DRS):
  1. Membership Application Form
  2. Account Disclosure Statement
  (Synergy config — CTI values, BatchTemplateId, SmartIndexing:
   see Open Item 9)
And dispatchMethod = "send-to-member" routes to applicantEmail
And dispatchMethod = "sign-in-branch" routes to journalEmailId
And on success, packetId and dispatchedAt are persisted
And on delivery failure, the 422 error is returned
```

```
AC7: Document status poll — GET /api/v1/documents/status?applicationId={id}

Request:
  Query param: applicationId (string)

Response:
{
  "documents": [
    {
      "documentName": "string",   // "Membership Application Form" |
                                  //  "Account Disclosure Statement"
      "status": "string"          // "Not Signed" | "Signed" | "Undelivered"
    }
  ]
}

Given the LO clicks the Refresh icon in the EDoc section
Then the backend queries Synergy (DRS) for the current signature status
And returns the status for each document in the packet
And status transitions from "Not Signed" to "Signed"
  are also pushed via webhook without requiring a manual refresh
```

---

## Definition of Done

- [ ] AC1 verified: membership lookup fires for primary and co-applicant on page load; Member/Non-Member correctly returned with memberNumber and memberSince
- [ ] AC2 verified: OFAC check fires for primary and co-applicant on page load; Match state locks pipeline
- [ ] AC3 verified: all 5 eligibility paths validated server-side; membershipGroup returned on success; 400 with exact error message on failure
- [ ] AC4 verified: Symitar share account creation on Confirm Membership; memberNumber and memberSince returned
- [ ] AC5 verified: pipeline gate blocks downstream requests when any party is Non-Member
- [ ] AC6 verified only after Synergy/DRS CTI values, BatchTemplateId, SmartIndexing received from MWAFCU and journal email ID received from Erin Mason
- [ ] AC7 verified: document status poll returns correct per-document statuses; webhook transitions Not Signed → Signed
- [ ] All error responses return exact message text per Error Messages spec
- [ ] Stakeholder validation: full membership flow tested end-to-end against MWAFCU core (Symitar) test data

---

## Open Items

| # | Field / Section | Issue | Owner | Status |
|---|---|---|---|---|
| 2 | Eligibility dropdown | Are all 5 paths (LIVE/WORK/WORSHIP/STUDY/FAMILY) applicable to MWAFCU's Fort Wayne, Indiana charter? Determines which paths the server-side validation must support. | Paula Nickell | Values needed |
| 3 | OFAC badge fallback | OFAC not yet enabled on MWAFCU's TransUnion account (MWA-R004). What should the API return before OFAC is live — Pending, Not Configured, or omit the check entirely? | Paula Nickell | Values needed — MWA-R004 |
| 4 | Symitar version | Membership lookup and confirmation APIs must align with confirmed Symitar version (2022.1 vs 2023.1). Build cannot start on core integration until confirmed. | Erin Mason | Blocked — MWA-R010 |
| 5 | Membership Type dropdown | Is "General" the only valid membershipType value for MWAFCU? Determines server-side enumeration for Confirm Membership request validation. | Paula Nickell / Mark Doepner | Values needed |
| 6 | University dropdown (STUDY path) | Authorized institution list for MWAFCU's Fort Wayne charter not documented. Required for server-side validation of the STUDY eligibility path. | Paula Nickell | Values needed |
| 7 | Relationship to Member dropdown (FAMILY path) | Valid relationship values not documented. Required for server-side validation of the FAMILY eligibility path. | Paula Nickell | Values needed |
| 8 | Sign in Branch — journal email ID | Branch iPad journal email ID pending from Erin Mason (MWA-R026). Required before sign-in-branch dispatch can be implemented. | Erin Mason | Blocked — MWA-R026 |
| 9 | EDoc generation (Synergy/DRS) | CTI values, BatchTemplateId, and SmartIndexing configuration not yet received from MWAFCU (Rep: Doug Hawkins). AC6 cannot be built until received. | MWAFCU / Doug Hawkins | Blocked — values needed |

---

## Audit Trail Events

| Trigger | Event | Audit Tab Message |
|---------|-------|-------------------|
| Core lookup returns Member | Membership Verified | {{applicantName}} verified as existing member (#{{memberNumber}}) on application #{{applicationId}} |
| Confirm Membership succeeds | Membership Initiated | Membership initiated for {{applicantName}} by {{userName}} on application #{{applicationId}} — Member Number: {{memberNumber}} |
| OFAC check returns clear | OFAC Clear | OFAC check cleared for {{applicantName}} on application #{{applicationId}} |
| OFAC check returns a match | OFAC Flag | OFAC match flagged for {{applicantName}} on application #{{applicationId}} — file locked pending compliance review |
| Document packet dispatched | E-Doc Dispatched | Membership document packet dispatched via {{dispatchMethod}} by {{userName}} for application #{{applicationId}} |
| Document status transitions to Signed | E-Doc Signed | {{documentName}} signed by {{applicantName}} for application #{{applicationId}} |

---

## Error Messages

| Error Scenario | User Message |
|----------------|--------------|
| Core lookup times out on page load | Core lookup timed out. Please check connectivity and use the manual Refresh tool. |
| OFAC match detected | OFAC Review Required — File Locked. Please contact your compliance officer before proceeding. |
| FOM eligibility check fails (outside charter) | Criteria provided falls outside of credit union field of membership charter parameters. |
| Confirm Membership — core system unavailable | We couldn't create the membership account right now. Please try again. If the issue continues, contact your system administrator. |
| Pipeline gate blocks downstream advance | Membership verification is incomplete. All applicants must be confirmed Members before the loan can proceed. |
| E-sign delivery failure (email bounce) | Delivery failure: please confirm email address formatting. |
