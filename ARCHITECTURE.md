
# SENTINEL - SYSTEM ARCHITECTURE

## 1. Project Overview

Sentinel is an Agentic AI-powered Security Operations Centre (SOC) investigation and response system.

Its purpose is to autonomously investigate security alerts using multiple specialised AI agents, authorised tools, simulated security logs, and structured evidence.

The system must demonstrate genuine agentic behaviour, including autonomous planning, tool calling, iterative investigation, evidence correlation, dynamic replanning, risk assessment, and human-approved defensive response.

## 2. Project Objectives

- Receive and process security alerts.
- Analyse alert characteristics and create investigation plans.
- Delegate tasks to specialised AI agents.
- Collect evidence from authorised security data sources.
- Analyse identity, endpoint, network, and application events.
- Correlate evidence from multiple sources.
- Reconstruct incident timelines.
- Identify affected accounts and devices.
- Assess incident severity and confidence.
- Identify missing evidence and request additional information.
- Recommend proportionate defensive responses.
- Require human approval for disruptive actions.
- Verify approved response execution.
- Generate investigation reports.
- Maintain tamper-evident audit records.

## 3. Technology Stack

### Frontend
- React
- Vite
- Tailwind CSS
- Recharts

### Backend
- Python
- FastAPI
- Pydantic

### AI and Agent Orchestration
- GPT API
- LangGraph
- OpenAI Python SDK

### Database
- PostgreSQL
- SQLAlchemy
- Alembic

### Initial Security Data
- Simulated JSON alerts
- Simulated authentication logs
- Simulated endpoint events
- Simulated network events
- Simulated cloud audit events
- Simulated asset inventory

### Knowledge Retrieval
- RAG
- ChromaDB (introduced when required)
- Approved security policies and documentation

### Monitoring
- Python structured logging
- LangSmith (optional)
- Automated tests with Pytest

## 4. High-Level Architecture

The system contains the following layers:

1. Presentation Layer
2. API Layer
3. Agent Orchestration Layer
4. Specialised Agent Layer
5. Security Tool Integration Layer
6. Knowledge Retrieval Layer
7. Data Persistence Layer
8. Human Approval and Response Layer
9. Monitoring and Audit Layer

### Architecture Flow

Security Alert
    |
    v
React SOC Dashboard
    |
    v
FastAPI Backend
    |
    v
LangGraph Orchestrator
    |
    +--> Alert Triage Agent
    |
    +--> Log Analysis Agent
    |
    +--> Identity Analysis Agent
    |
    +--> Threat Intelligence Agent
    |
    +--> Evidence Correlation Agent
    |
    +--> Timeline Agent
    |
    +--> Risk Assessment Agent
    |
    +--> Response Agent
    |
    +--> Reporting Agent
    |
    v
Investigation Results
    |
    v
Human Approval
    |
    v
Approved Defensive Response
    |
    v
Response Verification
    |
    v
Final Incident Report and Audit Record

## 5. Agent Architecture

### Orchestrator Agent

The central coordinator of the system.

Responsibilities:
- Receive investigation requests.
- Analyse investigation context.
- Create investigation plans.
- Delegate tasks to specialised agents.
- Maintain shared investigation state.
- Track completed and pending tasks.
- Trigger additional investigation when necessary.
- Handle agent failures.
- Decide when investigation is complete.

### Alert Triage Agent

Responsibilities:
- Analyse incoming alerts.
- Identify alert type.
- Extract important indicators.
- Determine initial priority.
- Recommend investigation requirements.

### Log Analysis Agent

Responsibilities:
- Search authorised simulated logs.
- Identify suspicious events.
- Detect unusual patterns.
- Return structured evidence.

### Identity Analysis Agent

Responsibilities:
- Examine authentication records.
- Analyse login locations and timestamps.
- Identify unusual login behaviour.
- Identify potentially affected accounts.

### Threat Intelligence Agent

Responsibilities:
- Check approved public threat intelligence sources.
- Evaluate relevant indicators.
- Return source references and confidence.
- Distinguish confirmed intelligence from uncertain matches.

### Evidence Correlation Agent

Responsibilities:
- Connect findings from different agents.
- Identify relationships between events.
- Detect suspicious combinations.
- Identify contradictory or missing evidence.

### Timeline Agent

Responsibilities:
- Organise events chronologically.
- Normalise timestamps to UTC.
- Identify important incident milestones.
- Produce a structured incident timeline.

### Risk Assessment Agent

Responsibilities:
- Evaluate potential impact.
- Assess evidence reliability.
- Determine severity.
- Assign confidence.
- Explain the reasoning behind risk decisions.

### Response Agent

Responsibilities:
- Recommend proportionate defensive actions.
- Check response permissions.
- Request human approval for disruptive actions.
- Coordinate approved response execution.
- Verify response results.

### Reporting Agent

Responsibilities:
- Summarise investigation findings.
- Generate incident reports.
- Include evidence and timelines.
- Document uncertainty.
- Include recommendations and response status.

## 6. Shared Investigation State

LangGraph will manage a structured shared investigation state.

The state should include:

- investigation_id
- alert_id
- alert_details
- investigation_plan
- completed_tasks
- pending_tasks
- collected_evidence
- agent_findings
- affected_entities
- incident_timeline
- missing_evidence
- severity
- confidence
- recommended_actions
- approval_status
- response_status
- investigation_status
- errors
- audit_references

Agents must update only the fields relevant to their responsibilities.

## 7. Agent Communication

Agents will communicate through the LangGraph workflow and shared investigation state.

The orchestrator controls task execution and hand-offs.

Agents must return structured outputs rather than unstructured conversational messages wherever possible.

The orchestrator must support:
- Sequential execution.
- Parallel execution where appropriate.
- Conditional routing.
- Investigation loops.
- Dynamic replanning.
- Error handling.
- Human approval interrupts.

## 8. Investigation Lifecycle

1. Alert received.
2. Alert validated.
3. Triage performed.
4. Investigation plan generated.
5. Agents collect evidence.
6. Evidence is correlated.
7. Missing evidence is identified.
8. Additional investigation is performed if required.
9. Timeline is reconstructed.
10. Severity and confidence are assessed.
11. Response recommendations are generated.
12. Human approval is requested when required.
13. Approved response is executed.
14. Response success is verified.
15. Final report is generated.
16. Audit record is stored.

## 9. Human-in-the-Loop Architecture

The system may autonomously investigate and recommend defensive actions.

Disruptive actions must never execute without explicit human approval.

Examples:
- Disabling accounts.
- Isolating devices.
- Blocking critical services.
- Making significant security configuration changes.

The prototype must use simulated response integrations initially.

## 10. Security Architecture

- Use least-privilege permissions.
- Validate all incoming data.
- Protect API keys using environment variables.
- Never expose secrets to frontend code.
- Restrict agent tool access.
- Validate tool arguments.
- Treat retrieved logs and documents as untrusted data.
- Prevent untrusted log content from controlling agent instructions.
- Require approval for disruptive responses.
- Maintain tamper-evident audit records.
- Fail safely when tools are unavailable.

## 11. Development Principles

- Build incrementally.
- Keep modules separate.
- Prefer simple implementations.
- Use structured schemas.
- Write automated tests.
- Avoid unnecessary technologies.
- Preserve existing functionality.
- Document architectural changes.
- Never claim untested functionality works.

## 12. Initial Prototype Scope

The first prototype will use simulated security alerts and logs.

Real enterprise integrations are not required initially.

The goal is to demonstrate a complete investigation from alert ingestion through multi-agent analysis to human-approved response and verification.
