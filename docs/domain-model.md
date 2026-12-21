# FDE Copilot — Domain Model

Version: v1 (industry-agnostic)

FDE Copilot is organized around nine core capability domains. The delivery lifecycle — Discovery → Prototype → Validate → Ship → Iterate — runs across all nine. Industry verticals (finance, healthcare, government, etc.) are a later specialization layer that plugs into these domains without changing the core.

## The nine core domains

### 1. Customer & Problem Discovery
Understand the real workflow, users, decision-makers, constraints, data, and success metric.
- Tasks: stakeholder interviews, workflow observation, use-case selection, opportunity sizing, scoping
- Artifacts: problem brief, process map, success criteria, outcome contract
- Copilot leverage: interview synthesis, stakeholder maps, discovery questions, scope drafting
- Human-owned: trust, prioritization, expectation management

### 2. Solution Architecture & Technical Judgment
Decide how the system should be structured inside the customer's reality.
- Tasks: current-state/target architecture, build-vs-buy, model/platform selection, cost/latency/security trade-offs
- Artifacts: architecture diagram, decision memo (ADR), risk register, integration map
- Copilot leverage: option generation, trade-off tables, diagram drafting, review checklists
- Human-owned: final architecture and risk decisions

### 3. Software & Full-Stack Engineering
Build production-grade software, not just demos.
- Tasks: APIs, front ends, back ends, SQL/data modeling, auth, testing, code review
- Artifacts: working services/apps, tests, pull requests, reference implementations
- Copilot leverage: scaffolding, code completion, test generation, legacy-code explanation
- Human-owned: code quality, correctness, maintainability

### 4. AI & Agentic Systems Engineering
Design the AI behavior itself.
- Tasks: LLM APIs, prompt/context engineering, structured outputs, tool calling, MCP servers, sub-agents/agent skills, RAG, memory, human-in-the-loop design
- Artifacts: agents, MCP servers, prompt libraries, RAG pipelines, agent skills
- Copilot leverage: pipeline boilerplate, tool schemas, prompt drafting, agent scaffolding
- Human-owned: retrieval strategy, guardrails, when not to use an agent

### 5. Data & Enterprise Integration
Connect the solution to the customer's actual systems and data.
- Tasks: data pipelines, schema mapping, CRM/ERP/warehouse integration, SSO/permissions, networking, data residency, legacy wiring
- Artifacts: connectors, data contracts, transformation layers, auth wrappers
- Copilot leverage: integration scaffolding, connector boilerplate, data-validation scripts
- Human-owned: data access decisions, permission boundaries, security review

### 6. Evaluation, Safety & Governance
Prove it works, safely, on real data.
- Tasks: golden datasets, eval harnesses, LLM-as-judge + human review, red-teaming, injection/leakage checks, cost/latency/accuracy thresholds
- Artifacts: eval report, failure taxonomy, risk register, security sign-off, launch criteria
- Copilot leverage: test-case generation, failure clustering, eval scaffolding
- Human-owned: acceptance thresholds, compliance logic, go/no-go

### 7. Production Deployment & Operations
Get it live and keep it reliable.
- Tasks: environments, CI/CD, rollout/rollback, feature flags, observability, incident response, handover
- Artifacts: deployment pipeline, dashboards/alerts, runbooks, rollback plan
- Copilot leverage: CI/CD config, deployment scripts, runbook drafting, log analysis
- Human-owned: production acceptance, incident decisions, service ownership

### 8. Delivery, Adoption & Stakeholder Leadership
Own the outcome with people, not just the system.
- Tasks: delivery leadership, milestones/risks, executive communication, mixed-audience demos, training, adoption measurement
- Artifacts: delivery plan, status updates, demo scripts, training material, adoption metrics
- Copilot leverage: audience-specific demo flows, status/one-pager drafting, stakeholder summaries
- Human-owned: alignment, negotiation, customer-facing communication

### 9. Product Feedback & Knowledge Reuse
Turn one engagement into reusable advantage.
- Tasks: codify patterns into playbooks/tools/building blocks, feed product/model roadmap, reusable code and prompt libraries
- Artifacts: playbooks, accelerators, case studies, product feedback memos
- Copilot leverage: pattern extraction, playbook drafting, case-study generation
- Human-owned: deciding what generalizes vs. what was client-specific

## Delivery lifecycle

Discovery → Prototype → Validate → Ship → Iterate

The lifecycle is the workflow; the nine domains are the capabilities exercised at each stage. Prototype and Validate are typically the highest-leverage stages for AI assistance.

## Industry layer (post-v1)

v1 is industry-agnostic. Vertical packs (e.g. financial services, healthcare, government) will later add industry workflows, regulation, data-sensitivity rules, and success metrics on top of the same nine domains.

## Repository structure

domains/<domain>/ — tasks, artifacts, templates, evals, and copilot skills per domain (to be scaffolded).
