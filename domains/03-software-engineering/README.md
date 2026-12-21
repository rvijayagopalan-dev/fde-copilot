# 3. Software & Full-Stack Engineering

## Purpose
Build production-grade software in the customer's stack: APIs, front/back ends, data modeling, auth, tests, and code the customer's team can own after handover.

## Outcomes
- Working, tested software committed to customer repo/CI
- Code reviewable and maintainable by customer engineers
- Legacy code understood and safely extended
- No demo-only code paths in production

## Detailed task breakdown
### Legacy code comprehension
Explain modules, trace data flow, find extension points in undocumented code.

- **Inputs:** Repo access; domain contacts
- **Outputs:** Code map; extension plan
- **Copilot support:** Explain/summarize code, trace flows
- **Human-owned decision:** Where it is safe to change

### API & service build
Design/build REST/webhook APIs with auth, idempotency, retries, error contracts.

- **Inputs:** Architecture; API consumers
- **Outputs:** Services + OpenAPI spec
- **Copilot support:** Scaffolding, boilerplate, contract tests
- **Human-owned decision:** API semantics, versioning

### Front-end / UX build
Build usable UI for operators; handle loading, error, empty, permission states.

- **Inputs:** Workflow; design system
- **Outputs:** Working UI
- **Copilot support:** Component scaffolding, state handling
- **Human-owned decision:** UX decisions with users

### Data modeling & SQL
Schema, indexes, migrations, data quality checks.

- **Inputs:** Data sources; query patterns
- **Outputs:** Schema + migrations
- **Copilot support:** Migration drafting, query optimization suggestions
- **Human-owned decision:** Data semantics, retention

### Testing & code quality
Unit/integration/contract tests, lint, review discipline.

- **Inputs:** Acceptance criteria
- **Outputs:** Test suite; coverage report
- **Copilot support:** Test generation, edge cases
- **Human-owned decision:** What quality bar blocks merge

### Refactoring & tech-debt control
Keep prototype code from becoming production debt; mark throwaway explicitly.

- **Inputs:** Codebase; roadmap
- **Outputs:** Refactor plan; debt register
- **Copilot support:** Refactor suggestions, dead-code detection
- **Human-owned decision:** When to rewrite vs patch

## Workflow across the lifecycle
Lifecycle: Discovery → Prototype → Validate → Ship → Iterate.

- **Discovery:** Read legacy code; assess stack and repo health.
- **Prototype:** Smallest end-to-end slice, real repo, real CI.
- **Validate:** Contract/integration tests against real systems/data.
- **Ship:** Hardening, review, performance, accessibility.
- **Iterate:** Refactor, extend, pay down marked debt.

## Artifacts
- Working services/UI
- OpenAPI contracts
- Test suite
- Code map of legacy systems
- Debt register

## Copilot skills to build
- Integration scaffolder
- Legacy-code explainer
- Test generator
- PR reviewer assistant

## Anti-patterns
- Demo code merged without tests/auth/error handling
- Building outside customer repo/CI
- Ignoring customer's stack conventions
- No idempotency/retry on integrations
- Prototype shortcuts unmarked and forgotten

## Success metrics / evals
- PR cycle time; review findings
- Test coverage on critical paths
- Defect escape rate
- Customer engineers able to modify code unaided

## Templates
- [Technical Design Doc](templates/technical-design-doc.md) — Specify a feature/service before building it.
- [API Contract](templates/api-contract.md) — Define endpoint semantics consumers can rely on.
- [Code Review Checklist](templates/code-review-checklist.md) — Consistent review bar for FDE + customer engineers.
