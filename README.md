PolicyPilot
Enterprise Expense Approval Automation Agent
PolicyPilot is an end-to-end expense workflow automation proof of concept that processes employee expense reports from submission to a final decision. It combines deterministic business rules, LLM-assisted judgment and human review, involving a manager when a case needs additional judgment. Workflow transitions, decisions and reasons are recorded for auditability.
Core design principle: Use rules for decisions that are clear and deterministic, an LLM when contextual judgment is genuinely useful, and a human reviewer when confidence is insufficient.

1. Business Problem
Organizations process employee expense claims at scale. Manual review can be slow, inconsistent across reviewers and difficult to audit. A rules-only system handles explicit policy checks but can struggle with ambiguous descriptions. Fully manual review, meanwhile, places unnecessary effort on routine claims.

PolicyPilot explores a balanced approach: automate straightforward decisions, use an LLM to assess ambiguous cases, and route uncertain cases to a manager.

Business objectives
- Reduce avoidable manual effort in routine expense reviews.
- Apply configured policy checks consistently.
- Support contextual assessment of ambiguous descriptions.
- Escalate uncertain decisions to a human reviewer.
- Maintain a traceable record of decisions and reasons.
2. What We Are Building
PolicyPilot takes an expense report from submission through validation, decision routing and final outcome.
Decision type	Approach	Rationale
Clear policy checks	Deterministic rules	Fast, predictable and testable
Ambiguous cases	LLM-assisted review	Adds contextual judgment where rules may be insufficient
Low-confidence or exceptional cases	Human review	Keeps accountable decision-making with a manager


The goal is not to use AI everywhere. It is to select the appropriate decision mechanism for each step.
3. Workflow and Decision Architecture
1. Submitted — Employee submits amount, category, description, date and receipt. Input is validated and recorded.
2. Deterministic checks — The rules engine evaluates required fields, amount thresholds and configured policy limits.
3. Auto-approved — A valid expense that satisfies applicable rules can be approved without involving the LLM.
4. Auto-rejected — An expense that violates a hard rule, such as a missing required receipt or exceeded hard ceiling, can be rejected by the rules engine.
5. AI review — Ambiguous cases are sent to the LLM. Structured, schema-constrained output contains a decision and confidence score.
6. Confidence-based routing — High-confidence decisions are applied according to configured policy; low-confidence cases are routed to a manager.
7. Human review — A manager reviews flagged cases and makes the final decision.
8. Audit logging — Workflow transitions, decisions and reasons are recorded across decision paths.
Workflow diagram
```mermaid
flowchart TD
    A[Employee submits expense] --> B[Validate input and record submission]
    B --> C{Deterministic policy checks}
    C -->|Within policy| D[Auto-approve]
    C -->|Hard-rule violation| E[Auto-reject]
    C -->|Ambiguous case| F[LLM review with structured output]
    F --> G{Confidence-based routing}
    G -->|High confidence| H[Apply configured AI decision]
    G -->|Low confidence| I[Manager review]
    I --> J[Manager final decision]
    D --> K[Record decision and reason]
    E --> K
    H --> K
    J --> K
```
4. Solution Design Principles
Deterministic first
Use explicit rules for required fields, thresholds and hard policy constraints. These checks are easier to test, explain and reproduce than asking an LLM to make every decision.
LLM where judgment adds value
Use the LLM for cases where expense context or description needs interpretation. Structured output allows the application to validate and process the response consistently.
Confidence-based escalation
Treat confidence as a routing signal, not proof that a decision is correct. Low-confidence cases go to a human reviewer rather than being forced through automation.
Auditability by design
Record decisions, reasons and state transitions so the workflow can be inspected. The design uses structured audit logging; immutable storage guarantees should only be claimed if append-only or tamper-resistant storage is configured.
Reliability and failure handling
Use validation, retries and controlled failure handling around model calls and workflow operations. A model or network failure should not silently become an approval.
5. Technology Stack
Layer	Technology
API layer	FastAPI (Python)
Data validation	Pydantic
Database	PostgreSQL, SQLAlchemy
LLM provider	Anthropic API (Claude), structured/schema-constrained output
Workflow logic	Custom state machine and deterministic rules engine
Testing	pytest
Containerization	Docker, docker-compose
CI/CD	GitHub Actions
Observability	Structured audit logging; OpenTelemetry planned
Development environment	VS Code, Python, Pylance, REST Client, SQLTools, Docker extensions


6. Core Capabilities Demonstrated
- Structured-output LLM integration with schema-constrained decisions and confidence scoring.
- Separation of deterministic and AI-assisted decision paths.
- Human-in-the-loop approval and escalation workflows.
- State-machine design for a business process.
- REST API design and testing.
- Relational data modelling for workflow and audit state.
- Reliability engineering, including retries, rollback and failure handling.
- Evaluation methodology for LLM decision quality.
- Containerized development and CI/CD.
7. Business Value
PolicyPilot is designed to demonstrate how a hybrid decision workflow can:
- Reduce routine review effort by resolving clear cases through deterministic checks.
- Handle ambiguity by using an LLM only when contextual assessment is needed.
- Keep people in control by escalating low-confidence or exceptional cases.
- Improve consistency by applying the same configured rules to comparable submissions.
- Support audit and review through recorded workflow states, decisions and reasons.
These are intended benefits of the design. Quantified operational impact should only be reported after measurement in a representative deployment or evaluation.
8. Why This Project Matters
Many AI prototypes use an LLM for every step simply because the technology is available. PolicyPilot demonstrates a more deliberate approach to enterprise AI solution design:
- Know when a deterministic rule is sufficient.
- Identify where an LLM can add genuine contextual value.
- Define when a human must remain responsible for the decision.
- Design for traceability, reliability and controlled failure.
This is the kind of problem decomposition required when translating a business process into a practical AI-enabled solution.
9. Scope and Limitations
PolicyPilot is a proof of concept for demonstrating workflow and decision architecture. Do not represent it as a deployed enterprise expense platform unless deployment and operational validation have been completed.
- Outcomes depend on the rules and configuration implemented in the project.
- LLM confidence is a routing signal and does not guarantee correctness.
- Human review remains necessary for low-confidence and exceptional cases.
- OpenTelemetry is planned, not an implemented capability.
- Production adoption would require organisation-specific policy configuration, security review, access controls, monitoring, operational testing and governance.
10. Getting Started
git clone <repository-url>
cd <repository-folder>
docker compose up --build
For local development, create and activate a Python virtual environment, install dependencies from the repository's dependency file, configure required environment variables, and start FastAPI using the run instructions in the project.
Before publishing, replace the repository placeholders with the actual clone URL, environment variable names, API-key setup, service ports and test commands. Never commit secrets or API keys.

Project Summary
PolicyPilot demonstrates a practical enterprise AI pattern: deterministic automation for clear policy decisions, LLM-assisted judgment for ambiguous cases, and human review when confidence is insufficient—all within a traceable workflow.
