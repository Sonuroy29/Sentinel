# 🛡️ Sentinel
### Agentic AI SOC Analyst for Autonomous Cybersecurity Investigation and Response

<p align="center">
  <strong>An intelligent multi-agent cybersecurity system that investigates security alerts, correlates evidence, assesses threats, and coordinates human-approved defensive responses.</strong>
</p>

---

## 📌 Overview

**Sentinel** is an Agentic AI-powered Security Operations Centre (SOC) investigation system designed to automate and simplify cybersecurity incident investigations.

Modern Security Operations Centres receive thousands of alerts from endpoint security systems, identity providers, cloud platforms, network monitors, and application logs. Investigating these alerts manually requires significant time and coordination.

Traditional security dashboards and alert-classification systems can identify suspicious activities, but they often lack the ability to conduct complete, iterative investigations.

Sentinel addresses this challenge using multiple specialised AI agents that collaborate to investigate security alerts, collect evidence, identify suspicious patterns, reconstruct incident timelines, evaluate risks, and recommend appropriate defensive responses.

Unlike a conventional AI chatbot, Sentinel is designed to perform multi-step investigations using authorised tools, shared investigation state, and dynamic agent orchestration.

## 🎯 Project Objectives

- Automate security alert investigation.
- Coordinate multiple specialised AI agents.
- Collect evidence from authorised security data sources.
- Analyse identity, endpoint, network, and application events.
- Correlate related security events.
- Reconstruct chronological incident timelines.
- Identify potentially affected accounts and devices.
- Assess incident severity and confidence.
- Identify missing evidence and dynamically request additional information.
- Recommend proportionate defensive actions.
- Implement human approval for disruptive responses.
- Verify whether approved response actions succeeded.
- Generate comprehensive incident investigation reports.
- Maintain tamper-evident audit records.

## 🤖 Multi-Agent Architecture

Sentinel uses a central Orchestrator Agent powered by LangGraph to coordinate specialised agents.

### Specialised AI Agents

| Agent | Responsibility |
|---|---|
| Orchestrator Agent | Coordinates investigations, delegates tasks, manages shared state, and dynamically replans workflows. |
| Alert Triage Agent | Analyses incoming alerts and determines investigation priorities. |
| Log Analysis Agent | Examines endpoint, server, network, and application logs. |
| Identity Analysis Agent | Investigates suspicious login activity and account behaviour. |
| Threat Intelligence Agent | Checks authorised threat intelligence sources. |
| Evidence Correlation Agent | Connects findings and identifies suspicious patterns. |
| Timeline Agent | Reconstructs incidents chronologically. |
| Risk Assessment Agent | Evaluates severity, impact, and confidence. |
| Response Agent | Recommends defensive actions and coordinates human approval. |
| Reporting Agent | Generates comprehensive incident investigation reports. |

## ⚙️ How Sentinel Works

The intended investigation workflow:

1. **Alert Ingestion:** Receives security alerts from authorised monitoring sources or simulated datasets.
2. **Alert Triage:** Analyses alert characteristics and determines investigation priorities.
3. **Investigation Planning:** The Orchestrator creates an investigation plan and delegates tasks.
4. **Evidence Collection:** Specialised agents query authorised security data sources.
5. **Evidence Correlation:** Findings from multiple sources are connected and validated.
6. **Dynamic Investigation:** Missing evidence is identified and additional investigation tasks are created when necessary.
7. **Timeline Reconstruction:** Related events are organised chronologically.
8. **Risk Assessment:** Incident severity, potential impact, and confidence are evaluated.
9. **Response Recommendation:** Appropriate defensive actions are proposed.
10. **Human Approval:** Disruptive actions require explicit authorisation.
11. **Response Verification:** Approved actions are executed through authorised integrations and their outcomes are checked.
12. **Incident Reporting:** A final investigation report and audit record are generated.

## 🧠 Agentic AI Capabilities

Sentinel aims to demonstrate genuine Agentic AI capabilities rather than simple alert classification or chatbot-based analysis.

Key capabilities include:

- Autonomous investigation planning.
- Multi-agent collaboration.
- Agent-to-agent task delegation.
- Function calling and tool integration.
- Shared investigation state.
- Iterative evidence gathering.
- Dynamic investigation replanning.
- Missing-evidence identification.
- Evidence-based reasoning.
- Confidence-aware findings.
- Human-in-the-loop response approval.
- Response execution verification.
- Tamper-evident audit trails.

## 🏗️ Technology Stack

The initial architecture uses the following technologies:

| Component | Technology |
|---|---|
| Frontend | React |
| Frontend Build Tool | Vite |
| Styling | Tailwind CSS |
| Backend | Python |
| Backend Framework | FastAPI |
| AI Model | OpenAI GPT API |
| Agent Orchestration | LangGraph |
| AI Integration | OpenAI Python SDK |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Database Migrations | Alembic |
| Knowledge Retrieval | RAG |
| Vector Database | ChromaDB (planned) |
| Data Validation | Pydantic |
| Visualisation | Recharts |
| Testing | Pytest |
| Agent Monitoring | LangSmith (planned) |
| Version Control | Git and GitHub |

