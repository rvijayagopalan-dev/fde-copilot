# 6. Evaluation, Safety & Governance

## Purpose
Prove the system works safely on real data: golden datasets, eval harnesses, red-teaming, launch thresholds, and governance that survives customer scrutiny.

## Outcomes
- Eval suite tied to the outcome metric, run on every change
- Failure taxonomy with owners and fix loop
- Launch/no-launch thresholds agreed before results arrive
- Safety/compliance evidence auditable

## Detailed task breakdown
### Success & eval design
Define metrics (task success, groundedness, latency, cost, safety) and thresholds.

- **Inputs:** Outcome contract
- **Outputs:** Eval plan; launch criteria
- **Copilot support:** Metric drafting, rubric generation
- **Human-owned decision:** Thresholds and trade-offs

### Golden dataset creation
Curate real, representative, edge, and adversarial cases with expected behavior.

- **Inputs:** Real workflows/documents
- **Outputs:** Versioned golden set
- **Copilot support:** Case generation, labeling support
- **Human-owned decision:** Representativeness, label correctness

### Eval harness build
Automated scoring: deterministic checks, LLM-as-judge, human review workflow.

- **Inputs:** Golden set; system access
- **Outputs:** Harness; eval reports
- **Copilot support:** Harness scaffolding, judge prompts
- **Human-owned decision:** Judge validity, human calibration

### Red-teaming & safety testing
Injection, data leakage, permission bypass, harmful output, tool misuse.

- **Inputs:** Threat model
- **Outputs:** Red-team report; fixes
- **Copilot support:** Attack-case generation
- **Human-owned decision:** Risk acceptance

### Failure analysis loop
Cluster failures, root-cause (data/prompt/retrieval/tool/model), prioritize fixes.

- **Inputs:** Traces; eval results
- **Outputs:** Failure taxonomy; fix backlog
- **Copilot support:** Clustering, trace summarization
- **Human-owned decision:** Fix prioritization

### Governance & audit
Model/prompt versioning, approval workflow, audit logs, periodic re-eval.

- **Inputs:** Policy requirements
- **Outputs:** Governance process; audit trail
- **Copilot support:** Report drafting
- **Human-owned decision:** Accountability, sign-off

## Workflow across the lifecycle
Lifecycle: Discovery → Prototype → Validate → Ship → Iterate.

- **Discovery:** Define success metric and eval approach.
- **Prototype:** First golden set from real examples.
- **Validate:** Full eval + red-team; tune to thresholds.
- **Ship:** Launch gate against agreed criteria.
- **Iterate:** Regression evals on every change; drift monitoring.

## Artifacts
- Eval plan & launch criteria
- Golden dataset
- Eval harness & reports
- Red-team report
- Failure taxonomy

## Copilot skills to build
- Golden-case generator
- Judge/rubric builder
- Failure clusterer
- Red-team case generator

## Anti-patterns
- Evals on synthetic happy-path data only
- Thresholds set after seeing results
- LLM judge never calibrated against humans
- No adversarial/permission tests
- Eval suite not run in CI / on changes

## Success metrics / evals
- Golden-set pass rate trend
- Regression detection rate
- Red-team critical findings open
- Human-judge agreement rate

## Templates
- [Evaluation Plan](templates/eval-plan.md) — Define metrics, datasets, thresholds, and launch gate.
- [Golden Dataset Specification](templates/golden-dataset-spec.md) — Curate representative cases with expected behavior.
- [Red-Team Report](templates/red-team-report.md) — Record attacks, findings, severity, and fixes.
