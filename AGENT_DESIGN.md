
# SENTINEL - AGENT DESIGN DOCUMENT

## 1. Agent Architecture Principles

Sentinel uses specialised AI agents coordinated by a central LangGraph orchestrator.

Each agent must have:
- A clearly defined responsibility.
- Defined input and output schemas.
- Controlled tool access.
- Limited permissions.
- Error handling.
- Evidence-based reasoning.

Agents must not independently perform tasks outside their assigned responsibilities.

## 2. Orchestrator Agent

Role: Central investigation coordinator.

Input:
- Security alert.
- Investigation context.
- Shared investigation state.

Responsibilities:
- Validate investigation context.
- Create investigation plans.
- Delegate tasks.
- Coordinate agent execution.
- Track task completion.
- Detect missing evidence.
- Replan investigations.
- Handle failures.
- Determine when investigation is complete.

Output:
- Investigation plan.
- Task assignments.
- Updated investigation state.
- Investigation completion status.

Permissions:
- Access shared investigation state.
- Invoke authorised agent workflows.
- Cannot independently execute disruptive responses.

## 3. Alert Triage Agent

Responsibilities:
- Classify alert categories.
- Extract important indicators.
- Identify potentially affected entities.
- Determine initial priority.
- Suggest investigation requirements.

Tools:
- Alert parser.
- Alert database lookup.

Output:
- Alert category.
- Initial priority.
- Extracted indicators.
- Investigation recommendations.

## 4. Log Analysis Agent

Responsibilities:
- Search simulated endpoint logs.
- Search authentication logs.
- Search server and application logs.
- Identify suspicious event patterns.
- Return relevant evidence.

Tools:
- Search authentication logs.
- Search endpoint logs.
- Search application logs.

Output:
- Relevant events.
- Evidence references.
- Event timestamps.
- Observations.
- Confidence.

## 5. Identity Analysis Agent

Responsibilities:
- Analyse user login history.
- Examine unusual login locations.
- Identify unfamiliar devices.
- Check authentication failures.
- Identify potentially compromised accounts.

Tools:
- Search identity events.
- Retrieve simulated user information.
- Retrieve asset information.

Output:
- Identity findings.
- Related accounts.
- Suspicious login events.
- Evidence references.

## 6. Threat Intelligence Agent

Responsibilities:
- Search approved threat intelligence sources.
- Check relevant indicators.
- Identify known suspicious associations.
- Record intelligence sources.
- Explain uncertainty.

Tools:
- Approved public threat intelligence APIs.
- Local simulated intelligence dataset.

Output:
- Indicator matches.
- Source references.
- Intelligence confidence.
- Investigation observations.

## 7. Evidence Correlation Agent

Responsibilities:
- Combine findings from different agents.
- Connect related events.
- Identify suspicious patterns.
- Detect contradictions.
- Identify evidence gaps.

Tools:
- Shared investigation state.
- Evidence repository.

Output:
- Correlated findings.
- Event relationships.
- Missing evidence.
- Confidence assessment.

## 8. Timeline Agent

Responsibilities:
- Reconstruct chronological event sequences.
- Normalise timestamps.
- Group related events.
- Identify important incident milestones.

Tools:
- Evidence repository.
- Event timestamp processor.

Output:
- Ordered incident timeline.
- Event descriptions.
- Evidence references.

## 9. Risk Assessment Agent

Responsibilities:
- Assess incident severity.
- Evaluate potential impact.
- Evaluate evidence reliability.
- Determine confidence.
- Apply predefined security policies.

Severity levels:
- Critical
- High
- Medium
- Low
- Informational

Output:
- Severity.
- Confidence score.
- Risk explanation.
- Impact assessment.
- Recommended investigation priorities.

Severity must be based on evidence and predefined policy, not an unsupported LLM guess.

## 10. Response Agent

Responsibilities:
- Recommend defensive actions.
- Evaluate action suitability.
- Check permissions.
- Request human approval.
- Coordinate approved simulated actions.
- Verify response execution.

Possible actions:
- Notify security analyst.
- Create incident ticket.
- Request account verification.
- Recommend password reset.
- Propose account restriction.
- Propose device isolation.

Safety restrictions:
- Never execute disruptive actions independently.
- Never bypass approval.
- Never invent successful execution.
- Never perform unauthorised actions.

Output:
- Recommended actions.
- Required approval.
- Approval status.
- Execution result.
- Verification result.

## 11. Reporting Agent

Responsibilities:
- Generate investigation summaries.
- Include evidence references.
- Include incident timelines.
- Document severity and confidence.
- Include affected entities.
- Document response recommendations.
- Include response verification results.

Output:
- Structured incident report.
- Investigation summary.
- Recommendations.
- Evidence references.
- Audit references.

## 12. Shared Agent State

All agents must use a common structured investigation state managed by LangGraph.

Agents must not maintain conflicting versions of investigation data.

Important fields:
- investigation_id
- alert_id
- investigation_plan
- collected_evidence
- findings
- affected_entities
- timeline
- missing_evidence
- severity
- confidence
- recommendations
- approval_status
- response_status
- errors

## 13. Evidence Standards

Every important finding should identify:

- What was observed.
- Which source produced the evidence.
- Event timestamp.
- Evidence reference.
- Whether it is a confirmed observation or a hypothesis.
- Confidence level.
- Limitations.

Never present an AI-generated hypothesis as a confirmed fact.

## 14. Replanning Requirements

The orchestrator must support iterative investigations.

Example:

1. Identity Agent detects an unusual login.
2. Orchestrator requests endpoint evidence.
3. Log Analysis Agent finds a related endpoint event.
4. Evidence Correlation Agent identifies a relationship.
5. Orchestrator updates the investigation plan.
6. Additional evidence is collected.
7. Risk Assessment Agent reevaluates severity.

The workflow must stop when sufficient evidence is collected, a predefined investigation limit is reached, or required tools are unavailable.

## 15. Agent Evaluation

Each agent must be tested for:

- Correct task execution.
- Valid structured outputs.
- Evidence accuracy.
- Tool permission enforcement.
- Error handling.
- Appropriate uncertainty.
- Reliable state updates.
