# Race Condition in Investigation Token Generation — Security Write-up

![Category](https://img.shields.io/badge/Category-Web%20Application%20Security-blue)
![Vulnerability](https://img.shields.io/badge/Vulnerability-Race%20Condition-red)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Overview

A race condition vulnerability was identified in a web application's investigation-token generation process.

The application was designed to issue only one investigation token per report. However, multiple concurrent requests could pass the backend validation before the report state was updated, resulting in multiple valid tokens being generated for the same report.

## Vulnerability Information

- **Vulnerability:** Race Condition
- **Affected Component:** Investigation Token Generation
- **HTTP Method:** POST
- **Endpoint:** `/api/reports/12/issue-token`
- **Affected Resource:** Investigation Report (ID: 12)
- **Root Cause:** Improper handling of concurrent requests
- **Impact:** Multiple tokens generated for a resource that should receive only one.

## Investigation & Enumeration

- Accessed the web application in the authorised lab environment.
- Identified the investigation report and its AI-assisted risk classification.
- Reviewed the token-generation functionality.
- Issued an initial request and observed successful token generation.
- Sent another sequential request and confirmed that the application rejected duplicate token generation.
- Reset the application to its initial state.
- Identified the HTTP POST endpoint responsible for issuing investigation tokens.
- Investigated how simultaneous requests interacted with the same report.
- Used concurrent requests to test the backend's state-management behaviour.
- Observed multiple successful token-generation responses.
- Examined the token history and confirmed that multiple valid tokens had been generated for the same report.

## Technical Analysis

### Understanding the Race Condition

A race condition occurs when multiple requests interact with the same resource at nearly the same time, before the application completes the required state update.

The vulnerable backend followed this sequence:

1. Check whether the report already has an investigation token.
2. Generate an investigation token.
3. Mark the report as processed.

The problem was that multiple requests could pass the initial validation before the backend updated the report state.

Consequently, more than one request could generate a token.

### Normal Application Behaviour

Expected behaviour:

- The first request generates an investigation token.
- The report is marked as processed.
- Subsequent requests are rejected.
- Only one token exists per report.

Observed vulnerable behaviour:

- Multiple requests reached the backend concurrently.
- Several requests passed the initial validation.
- Multiple tokens were generated before the state update was completed.

## Proof of Concept

**Affected HTTP Endpoint:**

```http
POST /api/reports/12/issue-token
```

**Request Method:** `POST`

**Resource ID:** `12`

The application was tested using concurrent requests in the isolated lab environment.

The test demonstrated that multiple requests could trigger the same token-generation operation before the backend completed its state update.

## Findings

| Test | Expected Behaviour | Observed Behaviour |
|---|---|---|
| First request | Generate one token | Successful |
| Second sequential request | Reject duplicate token | Rejected |
| Multiple concurrent requests | Generate only one token | Multiple tokens generated |
| AI classification | Provide a risk recommendation | Worked as intended |
| Backend state enforcement | Prevent duplicate tokens | Failed |

## Root Cause

The AI classifier was not responsible for the vulnerability.

The actual problem was the backend's failure to enforce the one-token-per-report rule atomically.

The application performed validation and token generation as separate operations without sufficient protection against concurrent requests.

## Remediation

The following security measures can prevent this vulnerability:

**1. Atomic Operations**

Combine validation and state modification into one atomic operation so concurrent requests cannot bypass the check.

**2. Database Locking**

Use appropriate database locks to coordinate concurrent access to the same report.

**3. Database Transactions**

Perform token generation and report-state updates within a transaction to maintain consistency.

**4. Unique Constraints**

Enforce a database-level uniqueness constraint to prevent multiple tokens from being associated with the same report.

**5. Idempotency Controls**

Ensure repeated requests for the same logical operation do not generate additional tokens.

## Answers / Verification

| Question | Answer |
|---|---|
| What vulnerability occurs when multiple requests interact with the same resource? | `Race condition` |
| What makes a race condition possible? | `Timing` |
| How many investigation tokens should one report generate? | `One` |
| What HTTP method issues the token? | `POST` |
| Is the AI classifier the root cause? | `Nay` |
| What flag confirms the vulnerability? | `THM{one_token_too_many}` |

## Flag

```text
THM{one_token_too_many}
```

## Key Learning

- Race condition vulnerabilities
- Concurrent HTTP requests
- Backend state management
- HTTP POST request analysis
- Token-generation workflows
- Application-level security enforcement
- Atomic operations and database transactions
- Database locking and uniqueness constraints
- Idempotency in web applications
- Secure backend development

## Conclusion

This investigation demonstrated how improper concurrency handling can introduce a race condition in a web application.

Even though the application correctly rejected sequential duplicate requests, concurrent requests bypassed the intended validation and generated multiple investigation tokens.

The main security lesson is that backend validation must remain reliable under concurrent execution. Security-sensitive operations should be enforced atomically rather than relying on application-level checks alone.

**Status:** Vulnerability Successfully Identified and Reproduced