Technologies will be introduced incrementally according to development requirements.

## 🔍 Security Data Sources

The initial prototype will use simulated and authorised security datasets.

Planned data sources include:

- Authentication and identity logs.
- Endpoint security events.
- Server and application logs.
- Network activity records.
- Cloud audit events.
- Asset inventories.
- Approved public threat intelligence feeds.

These sources will allow Sentinel to demonstrate evidence collection and correlation without requiring access to production enterprise infrastructure.

## 🔐 Security and Safety

Sentinel follows a defensive, permission-bound architecture.

Important security principles:

- Least-privilege tool access.
- Role-based access control.
- Secure API key management.
- Input validation.
- Evidence provenance and traceability.
- Separation of observed facts and AI-generated hypotheses.
- Human approval for disruptive actions.
- Tamper-evident audit records.
- Safe failure when tools or services are unavailable.

**Sentinel will never independently execute disruptive security actions without appropriate human approval.**

All initial response integrations will be simulated.

## 📊 Expected Dashboard

The planned SOC dashboard will provide:

- Security alert overview.
- Active investigation monitoring.
- AI agent execution status.
- Evidence collection and correlation.
- Incident timeline visualisation.
- Severity and risk assessment.
- Affected accounts and devices.
- Human approval interface.
- Response verification status.
- Investigation reports.
- Audit activity.

## 📁 Project Structure

```text
Sentinel/
│
├── backend/
│   ├── agents/
│   ├── orchestrator/
│   ├── tools/
│   ├── api/
│   ├── models/
│   └── main.py
│
├── frontend/
│
├── data/
│   ├── alerts/
│   └── sample_logs/
│
├── reports/
│
├── tests/
│
├── ARCHITECTURE.md
├── AGENT_DESIGN.md
├── API_SPECIFICATION.md
├── DATABASE_SCHEMA.md
├── DEVELOPMENT_STATUS.md
├── DECISIONS.md
│
├── .env
├── .gitignore
├── README.md
└── requirements.txt
```

The folder structure will evolve as development progresses.

## 🚀 Development Roadmap

Sentinel is being developed incrementally.

| Phase | Development Stage |
|---|---|
| 01 | Requirements and System Architecture |
| 02 | Project Setup and Environment Configuration |
| 03 | Backend API Development |
| 04 | Security Alert Ingestion |
| 05 | Specialised AI Agent Development |
| 06 | Agent Orchestration and Investigation Planning |
| 07 | Evidence Collection and Correlation |
| 08 | Incident Timeline and Risk Assessment |
| 09 | Human Approval and Defensive Response |
| 10 | Response Verification and Audit Logging |
| 11 | SOC Dashboard Development |
| 12 | End-to-End Integration and Testing |
| 13 | Final Demonstration and Documentation |

## 🧪 Testing Strategy

The project will use simulated security incidents to evaluate:

- Alert ingestion accuracy.
- Agent task execution.
- Investigation planning.
- Evidence collection reliability.
- Evidence correlation quality.
- Timeline reconstruction.
- Risk assessment consistency.
- Dynamic investigation replanning.
- Tool permission enforcement.
- Human approval enforcement.
- Response verification.
- Audit record integrity.

Automated testing will be implemented using Pytest.

## 🛠️ Installation and Setup

The project is currently under active development.

The complete installation instructions, environment configuration, and execution commands will be added as the backend and frontend implementations become available.

Initial development environment:

- Windows 11
- Python
- Node.js
- Visual Studio Code
- Git

## 📈 Project Status

**Current Status: Initial Development**

The project architecture, technology stack, specialised agent responsibilities, and initial technical documentation have been established.

Implementation is being carried out incrementally, starting with the development environment and backend foundation.

Features described in this README represent the intended system capabilities and roadmap; they should not be interpreted as already implemented.

## 👨‍💻 Development Team

| Role | Responsibility |
|---|---|
| Project Owner - Team Strix | Project direction, development, and final decisions |
| Primary Developer – Claude | Code implementation, debugging, and testing |
| Project Architect – ChatGPT | System architecture, technical guidance, and implementation review |

## 🔮 Future Enhancements

Potential future improvements include:

- Integration with authorised SIEM platforms.
- Endpoint detection and response integrations.
- Cloud security monitoring integrations.
- Advanced threat intelligence enrichment.
- More sophisticated evidence correlation.
- Advanced agent observability.
- Persistent investigation memory.
- Advanced SOC analytics and reporting.

## ⚖️ Disclaimer

Sentinel is developed for educational, research, and defensive cybersecurity purposes.

The initial prototype uses simulated security data and simulated response integrations.

Any future integrations must operate with explicit authorisation, least-privilege permissions, and appropriate human oversight.

Unauthorised access, exploitation, persistence, evasion, and offensive cyber operations are outside the scope of this project.

---

**Sentinel – Turning Security Alerts into Intelligent Investigations.** 🛡️
