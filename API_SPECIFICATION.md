
# SENTINEL - API SPECIFICATION

## 1. Overview

Sentinel uses FastAPI to expose backend functionality through REST APIs.

The frontend communicates with the backend using HTTP requests and JSON responses.

Base URL during development:

http://localhost:8000

API documentation:

http://localhost:8000/docs

## 2. API Design Principles

- Use RESTful endpoint conventions.
- Use JSON for request and response bodies.
- Validate requests using Pydantic.
- Return meaningful HTTP status codes.
- Handle errors consistently.
- Require authentication for protected operations.
- Apply role-based access control.
- Never expose API keys or secrets.
- Record security-sensitive operations.

## 3. Health API

### GET /api/v1/health

Purpose:
Check whether the backend is running.

Example response:

{
  "status": "healthy",
  "service": "sentinel-backend",
  "version": "1.0.0"
}

## 4. Alert APIs

### POST /api/v1/alerts

Purpose:
Receive a new security alert.

Example request:

{
  "title": "Suspicious Login Detected",
  "description": "Unusual login activity detected",
  "source": "identity_system",
  "severity": "high",
  "user_id": "USR-1001",
  "timestamp": "2026-12-06T08:30:00Z"
}

Example response:

{
  "alert_id": "ALT-1001",
  "status": "received",
  "message": "Alert received successfully"
}

### GET /api/v1/alerts

Purpose:
Retrieve security alerts.

### GET /api/v1/alerts/{alert_id}

Purpose:
Retrieve a specific alert.

## 5. Investigation APIs

### POST /api/v1/investigations

Purpose:
Start an investigation for an existing alert.

Example request:

{
  "alert_id": "ALT-1001"
}

Example response:

{
  "investigation_id": "INV-1001",
  "status": "started",
  "message": "Investigation started"
}

### GET /api/v1/investigations

Purpose:
Retrieve all investigations.

### GET /api/v1/investigations/{investigation_id}

Purpose:
Retrieve investigation details and current status.

### GET /api/v1/investigations/{investigation_id}/timeline

Purpose:
Retrieve the reconstructed incident timeline.

### GET /api/v1/investigations/{investigation_id}/evidence

Purpose:
Retrieve collected investigation evidence.

### GET /api/v1/investigations/{investigation_id}/agents

Purpose:
Retrieve agent execution status and findings.

## 6. Investigation Control APIs

### POST /api/v1/investigations/{investigation_id}/resume

Purpose:
Resume a paused investigation after an authorised workflow event.

### POST /api/v1/investigations/{investigation_id}/cancel

Purpose:
Cancel an active investigation.

Cancellation must be recorded in the audit log.

## 7. Risk Assessment APIs

### GET /api/v1/investigations/{investigation_id}/risk

Purpose:
Retrieve severity, confidence and impact assessment.

Example response:

{
  "severity": "high",
  "confidence": 0.85,
  "reason": "Multiple related suspicious events were identified"
}

Confidence values must be based on a documented assessment method and must not be treated as guaranteed probabilities.

## 8. Response APIs

### GET /api/v1/investigations/{investigation_id}/responses

Purpose:
Retrieve proposed response actions.

### POST /api/v1/responses/{response_id}/approve

Purpose:
Record an authorised human approval.

### POST /api/v1/responses/{response_id}/reject

Purpose:
Record a human rejection.

### POST /api/v1/responses/{response_id}/execute

Purpose:
Execute an approved defensive response through an authorised integration.

Requirements:
- Verify approval.
- Verify user permissions.
- Validate the requested action.
- Prevent duplicate execution.
- Record execution status.
- Use simulated response integrations initially.

### GET /api/v1/responses/{response_id}/verify

Purpose:
Verify the outcome of an executed response.

## 9. Reporting APIs

### GET /api/v1/reports

Purpose:
Retrieve generated investigation reports.

### GET /api/v1/reports/{report_id}

Purpose:
Retrieve a specific investigation report.

### GET /api/v1/reports/{report_id}/download

Purpose:
Download an investigation report.

## 10. Audit APIs

### GET /api/v1/audit-logs

Purpose:
Retrieve audit records.

Access must be restricted to authorised roles.

Audit records must include:
- Actor.
- Action.
- Timestamp.
- Investigation ID.
- Related entity.
- Result.
- Relevant evidence references.

## 11. Error Response Format

Example:

{
  "error": {
    "code": "INVESTIGATION_NOT_FOUND",
    "message": "The requested investigation does not exist"
  }
}

## 12. HTTP Status Codes

- 200: Successful request.
- 201: Resource created.
- 202: Request accepted for processing.
- 400: Invalid request.
- 401: Authentication required.
- 403: Permission denied.
- 404: Resource not found.
- 409: Conflicting operation.
- 422: Validation error.
- 500: Internal server error.

## 13. API Security Requirements

- Validate all input.
- Authenticate protected requests.
- Enforce role-based permissions.
- Apply rate limiting where appropriate.
- Avoid exposing internal errors.
- Keep secrets server-side.
- Record sensitive actions.
- Require approval before disruptive responses.

## 14. Implementation Note

These endpoints define the intended API contract.

Implement them incrementally according to the development roadmap.

Do not create non-functional endpoints merely to satisfy the specification.

Update this document whenever an API contract changes.
