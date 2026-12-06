
# SENTINEL - DATABASE SCHEMA

## 1. Database Overview

Sentinel uses PostgreSQL as its primary persistent database.

The database stores:

- Security alerts.
- Investigations.
- Investigation plans.
- Agent execution records.
- Collected evidence.
- Incident timelines.
- Affected entities.
- Risk assessments.
- Response recommendations.
- Human approval records.
- Response execution results.
- Investigation reports.
- Audit logs.
- User and role information.

## 2. Database Design Principles

- Use unique primary keys.
- Use foreign keys for relationships.
- Store timestamps in UTC.
- Use structured JSON fields only where flexibility is required.
- Validate data before insertion.
- Avoid storing unnecessary sensitive information.
- Restrict access based on user roles.
- Preserve historical investigation records.
- Use database transactions for important operations.

## 3. Main Database Tables

### 3.1 users

Stores authorised application users.

Fields:
- id: UUID, primary key.
- username: VARCHAR.
- email: VARCHAR.
- password_hash: VARCHAR.
- role_id: UUID, foreign key.
- is_active: BOOLEAN.
- created_at: TIMESTAMP.

Passwords must never be stored in plaintext.

### 3.2 roles

Stores application roles.

Fields:
- id: UUID, primary key.
- name: VARCHAR.
- description: TEXT.

Initial roles:
- Admin.
- Security Analyst.
- Viewer.

### 3.3 alerts

Stores incoming security alerts.

Fields:
- id: UUID, primary key.
- external_alert_id: VARCHAR, optional.
- title: VARCHAR.
- description: TEXT.
- source: VARCHAR.
- severity: VARCHAR.
- alert_type: VARCHAR.
- status: VARCHAR.
- raw_data: JSONB.
- created_at: TIMESTAMP.
- updated_at: TIMESTAMP.

### 3.4 investigations

Stores investigation records.

Fields:
- id: UUID, primary key.
- alert_id: UUID, foreign key.
- status: VARCHAR.
- investigation_plan: JSONB.
- current_stage: VARCHAR.
- severity: VARCHAR.
- confidence: FLOAT.
- started_at: TIMESTAMP.
- completed_at: TIMESTAMP.

### 3.5 agent_executions

Tracks individual agent activities.

Fields:
- id: UUID, primary key.
- investigation_id: UUID, foreign key.
- agent_name: VARCHAR.
- task_description: TEXT.
- status: VARCHAR.
- input_data: JSONB.
- output_data: JSONB.
- error_message: TEXT.
- started_at: TIMESTAMP.
- completed_at: TIMESTAMP.

### 3.6 evidence

Stores collected security evidence.

Fields:
- id: UUID, primary key.
- investigation_id: UUID, foreign key.
- source: VARCHAR.
- event_type: VARCHAR.
- description: TEXT.
- event_timestamp: TIMESTAMP.
- observed_at: TIMESTAMP.
- raw_data: JSONB.
- evidence_reference: VARCHAR.
- reliability: VARCHAR.

### 3.7 affected_entities

Stores potentially affected accounts, devices and services.

Fields:
- id: UUID, primary key.
- investigation_id: UUID, foreign key.
- entity_type: VARCHAR.
- entity_identifier: VARCHAR.
- impact_description: TEXT.
- confidence: FLOAT.

### 3.8 incident_timeline

Stores chronological incident events.

Fields:
- id: UUID, primary key.
- investigation_id: UUID, foreign key.
- evidence_id: UUID, foreign key.
- event_timestamp: TIMESTAMP.
- event_description: TEXT.
- event_category: VARCHAR.

### 3.9 risk_assessments

Stores risk evaluation results.

Fields:
- id: UUID, primary key.
- investigation_id: UUID, foreign key.
- severity: VARCHAR.
- confidence: FLOAT.
- impact: TEXT.
- reasoning: TEXT.
- assessment_data: JSONB.
- assessed_at: TIMESTAMP.

### 3.10 response_actions

Stores recommended and executed response actions.

Fields:
- id: UUID, primary key.
- investigation_id: UUID, foreign key.
- action_type: VARCHAR.
- description: TEXT.
- status: VARCHAR.
- requires_approval: BOOLEAN.
- created_at: TIMESTAMP.

### 3.11 approval_records

Stores human approval decisions.

Fields:
- id: UUID, primary key.
- response_action_id: UUID, foreign key.
- approved_by: UUID, foreign key to users.
- decision: VARCHAR.
- comments: TEXT.
- decided_at: TIMESTAMP.

### 3.12 response_executions

Stores response execution and verification information.

Fields:
- id: UUID, primary key.
- response_action_id: UUID, foreign key.
- execution_status: VARCHAR.
- execution_result: JSONB.
- verification_status: VARCHAR.
- verification_result: JSONB.
- executed_at: TIMESTAMP.
- verified_at: TIMESTAMP.

### 3.13 investigation_reports

Stores generated reports.

Fields:
- id: UUID, primary key.
- investigation_id: UUID, foreign key.
- report_content: JSONB.
- generated_at: TIMESTAMP.
- generated_by: VARCHAR.

### 3.14 audit_logs

Stores tamper-evident audit events.

Fields:
- id: UUID, primary key.
- actor_type: VARCHAR.
- actor_id: VARCHAR.
- action: VARCHAR.
- resource_type: VARCHAR.
- resource_id: VARCHAR.
- investigation_id: UUID, optional.
- details: JSONB.
- previous_hash: VARCHAR.
- event_hash: VARCHAR.
- created_at: TIMESTAMP.

Audit events must be append-only at the application level.

Hash chaining should be implemented to make unauthorised modifications detectable.

## 4. Important Relationships

- One alert can have multiple investigations.
- One investigation can have multiple agent executions.
- One investigation can have multiple evidence records.
- One investigation can have multiple affected entities.
- One investigation can have multiple timeline events.
- One investigation can have multiple risk assessments.
- One investigation can have multiple response actions.
- One response action can have approval records.
- One response action can have execution records.
- One investigation can have one or more reports.

## 5. Investigation State

LangGraph shared state and PostgreSQL serve different purposes.

LangGraph:
- Manages the active workflow.
- Holds current investigation context.
- Tracks pending tasks.
- Supports workflow checkpoints.

PostgreSQL:
- Stores persistent investigation records.
- Stores evidence and findings.
- Stores approval and response history.
- Stores reports and audit records.

LangGraph state must not be treated as a replacement for the permanent database.

## 6. Data Integrity

- Use UUIDs for internal identifiers.
- Use UTC timestamps.
- Validate foreign key relationships.
- Use database transactions.
- Prevent duplicate response execution.
- Preserve investigation history.
- Record changes to important security records.
- Avoid destructive deletion of audit history.

## 7. Implementation Strategy

Start with the essential tables:

1. alerts
2. investigations
3. agent_executions
4. evidence
5. response_actions
6. approval_records
7. response_executions
8. audit_logs

Add the remaining tables as their features are developed.

Do not implement the entire database schema in one step.
