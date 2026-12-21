# 5. Data & Enterprise Integration

## Purpose
Connect the solution to the customer's actual systems and data — CRM/ERP/warehouse, identity/SSO, legacy databases — respecting permissions, residency, and security review.

## Outcomes
- Integrations working against real systems, not mocks, in production
- Data contracts and lineage documented
- Identity/permissions enforced end to end
- Security review passed without late surprises

## Detailed task breakdown
### System & data inventory
Catalog sources, owners, schemas, quality, refresh, classification.

- **Inputs:** Customer IT/data teams
- **Outputs:** Inventory; data readiness score
- **Copilot support:** Catalog drafting, schema summarization
- **Human-owned decision:** Trust in data quality claims

### Connector / API integration
Build connectors, transforms, auth wrappers for SAP/Salesforce/Okta/legacy SQL etc.

- **Inputs:** API docs; credentials process
- **Outputs:** Connectors; integration tests
- **Copilot support:** Scaffolding, transform code
- **Human-owned decision:** Error/retry semantics with system owners

### Identity & SSO integration
SAML/OIDC, SCIM, role mapping, permission propagation to AI retrieval/tools.

- **Inputs:** IdP config; role model
- **Outputs:** SSO working; permission tests
- **Copilot support:** Config checklists, test scripts
- **Human-owned decision:** Role/permission design

### Data pipeline & quality
Ingestion, cleaning, dedup, validation, lineage, freshness SLAs.

- **Inputs:** Source data
- **Outputs:** Pipelines; quality report
- **Copilot support:** Validation scripts, anomaly checks
- **Human-owned decision:** Acceptable data quality bar

### Security review & compliance evidence
Prepare data-flow diagrams, controls, pen-test/audit evidence for customer review.

- **Inputs:** Security questionnaire
- **Outputs:** Evidence pack; sign-off
- **Copilot support:** Evidence drafting, control mapping
- **Human-owned decision:** Risk acceptance, exceptions

### Legacy migration / coexistence
Strangler patterns, dual-run, cutover and rollback with legacy systems.

- **Inputs:** Legacy constraints
- **Outputs:** Migration plan
- **Copilot support:** Plan drafting, reconciliation scripts
- **Human-owned decision:** Cutover go/no-go

## Workflow across the lifecycle
Lifecycle: Discovery → Prototype → Validate → Ship → Iterate.

- **Discovery:** Inventory systems/data; start security review early.
- **Prototype:** Connect to real (sandbox) system, real auth shape.
- **Validate:** Permission, data-quality, and volume testing.
- **Ship:** Production credentials, monitoring, reconciliation.
- **Iterate:** Add systems; improve freshness/quality.

## Artifacts
- Connectors & transforms
- Data contracts
- SSO/permission test evidence
- Data quality report
- Security evidence pack

## Copilot skills to build
- Connector scaffolder
- Schema mapper
- Permission test generator
- Security-evidence drafter

## Anti-patterns
- Mock integrations until the week before launch
- Permissions checked in UI but not retrieval/tools
- No data owner or freshness SLA
- Security review started at ship stage
- PII flowing to model/logs unclassified

## Success metrics / evals
- Integration test pass rate vs real systems
- Data freshness vs SLA
- Permission test coverage
- Security review cycle time/findings

## Templates
- [Integration Specification](templates/integration-spec.md) — Specify one system integration end to end.
- [Data Contract](templates/data-contract.md) — Agree schema, quality, freshness, and ownership of a dataset.
- [Security Review Pack](templates/security-review-pack.md) — Evidence for customer security/compliance review.
