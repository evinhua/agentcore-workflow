---
status: draft
last_updated: 2026-04-25
owners: platform-team
---

# Mission

## Project Name

AgentCore Workflow — an automated agentic workflow platform built on Amazon Bedrock AgentCore.

## Problem Statement

Teams building on Bedrock AgentCore today assemble agents, tools, and orchestration from a patchwork of Console clicks, ad-hoc scripts, and half-finished internal tooling. There is no opinionated, multitenant control plane that takes an agent from idea to production with the same rigor expected of modern software: versioning, testing before deploy, typed wiring between steps, per-step error semantics, and end-to-end observability.

The concrete gaps we target:

- No way to manage agents and tools across tenants with a professional UI.
- No "test before deploy" gate — agents get wired into pipelines untested.
- No typed, inspectable variable flow between steps.
- No step-through debugging for multi-node workflows.
- No structured observation matrix for execution state, cost, and trace.

## Vision

A full-stack, AgentCore-native platform that is:

1. **Tenant-secure by default** — every read, write, and invocation is scoped to a tenant, enforced in IAM and data access, and auditable.
2. **Test-before-deploy** — agents have a lifecycle gate (`draft → testing → published → archived`) and cannot be composed into a workflow until validated in the sandbox.
3. **Streaming-native** — tool calls, LLM tokens, and step transitions stream to the UI live; polling is a fallback, not the design.
4. **Deterministic replay** — a workflow run can be replayed with the same inputs, pinned agent versions, and seeded randomness to reproduce a trace for debugging and audits.
5. **Composable** — agents, tools, and workflows are modular units with typed interfaces; published workflows can themselves be exposed as tools.
6. **Spec-first and IaC-only** — every feature begins as a spec with acceptance criteria; every AWS resource is CDK-managed with no console drift.

## Why this, not X?

| Alternative | What we offer instead |
|---|---|
| Bare Bedrock AgentCore + SDK | A multitenant UI, lifecycle gates, typed variables, debugging, and observability layered on top. |
| Step Functions + hand-rolled agent glue | Purpose-built for agentic workflows: agent-aware nodes, token/cost tracking, tool-call tracing, streaming UI. |
| Dify / Langflow / n8n | AgentCore-native, AWS-only, tenant-isolated from day one; runs in the customer account with customer-owned KMS keys. |
| Bedrock Studio | Full DAG orchestration with 10 node types, per-node error strategies, and workflow-as-tool composition. |

## Pillars (6)

1. **Agent Lifecycle & Testing** — multitenant agent registry with a strict lifecycle, guided deployment wizard, and an interactive sandbox with tool-call inspector, token counter, and test history. Agents cannot be used in workflows until `published`.
2. **Tool Catalog** — built-in tools plus tenant-owned custom tools authored via UI (`@tool` decorator), imported from GitLab catalogs, imported from OpenAPI schemas, or derived from published workflows (workflow-as-tool with call-depth protection).
3. **Typed Workflow Graphs** — DAG workflows with a node type registry (10 core types: Start, End, Agent, LLM, Code, IF/ELSE, HTTP Request, Template, Iteration, Variable Assigner), a typed variable pool with `sys.*` / `env.*` / `conversation.*` / `<node_id>.*` namespaces, and a variable reference picker that only surfaces upstream variables.
4. **Versioning & Debug** — mutable draft + immutable published versions with hash-based conflict detection, version restore, and single-node test execution with a draft variable store that enables step-through debugging across nodes.
5. **Error Semantics & Execution Control** — per-node error strategy (`fail_workflow` | `fail_branch` | `default_value`), retry with exponential backoff, execution limits (max steps, max time), and a structured execution event stream.
6. **Observability & Cost** — observation matrix with per-step status, duration, tokens, and cost; execution tracing timeline with nested tool traces; variable inspect panel; per-tenant cost dashboard separating test vs production inference.

## Non-Goals

- Not a general-purpose workflow engine. Step Functions / Airflow / Temporal remain the right tool for non-agentic orchestration.
- Not a model training, fine-tuning, or evaluation harness (no A/B eval, no golden-dataset scoring).
- Not a RAG pipeline builder (knowledge base ingestion/sync is out of scope; consuming an existing Bedrock Knowledge Base is in scope as a future node type).
- Not a multi-cloud solution — AWS-only.
- Not a general cron scheduler — workflow triggers are API, webhook, and EventBridge events; no first-class cron UI in the initial release.
- Not a conversational memory platform — `conversation.*` variables are scoped to a single workflow's chat session, not a cross-product memory service.

## Personas

