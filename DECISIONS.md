
# SENTINEL - ARCHITECTURAL DECISIONS

## 1. Purpose

This document records important technical and architectural decisions made during Sentinel development.

All developers and AI assistants working on Sentinel must follow these decisions.

Changes require justification and documentation.

## 2. Technology Decisions

### DEC-001: Backend Language

Decision: Python.

Reason:
- Strong AI ecosystem.
- Excellent support for LangGraph.
- Suitable for cybersecurity log analysis.
- Good integration with OpenAI APIs.
- Easy to develop and maintain.

Status: Accepted.

### DEC-002: Backend Framework

Decision: FastAPI.

Reason:
- Simple REST API development.
- Automatic API documentation.
- Pydantic validation.
- Asynchronous request handling.
- Good integration with Python AI libraries.

Status: Accepted.

### DEC-003: Frontend Framework

Decision: React with Vite.

Reason:
- Component-based architecture.
- Good dashboard development support.
- Large ecosystem.
- Easy backend integration.

Status: Accepted.

### DEC-004: AI Model

Decision: GPT API.

Reason:
- Supports reasoning and structured outputs.
- Supports tool calling.
- Suitable for agent-based workflows.
- Integrates with LangGraph.

Status: Accepted.

Note:
Model selection must remain configurable so alternative models can be evaluated later.

### DEC-005: Agent Orchestration

Decision: LangGraph.

Reason:
- Supports stateful agent workflows.
- Supports conditional routing.
- Supports iterative investigation.
- Supports shared state.
- Supports human approval interruptions.
- Provides workflow checkpointing.

Status: Accepted.

### DEC-006: Database

Decision: PostgreSQL.

Reason:
- Reliable relational database.
- Supports structured records.
- Supports JSONB.
- Supports relationships between investigations, evidence and alerts.
- Suitable for audit and reporting records.

Status: Accepted.

### DEC-007: Initial Security Data

Decision: Simulated JSON security datasets.

Reason:
- Safe for hackathon development.
- No production security access required.
- Easy to test.
- Reproducible investigation scenarios.

Status: Accepted.

### DEC-008: Knowledge Retrieval

Decision: Introduce RAG and ChromaDB after the basic investigation workflow is functional.

Reason:
- Avoid unnecessary early complexity.
- Allow security policies and documents to be retrieved later.
- Keep initial development focused on agent orchestration.

Status: Planned.

### DEC-009: Monitoring

Decision: Start with Python structured logging and automated tests. Evaluate LangSmith for advanced tracing.

Reason:
- Keeps initial implementation simple.
- Provides basic execution visibility.
- Allows later agent-level monitoring.

Status: Accepted.

## 3. Security Decisions

### SEC-001: Defensive-Only System

Sentinel must operate strictly within authorised defensive security environments.

Unauthorised access, exploitation, persistence, evasion and offensive activities are prohibited.

Status: Mandatory.

### SEC-002: Human Approval

Disruptive security actions must require explicit human approval.

Examples:
- Account disabling.
- Device isolation.
- Blocking important services.
- Significant security configuration changes.

Status: Mandatory.

### SEC-003: Least Privilege

Every agent must receive only the tools and permissions necessary for its assigned responsibility.

Status: Mandatory.

### SEC-004: Secret Management

API keys and sensitive credentials must be stored in environment variables or an approved secrets manager.

Secrets must never be committed to GitHub or exposed through frontend code.

Status: Mandatory.

### SEC-005: Evidence Integrity

Investigation conclusions must be linked to supporting evidence.

The system must distinguish:
- Observed facts.
- AI-generated hypotheses.
- Unverified intelligence.
- Missing evidence.

Status: Mandatory.

### SEC-006: Audit Integrity

Security-sensitive activities must be recorded in tamper-evident audit records.

Application-level audit history must be append-only.

Status: Mandatory.

### SEC-007: Safe Failure

If an AI model, tool, database or integration fails:

- Record the failure.
- Preserve available evidence.
- Do not invent investigation results.
- Do not execute unapproved responses.
- Mark incomplete investigations appropriately.
- Allow authorised analysts to review the failure.

Status: Mandatory.

## 4. Development Decisions

### DEV-001: Incremental Development

Build the system phase by phase.

Do not implement the entire application at once.

Status: Accepted.

### DEV-002: Modular Architecture

Keep agents, API routes, models, tools and database operations in separate modules.

Status: Accepted.

### DEV-003: Testing

Every major feature must have appropriate tests.

Do not claim a feature works without testing it.

Status: Accepted.

### DEV-004: Documentation

Update relevant Markdown documents whenever architecture, API contracts, database schemas or development status changes.

Status: Accepted.

### DEV-005: No Unnecessary Dependencies

Only add libraries when they solve a real project requirement.

Status: Accepted.

## 5. AI Developer Collaboration

Primary Developer: Claude.

Project Architect: ChatGPT.

Project Owner: User.

Responsibilities:

Claude:
- Implement approved architecture.
- Write and modify code.
- Run tests.
- Fix implementation errors.
- Update development documentation.

ChatGPT:
- Design system architecture.
- Define technical requirements.
- Review implementation decisions.
- Evaluate agent workflows.
- Identify security and integration issues.
- Guide future development.

User:
- Own the project.
- Approve major changes.
- Run the application.
- Validate functionality.
- Manage development decisions.

## 6. Architecture Change Process

Before changing an accepted decision:

1. Explain the proposed change.
2. Identify the problem it solves.
3. Explain the advantages and disadvantages.
4. Identify affected components.
5. Obtain project owner approval.
6. Update this document.
7. Update other affected documentation.

## 7. Decision History

| Decision | Status |
|---|---|
| Python backend | Accepted |
| FastAPI | Accepted |
| React frontend | Accepted |
| GPT API | Accepted |
| LangGraph | Accepted |
| PostgreSQL | Accepted |
| Simulated security datasets | Accepted |
| RAG and ChromaDB | Planned |
| Advanced monitoring | Planned |
| Human approval for disruptive actions | Mandatory |
