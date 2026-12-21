# 7. Production Deployment & Operations

## Purpose
Get the system live in the customer's environment and keep it reliable: environments, CI/CD, rollout/rollback, observability, incident response, and handover.

## Outcomes
- Production deployment in customer cloud/accounts with rollback
- Observability: logs, traces, metrics, cost dashboards, alerts
- Runbooks customer team can execute without the FDE
- Adoption and reliability measured post-launch

## Detailed task breakdown
### Environment & release engineering
Dev/stage/prod parity, secrets, config, IaC in customer account.

- **Inputs:** Cloud access; architecture
- **Outputs:** Environments; IaC
- **Copilot support:** Pipeline/IaC scaffolding
- **Human-owned decision:** Access and change policy

### CI/CD & release process
Build, test, eval gate, deploy, feature flags, canary, rollback automation.

- **Inputs:** Repo; eval suite
- **Outputs:** Pipeline; release checklist
- **Copilot support:** Pipeline config, checklist drafting
- **Human-owned decision:** Release approval

### Observability build
Logging, tracing (incl. LLM traces), metrics, dashboards, alert thresholds.

- **Inputs:** SLOs
- **Outputs:** Dashboards; alerts
- **Copilot support:** Dashboard/alert scaffolding, log analysis
- **Human-owned decision:** Alert severity, on-call ownership

### Incident response readiness
Runbooks, escalation, postmortems, game days for AI-specific failures.

- **Inputs:** Failure modes
- **Outputs:** Runbooks; on-call rota
- **Copilot support:** Runbook drafting
- **Human-owned decision:** Incident command decisions

### Cost & performance operations
Token/infra cost monitoring, caching, model routing, latency optimization.

- **Inputs:** Usage data
- **Outputs:** Cost dashboard; optimizations
- **Copilot support:** Usage analysis, routing suggestions
- **Human-owned decision:** Budget trade-offs

### Handover & enablement
Train customer owners, transfer credentials/repos/docs, define support model.

- **Inputs:** Customer team
- **Outputs:** Handover pack; trained owners
- **Copilot support:** Training material drafting
- **Human-owned decision:** Readiness sign-off

## Workflow across the lifecycle
Lifecycle: Discovery → Prototype → Validate → Ship → Iterate.

- **Discovery:** Confirm cloud, accounts, change process.
- **Prototype:** Deploy slice to staging via pipeline, not laptop.
- **Validate:** Load, failure, rollback testing.
- **Ship:** Canary/rollout, monitoring, hypercare.
- **Iterate:** Optimize cost/latency; hand over operations.

## Artifacts
- CI/CD pipeline with eval gate
- Dashboards & alerts
- Runbooks
- Release/rollback checklist
- Handover pack

## Copilot skills to build
- Pipeline scaffolder
- Runbook drafter
- Log/trace analyzer
- Cost optimizer

## Anti-patterns
- Deploying from FDE laptop; no pipeline
- No rollback tested
- Alerts without runbooks/owners
- LLM traces/costs unmonitored
- Handover = a slide deck, no trained owner

## Success metrics / evals
- Deployment frequency; change failure rate
- MTTR; alert precision
- SLO attainment; cost per task
- Customer team incidents resolved unaided

## Templates
- [Release Checklist](templates/release-checklist.md) — Gate every production release.
- [Runbook](templates/runbook.md) — Step-by-step response for one failure mode.
- [Handover Pack](templates/handover-pack.md) — Transfer ownership to customer team.
