# 1. Customer & Problem Discovery

## Purpose
Understand the real workflow, users, decision-makers, constraints, data, and success metric before building anything. Discovery converts a vague customer request into a scoped, measurable outcome contract.

## Outcomes
- A validated problem statement grounded in observed workflow, not slideware
- Named users, decision-makers, and blockers with incentives mapped
- One prioritized first use case that is valuable, feasible, and measurable
- Explicit constraints (data, security, timeline, systems) recorded before design

## Detailed task breakdown
### Stakeholder interviews
Interview operators, managers, and executives separately; ask about past behavior, not opinions.

- **Inputs:** Org chart / sponsor intro; interview guide
- **Outputs:** Interview notes; pain quotes; decision map
- **Copilot support:** Draft guides, synthesize themes, cluster pains, flag contradictions
- **Human-owned decision:** Who to trust, what is political vs factual, follow-up probing

### Workflow observation
Sit with users doing the work; time steps, note workarounds, spreadsheets, and handoffs.

- **Inputs:** Access to users; current SOPs
- **Outputs:** Current-state process map; cycle-time baseline
- **Copilot support:** Turn notes into process map, calculate baseline metrics
- **Human-owned decision:** What to observe vs ask; handling sensitive work

### Use-case selection & sizing
Score candidate use cases on value, feasibility, data readiness, and risk; pick the smallest valuable slice.

- **Inputs:** Candidate list; data inventory
- **Outputs:** Ranked use-case table; first-slice recommendation
- **Copilot support:** Build scoring model, sensitivity analysis
- **Human-owned decision:** Final prioritization and saying no

### Constraint & data audit
Inventory systems, data sources, permissions, residency, and security review path.

- **Inputs:** System list; security contacts
- **Outputs:** Constraint register; data readiness verdict
- **Copilot support:** Checklist generation, gap analysis
- **Human-owned decision:** Accepting risk; escalating blockers

### Scoping & outcome contract
Agree scope in/out, success metric, acceptance criteria, timeline, and owners.

- **Inputs:** Discovery findings; sponsor
- **Outputs:** Signed outcome contract
- **Copilot support:** Draft contract, acceptance tests
- **Human-owned decision:** Commitments, dates, trade-offs

### Expectation & trust management
Set cadence, demo rhythm, escalation path, and what 'done' means.

- **Inputs:** Stakeholder map
- **Outputs:** Comms plan; RACI
- **Copilot support:** Draft updates, risk log
- **Human-owned decision:** Relationship calls, bad-news delivery

## Workflow across the lifecycle
Lifecycle: Discovery → Prototype → Validate → Ship → Iterate.

- **Discovery:** Lead domain: interviews, observation, sizing, contract.
- **Prototype:** Validate scope against prototype feedback; kill or pivot use case early.
- **Validate:** Check success metric is measurable with real data.
- **Ship:** Confirm acceptance criteria and sign-off owners.
- **Iterate:** Re-discover adjacent workflows for expansion.

## Artifacts
- Problem brief
- Stakeholder map
- Outcome contract
- Current-state process map
- Constraint register

## Copilot skills to build
- Interview synthesizer
- Stakeholder-map builder
- Use-case scorer
- Scope/contract drafter

## Anti-patterns
- Building what the sponsor asked for without observing users
- Scoping by feature list instead of outcome metric
- Interviewing only executives
- Ignoring data/security constraints until build
- No named decision-maker or acceptance owner

## Success metrics / evals
- Baseline cycle time / cost quantified
- % scope changes after contract (target: low, explicit)
- Stakeholder coverage: users + decision-makers interviewed
- Time from kickoff to signed outcome contract

## Templates
- [Problem Brief](templates/problem-brief.md) — Capture the validated problem, evidence, and baseline before design.
- [Stakeholder Map](templates/stakeholder-map.md) — Map decision-makers, users, blockers, and incentives.
- [Outcome Contract](templates/outcome-contract.md) — Agree scope, metric, acceptance, and owners — the FDE's contract of success.
