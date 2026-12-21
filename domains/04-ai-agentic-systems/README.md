# 4. AI & Agentic Systems Engineering

## Purpose
Design AI behavior: LLM integration, context/prompt engineering, RAG, tool use, MCP servers, sub-agents and skills, memory, and human-in-the-loop controls — with explicit failure boundaries.

## Outcomes
- AI system whose behavior is specified, bounded, and evaluable
- Retrieval grounded in customer documents with citations
- Tools/agents with least-privilege permissions and approval gates
- Cost/latency per task known and controlled

## Detailed task breakdown
### Use-case & autonomy design
Decide workflow vs agent, autonomy level, human approval points.

- **Inputs:** Outcome contract; risk appetite
- **Outputs:** Autonomy design; HITL map
- **Copilot support:** Pattern options, risk checklist
- **Human-owned decision:** How much autonomy is acceptable

### Prompt & context engineering
System prompts, context assembly, structured outputs, few-shot, versioning.

- **Inputs:** Task spec; examples
- **Outputs:** Versioned prompts; output schemas
- **Copilot support:** Prompt drafting, variant generation
- **Human-owned decision:** Tone, policy, refusal behavior

### RAG pipeline build
Chunking, embeddings, indexing, retrieval, re-ranking, citation, freshness.

- **Inputs:** Document corpus; permissions
- **Outputs:** RAG pipeline; retrieval metrics
- **Copilot support:** Pipeline boilerplate, chunking experiments
- **Human-owned decision:** Retrieval strategy for data shape

### Tool / MCP server build
Expose customer systems as safe tools: schemas, auth, rate limits, audit.

- **Inputs:** APIs; permission model
- **Outputs:** MCP servers / tool definitions
- **Copilot support:** Schema scaffolding, wrapper code
- **Human-owned decision:** Tool permissions, destructive-action gates

### Agent orchestration
Single vs multi-agent, planning, memory, sub-agents/skills, stopping conditions.

- **Inputs:** Workflow complexity
- **Outputs:** Agent design; skill definitions
- **Copilot support:** Scaffolding, trace analysis
- **Human-owned decision:** Architecture of agency; failure handling

### Guardrails & fallback design
Input/output filters, PII handling, escalation to human, degraded mode.

- **Inputs:** Risk register; policy
- **Outputs:** Guardrail spec; fallback flows
- **Copilot support:** Test-case generation
- **Human-owned decision:** Policy interpretation

## Workflow across the lifecycle
Lifecycle: Discovery → Prototype → Validate → Ship → Iterate.

- **Discovery:** Assess AI fit; collect example tasks/documents.
- **Prototype:** Prompt/RAG/agent slice on real examples.
- **Validate:** Eval-driven tuning of retrieval, prompts, tools.
- **Ship:** Guardrails, rate/cost limits, audit logging.
- **Iterate:** Improve from traces and failure analysis.

## Artifacts
- Versioned prompts & schemas
- RAG pipeline
- MCP servers / tools
- Agent/skill definitions
- Guardrail spec

## Copilot skills to build
- RAG scaffolder
- Prompt variant generator
- Tool-schema builder
- Trace/failure analyzer

## Anti-patterns
- Agent where a deterministic workflow suffices
- RAG without permission-aware retrieval
- Tools with broad/destructive permissions, no approval
- Prompts unversioned, tuned by anecdote
- No fallback when model/tool fails

## Success metrics / evals
- Task success rate on golden set
- Groundedness / citation accuracy
- Cost & latency per successful task
- Human escalation rate and precision

## Templates
- [Agent Design Spec](templates/agent-design-spec.md) — Specify agent goal, tools, autonomy, and failure boundaries.
- [RAG Design](templates/rag-design.md) — Design retrieval for a specific corpus and permission model.
- [Prompt Specification](templates/prompt-spec.md) — Version and evaluate a prompt like code.