### Priya — Platform Engineer
Owns the internal AI platform. Cares about tenant isolation, IAM boundaries, CloudWatch alarms, and `cdk deploy` reproducibility. Measures success by "time to onboard a new tenant" and "number of incidents per quarter".

**Journey:** deploys the stack, configures Cognito pool, onboards three pilot tenants, sets per-tenant token limits, wires CloudWatch alarms to PagerDuty.

### Devon — Agent Developer
Builds and tests agents for a specific business domain. Lives in the deployment wizard, sandbox, and tool catalog. Measures success by "agent quality" (low hallucination, correct tool calls) and "time from idea to published agent".

**Journey:** opens the wizard, picks a model, drafts a system prompt, composes two built-in tools and one custom tool, runs 8 sandbox tests, iterates on the prompt, marks the agent `published`.

### Morgan — Workflow Author
Composes published agents into multi-step pipelines. Lives in the DAG editor, single-node debugger, and observation matrix. Measures success by "workflow reliability" and "time to debug a failing run".

**Journey:** drags Start → Agent A → IF/ELSE → (Agent B || Code) → End onto the canvas, single-node-tests each node with real inputs, publishes v1, triggers a run, inspects the observation matrix.

### Sam — Team Lead
Reviews cost, quality, and utilization. Lives in the observation matrix, cost dashboard, and version history. Measures success by "cost per workflow run" and "percentage of workflow runs succeeding end-to-end".

**Journey:** opens the cost dashboard at end of month, reviews test vs production split, identifies a noisy agent burning tokens, requests a prompt revision.

## Success Criteria (measurable)

Product outcomes:

- A new tenant can publish their first workflow in under 30 minutes starting from a fresh account.
- p95 latency for a single-node debug run of an LLM node is under 3 seconds.
- p95 end-to-end latency for a 5-node workflow is under 30 seconds (excluding external HTTP calls and agent LLM time).
- Token usage and cost are attributable to (tenant, agent, workflow_run, test_session) with 100% coverage — no un-attributed invocations.

Reliability & security:

- Zero cross-tenant data access in a 10,000-run mixed-tenant soak test.
- Workflow state is durable: a region-wide Lambda outage does not lose any in-flight workflow run (state recovers from DynamoDB on resume).
- 99.9% monthly availability for the control-plane API.
- Every destructive operation is logged to an append-only audit log with actor, tenant, resource, and prior/new state.

Operational:

- `cdk deploy` from a clean account produces a fully functional environment with no manual steps.
- System sustains 10 concurrent workflow runs per tenant with p95 step dispatch latency under 2 seconds.
- Mean time to detect a failing workflow trend (> 5% failure rate over 10 min window) is under 5 minutes.

## Non-Functional Requirements

| Category | Requirement |
|---|---|
| Availability | 99.9% monthly for the control-plane API |
| Durability | Workflow state RPO = 0 (synchronous DynamoDB writes); RTO ≤ 10 min on region failover (future) |
| Latency | p95 API < 500 ms; p95 step dispatch < 2 s; p95 sandbox first-token < 1.5 s |
| Throughput | 10 concurrent workflow runs per tenant; 100 agent invocations per second platform-wide at launch |
| Data retention | `workflow_observations` 90 days, `test_sessions` 30 days, `token_usage` 400 days (for billing reconciliation), `audit_log` 7 years |
| Encryption | All data at rest encrypted with tenant-scoped KMS CMKs; all data in transit over TLS 1.2+ |
| Isolation | Tenant isolation enforced at IAM condition-key level in addition to application-layer checks |
| Auditability | All control-plane mutations recorded to append-only audit log with actor identity |
| Compliance posture | Design compatible with SOC 2 and ISO 27001 controls (formal certification out of scope) |

## Key Principles

- **Tenant-secure by default** — isolation is enforced in IAM, not just code.
- **Test before deploy** — the lifecycle gate is a hard rule, not a warning.
- **Observable by default** — every Lambda emits structured logs, metrics, and traces; every state change produces an event.
- **Streaming-native** — chat, tool calls, and execution updates are push, not poll.
- **Deterministic replay** — runs are reproducible given the same inputs and pinned versions.
- **Composable** — small, typed units with clear interfaces beat large, bespoke handlers.
- **Spec-driven** — no code without an accepted spec and tests derived from acceptance criteria.
- **Infrastructure as code** — every resource via CDK; no console clicks in any environment.

## References

- Blueprint: [`agentcore-samples/05-blueprints/multitenant-agentic-platform`](../../agentcore-samples/05-blueprints/multitenant-agentic-platform) — architectural parent of this project; confirm the exact commit hash when adopting the pattern.
- Related specs: [`tech-stack.md`](./tech-stack.md), [`roadmap.md`](./roadmap.md), [`security.md`](./security.md).
