# 2. Solution Architecture & Technical Judgment

## Purpose
Decide how the system is structured inside the customer's reality: boundaries, integrations, model/platform choices, and cost/latency/security trade-offs that remain defensible under review.

## Outcomes
- Target architecture that fits customer cloud, identity, data, and governance
- Explicit trade-offs and rejected alternatives recorded as ADRs
- Build-vs-buy and model/platform choices justified by constraints
- Risk register with architecture-level mitigations

## Detailed task breakdown
### Current-state assessment
Map systems, data flows, identity, network, and pain points as-is.

- **Inputs:** Discovery outputs; system access
- **Outputs:** Current-state diagram; constraint list
- **Copilot support:** Diagram drafting, dependency extraction
- **Human-owned decision:** What is authoritative vs stale documentation

### Target architecture design
Design components, boundaries, data flow, and failure modes for the first slice and scale path.

- **Inputs:** Outcome contract; constraints
- **Outputs:** Target diagram; component specs
- **Copilot support:** Option generation, diagram variants
- **Human-owned decision:** Final structure and boundaries

### Build-vs-buy / platform selection
Compare model providers, vector stores, orchestration, and hosting in customer account vs vendor cloud.

- **Inputs:** Requirements; procurement rules
- **Outputs:** Decision matrix; recommendation
- **Copilot support:** Research, cost modelling
- **Human-owned decision:** Vendor commitment, lock-in acceptance

### Trade-off & ADR writing
Record decisions, alternatives, consequences; make judgment auditable.

- **Inputs:** Design options
- **Outputs:** ADRs
- **Copilot support:** Draft ADRs, consequence checklists
- **Human-owned decision:** Owning the decision

### Security & compliance architecture
Identity, permissions, data residency, audit, threat model for AI-specific risks (injection, leakage).

- **Inputs:** Security policies; data classification
- **Outputs:** Threat model; control mapping
- **Copilot support:** Checklist/control mapping drafts
- **Human-owned decision:** Compliance interpretation, risk acceptance

### Cost, latency & scale design
Model unit economics, latency budget, throughput, and degradation behavior.

- **Inputs:** Volume forecasts; SLOs
- **Outputs:** Cost/latency model; SLOs
- **Copilot support:** Scenario modelling
- **Human-owned decision:** Budget/SLO commitments

## Workflow across the lifecycle
Lifecycle: Discovery → Prototype → Validate → Ship → Iterate.

- **Discovery:** Assess current state and constraints.
- **Prototype:** Lightweight architecture for slice; mark throwaway vs durable.
- **Validate:** Test architecture assumptions (latency, permissions, data quality).
- **Ship:** Harden: HA, security controls, observability hooks.
- **Iterate:** Evolve boundaries as usage and scale grow.

## Artifacts
- Architecture diagram (current/target)
- ADR set
- Decision matrix
- Threat model
- Cost/latency model

## Copilot skills to build
- Architecture option generator
- ADR drafter
- Trade-off/cost modeller
- Threat-model assistant

## Anti-patterns
- Designing for the demo environment, not customer cloud/identity
- No rejected alternatives recorded
- Ignoring data residency/permissions until security review
- Over-architecting v1; no smallest slice
- Model choice by hype, not eval/cost/latency

## Success metrics / evals
- Architecture review pass rate / findings
- ADR coverage for major decisions
- Forecast vs actual cost & latency
- Rework due to architecture misses

## Templates
- [Architecture Decision Record (ADR)](templates/architecture-decision-record.md) — Record one decision, alternatives, and consequences.
- [Target Architecture](templates/target-architecture.md) — Describe components, flows, boundaries, and failure modes.
- [Trade-off Matrix](templates/tradeoff-matrix.md) — Compare options on cost, latency, quality, risk, lock-in.
