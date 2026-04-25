---
status: draft
last_updated: 2026-04-25
owners: platform-team
---

# Tech Stack

## Overview

The AgentCore Workflow platform follows the architecture pattern established by the [multitenant-agentic-platform blueprint](../../agentcore-samples/05-blueprints/multitenant-agentic-platform), extending it with:

- multitenant agent and tool management
- an agent testing sandbox with tool-call trace capture
- a professional deployment wizard
- DAG workflow orchestration with typed variables and per-node error handling
- an observation matrix with streaming execution events

Where this document specifies **what** (service, purpose, constraint), implementation details (libraries, algorithms, pixel values) belong in feature specs, not here.

## Architecture (high level)

```
                                    ┌────────────────────────────────────┐
                                    │           React SPA (Vite)         │
                                    │   shadcn/ui · Redux Toolkit · RF   │
                                    └──────────────┬─────────────────────┘
                                                   │ HTTPS + SSE/WS
                                    ┌──────────────▼─────────────────────┐
                                    │  API Gateway (REST) + Function     │
                                    │  URL (stream) + WebSocket (push)   │
                                    └──────────────┬─────────────────────┘
                         ┌──────────────────┬──────┴──────┬──────────────────┐
                ┌────────▼───────┐ ┌────────▼─────┐ ┌─────▼──────┐ ┌─────────▼────────┐
                │  agent_crud    │ │  tool_crud   │ │ workflow_* │ │  step_executor   │
                │  agent_deploy  │ │  tool_import │ │ handlers   │ │  (SQS consumer)  │
                │  test_agent    │ │              │ │            │ │                  │
                └────┬───────────┘ └────┬─────────┘ └───┬────────┘ └──────┬───────────┘
                     │                  │               │                 │
                ┌────▼──────────────────▼───────────────▼─────────────────▼────┐
                │          DynamoDB (10 tables) · SQS · S3 · EventBridge        │
                │          KMS (per-tenant CMKs) · Secrets Manager · Cognito    │
                │          CloudWatch Logs/Metrics · X-Ray · CloudWatch Alarms  │
                └───────────────────────────────────────────────────────────────┘
                                           │
                                    ┌──────▼────────┐
                                    │ Bedrock       │
                                    │ AgentCore     │
                                    └───────────────┘
```

A detailed data-flow diagram per phase lives in each phase's feature spec.

## Backend

| Technology | Purpose | Rationale |
|---|---|---|
| Python 3.12 | Lambda functions, CDK app | Matches blueprint; first-class Bedrock SDK support |
| AWS CDK (Python) | Infrastructure as code | Blueprint pattern; typed constructs; single `cdk deploy` for full stack |
| AWS Lambda | Compute for API handlers, agent testing, workflow steps | Serverless; scales to zero; blueprint proven |
| Amazon Bedrock AgentCore | Agent runtime | Managed agent hosting with tool use; Claude model support |
| Amazon DynamoDB | Registries, workflow state, observations, token tracking | Single-digit ms latency; DynamoDB Streams for event-driven aggregation |
| Amazon SQS | Async deployment, step dispatch, token pipeline | Decouples orchestration from execution; native DLQ support |
| Amazon S3 | Agent bundles, tool artifacts, test session logs | Versioned storage; object-level encryption |
| Amazon API Gateway (REST) | Control-plane CRUD endpoints | Blueprint pattern; per-stage throttling; request validation |
| Lambda Function URLs (streaming) | Sandbox chat and LLM node streaming | Native response streaming; simpler than WebSocket for one-way streams |
| API Gateway (WebSocket) | Push execution events to UI | Bidirectional, required for observation matrix live updates |
| Amazon EventBridge | Workflow triggers (webhooks, scheduled, external events) | Native trigger routing; future cron and partner integrations |

## Security

| Technology | Purpose | Rationale |
|---|---|---|
| Amazon Cognito | User identity, tenant membership, JWT issuance | Managed IdP; supports federation; first-class in API Gateway |
| AWS IAM (per-tenant condition keys) | Defense in depth for DynamoDB / S3 access | Enforces `tenant_id == ${aws:PrincipalTag/tenantId}` at the IAM layer |
| AWS KMS (per-tenant CMKs) | Encryption for DynamoDB, S3, env-var secrets | Tenant-scoped keys enable key rotation and customer-initiated revocation |
| AWS Secrets Manager | Tool credentials, third-party API keys | Automatic rotation; per-secret IAM; never stored in DynamoDB |
| AWS WAF | API Gateway protection | Rate limiting, IP reputation, common-attack rulesets |
| Amazon GuardDuty | Threat detection | Baseline AWS security posture |
| AWS CloudTrail | API audit log | Control-plane audit; complements application audit log |

Details: see [`security.md`](./security.md).

## Observability

| Technology | Purpose | Rationale |
|---|---|---|
| CloudWatch Logs | Structured JSON logs from every Lambda | Standard; log fields enforced by shared logger library |
| CloudWatch Metrics (custom namespace) | SLIs: workflow success rate, step latency, token cost, queue depth | Drives dashboards and alarms |
| AWS X-Ray | Distributed tracing across Lambda / DynamoDB / SQS | Correlates a workflow run across all step invocations |
| CloudWatch Alarms | Paging on SLO breach, DLQ depth, error rate | Integrated with SNS → PagerDuty / Slack |
| CloudWatch Dashboards | Per-environment SLI dashboards | One dashboard per pillar (agents, workflows, cost, platform) |
| EventBridge (internal bus) | Cross-cutting platform events (tenant created, agent published) | Decoupled event fan-out for notifications and audit |
| Application Audit Log (DynamoDB + S3 archive) | Append-only record of every control-plane mutation | Complements CloudTrail with tenant-application semantics |

Every Lambda emits structured JSON logs with these **required fields**: `timestamp`, `level`, `service`, `tenant_id`, `actor_id`, `trace_id`, `request_id`, `workflow_run_id` (when applicable), `message`. Enforced via a shared logger library; lint rule rejects direct `print` / `logger.info(str)` in favor of `log.event(name, **fields)`.

## Frontend

| Technology | Purpose | Rationale |
|---|---|---|
| React 18 | UI framework | Blueprint compatibility; component model fits dashboard |
| Vite | Build tool / dev server | Fast HMR; ESM-native |
| TailwindCSS 4 | Styling | Utility-first; small runtime |
| shadcn/ui | Form, wizard, dialog, table, command components | Accessible Radix primitives; copy-paste ownership; no node_modules lock-in |
| Recharts | Charts for observation matrix and cost dashboards | React-native charting |
| Redux Toolkit | State management | Predictable state for complex workflow UI |
| Axios | HTTP client | Interceptors for JWT injection; retry wrapper |
| React Flow | DAG workflow editor | Purpose-built for node-graph UIs |
| ELK.js | Auto-layout for workflow DAGs | Handles layered and nested (iteration container) layouts |
| Playwright | End-to-end tests | Browser automation for golden-path flows |

### Why shadcn/ui (not HeroUI from the blueprint)?

The agent management console needs richer form components (multi-step wizards, comboboxes, data tables, command palettes) than the blueprint's HeroUI v3 provides. shadcn/ui offers:

- Radix UI primitives for accessibility.
- TailwindCSS styling (no CSS-in-JS runtime).
- Copy-paste ownership — components live in the project, not in node_modules.
- Active community and consistent design language.

## Streaming Strategy

Two streaming mechanisms are used depending on direction and scope:

1. **Lambda Function URL response streaming** — one-way server → client streams for sandbox chat responses and single-node LLM debug runs. Low operational overhead; no connection state.
2. **API Gateway WebSocket** — bidirectional push for workflow execution events (status transitions, step completions, variable updates, observation matrix refresh). Connection state stored in DynamoDB `ws_connections` table, keyed by `(tenant_id, connection_id)`.

Decision is per-use-case and recorded in the relevant feature spec; no use case is allowed to rely on polling.

## Agent Management

| Technology | Purpose | Rationale |
|---|---|---|
| DynamoDB `agents` table | Agent registry per tenant: config, status, version | GSI on `(tenant_id, status)` |
| Agent lifecycle states | `draft → testing → published → archived` | Enforces testing before workflow use |
| Lambda `agent_crud` | CRUD + clone + version | Thin handlers |
| Lambda `agent_deploy` | Async deployment to Bedrock AgentCore | Blueprint `build_deploy_agent` pattern with SQS progress events |

Note: `deployed` was a confusing synonym for `published` in earlier drafts. The canonical state is `published`.

## Tool Management

| Technology | Purpose | Rationale |
|---|---|---|
| DynamoDB `tools` table | Per-tenant custom tool registry | GSI on `(tenant_id, category)` |
| S3 `tool-artifacts` | Tool source + dependency bundles | Versioned; object-lock optional for compliance |
| GitLab integration | Load external catalogs via `catalog.json` | Supports private repos via Secrets Manager-backed PAT |
| OpenAPI import | Parse schema → generate tool definitions | Each endpoint becomes a tool with auth config |
| Workflow-as-tool | Expose published workflows as reusable tools | Call depth tracked per tenant to prevent recursion |
| Lambda `tool_crud` | CRUD + validation | Tool code is validated syntactically; `@tool` decorator required |
| Built-in catalog (6 tools) | Web search, calculator, datetime, database query, email, web crawler | Blueprint parity |

## Code Node Sandboxing

Running tenant-supplied Python code in a shared Lambda function is unsafe: code would inherit the function's IAM role and see cross-tenant state through the warm container. The Code node uses one of these, documented in an ADR:

- **Option A (default, initial release):** per-tenant Lambda function provisioned on first Code-node use, with an IAM role containing only `kms:Decrypt` for that tenant's CMK and no DynamoDB / S3 access. Cold-start cost accepted. Idle functions garbage-collected after 30 days.
- **Option B (future):** Bedrock Agent code interpreter, once it supports the required isolation semantics.
- **Option C (future, if needed):** Firecracker microVMs via Fargate.

Code in the Code node runs with:

- no outbound network except an allowlist of tenant-declared domains (egress via VPC + NAT with a per-tenant security group)
- a hard 30-second execution limit
- a 256 MB memory ceiling
- no access to any AWS service from the caller's account (the function's execution role is empty except for logging)

## Agent Testing Sandbox

| Technology | Purpose | Rationale |
|---|---|---|
| DynamoDB `test_sessions` table | Conversation history, tool call traces, metrics | GSI on `agent_id` for test history; TTL 30 days |
| Lambda `test_agent` | Invoke agent with full trace capture | Streaming via Function URL |
| Frontend chat UI | Test console with inspector + token counter | Validates before marking published |

## Workflow Engine

| Technology | Purpose | Rationale |
|---|---|---|
| DynamoDB + SQS | Workflow state machine | No additional service dependency; DynamoDB Streams trigger step transitions |
| DAG model in DynamoDB | Workflow definition storage | JSON DAG; nodes are typed, edges support conditional routing |
| Step executor Lambda | Runs individual steps, writes observations, enqueues next steps | Single executor; dispatches to node-type executor classes |
| Node type registry | Maps type string → executor class | Extensible; each type declares input/output schema and config panel |
| Typed variable pool | Variables addressed by `[node_id, variable_name]` with type enforcement | Types: string, number, boolean, array, object, file |
| Execution event stream | Structured events: `workflow.*`, `node.*` | Stored in `workflow_observations`; streamed via WebSocket |
| Execution limits | Max steps per run (default 50) + max wall time (default 20 min) | Per-tenant configurable |
| Idempotency | `trigger_workflow` and `run_node` accept `Idempotency-Key` header; deduped via conditional write to `idempotency` table | Prevents duplicate runs from retries |
| Draft variable store | Persists node outputs between single-node debug runs | `workflow_drafts` table |

### Node Types (10 core)

| Node Type | Executor | Purpose |
|---|---|---|
| Start | `StartNodeExecutor` | Entry point; defines workflow input variables with validation |
| End | `EndNodeExecutor` | Terminal; maps internal variables to workflow output |
| Agent | `AgentNodeExecutor` | Invokes a `published` AgentCore agent |
| LLM | `LLMNodeExecutor` | Direct Bedrock model invocation with prompt template + variable interpolation |
| Code | `CodeNodeExecutor` | Sandboxed Python execution (see Code Node Sandboxing) |
| IF/ELSE | `IfElseNodeExecutor` | Conditional branching; multiple source handles |
| HTTP Request | `HttpRequestNodeExecutor` | External API calls; default retries 3 |
| Template Transform | `TemplateNodeExecutor` | Jinja2 rendering for text assembly from variables |
| Iteration | `IterationNodeExecutor` | Loops over array variable; runs sub-graph per element |
| Variable Assigner | `VariableAssignerNodeExecutor` | Assigns, transforms, or aggregates variables in the pool |

### Per-Node Error Handling

| Strategy | Behavior |
|---|---|
| `fail_workflow` (default) | Node failure propagates; workflow marked failed |
| `fail_branch` | Node marked as exception; other branches continue; workflow may partially succeed |
| `default_value` | Node returns predefined fallback outputs; downstream continues normally |

Each node supports `max_retries` (default 0; Agent and HTTP Request default 3) with exponential backoff.

### ADR-0001: Lambda + DynamoDB + SQS, not Step Functions (revisit by Phase 6)

**Decision:** Orchestrate workflows with a step-executor Lambda + DynamoDB state + SQS dispatch, not Step Functions.

**Trade-offs:**
- (+) Consistent with blueprint; single compute/state model.
- (+) Custom retry/backoff/error strategies per node.
- (+) Lower cost at low-to-moderate transition volumes.
- (–) We rebuild concurrency, retry, and observability primitives that Step Functions provides natively.
- (–) No built-in execution inspector; we must build our own.

**Revisit trigger:** if average state transitions per workflow run exceed 30, or if engineering cost of maintaining the custom engine exceeds 2 engineer-weeks per quarter, re-evaluate migration to Step Functions Express.

## Observation Matrix

| Technology | Purpose | Rationale |
|---|---|---|
| DynamoDB `workflow_observations` | Per-step status, metrics, outputs | GSI on `workflow_id`; TTL 90 days |
| DynamoDB Streams | Real-time status change events | Triggers aggregation Lambda |
| API Gateway WebSocket | Push status updates to frontend | Replaces polling from Phase 7 onward |

## Agent Tools Framework

| Technology | Purpose | Rationale |
|---|---|---|
| Strands SDK (`@tool` decorator) | Tool definition framework | Blueprint pattern |
| GitLab repos | Custom tool hosting | Supports private repos with PAT stored in Secrets Manager |
| Built-in tools | Web search, calculator, datetime, database query, email, web crawler | Blueprint parity |

## Reliability

| Concern | Mechanism |
|---|---|
| Poison messages | Every SQS queue has a DLQ with `maxReceiveCount=3`; DLQ depth alarmed |
| Retry storms | Exponential backoff with jitter on all retried operations |
| Idempotency | Control-plane mutations accept `Idempotency-Key`; deduped in `idempotency` table with 24h TTL |
| Concurrent edits | Optimistic locking via content hash for draft saves; 409 on mismatch |
| Workflow replay | Runs can be replayed via `POST /runs/{id}/replay` using pinned agent versions and stored inputs |
| Cost runaway | Per-tenant token limits enforced pre-invocation with 429; workflow max steps + max time |

## DevOps & Quality

| Technology | Purpose | Rationale |
|---|---|---|
| AWS CDK | IaC deployment | Single-command deploy |
| LocalStack (dev) | Local AWS emulation for Lambda / DynamoDB / SQS iteration | Reduces `cdk deploy` wait time during development |
| moto | Unit-test AWS mocking | Python-native; fast |
| pytest | Backend unit + integration tests | Standard; Lambda handler testing |
| Vitest | Frontend unit tests | Vite-native |
| Playwright | Frontend e2e tests | Covers golden paths per phase |
| k6 | Load testing | Validates concurrency SLOs |
| GitLab CI/CD | Automated lint / test / deploy | Phase 0 foundation |
| ADR log (`docs/adr/`) | Architecture decision records | Captures revisit triggers |

## Key Dependencies

Illustrative; exact minor versions pinned in `requirements.txt` / `package.json`:

```
# Backend (CDK + Lambda)
aws-cdk-lib >= 2.170.0
constructs >= 10.0.0
boto3 (Lambda runtime)
strands-agents (tool SDK)
aws-lambda-powertools (logger, tracer, metrics)

# Frontend
react ^18.x
vite ^6.x
tailwindcss ^4.x
recharts ^2.x
@reduxjs/toolkit ^2.x
axios ^1.x
@xyflow/react ^12.x       # React Flow for DAG editor
elkjs ^0.9.x              # Auto-layout engine
@radix-ui/react-* ^1.x    # shadcn/ui primitives
class-variance-authority
clsx + tailwind-merge
lucide-react
```

## DynamoDB Table Summary

| Table | Partition Key | Sort Key | GSIs | Billing | TTL | Purpose |
|---|---|---|---|---|---|---|
| `agents` | `tenant_id` | `agent_id` | `status-index` (tenant_id, status) | On-demand | — | Agent registry and lifecycle |
| `tools` | `tenant_id` | `tool_id` | `category-index` (tenant_id, category) | On-demand | — | Custom tool catalog |
| `test_sessions` | `agent_id` | `session_id` | `tenant-index` (tenant_id, created_at) | On-demand | 30 days | Agent test history |
| `workflows` | `tenant_id` | `workflow_id` | — | On-demand | — | Workflow DAG definitions |
| `workflow_runs` | `workflow_id` | `run_id` | `tenant-index` (tenant_id, status) | On-demand | — | Workflow execution state |
| `workflow_observations` | `run_id` | `step_id` | `workflow-index` (workflow_id) | On-demand | 90 days | Per-step status and metrics |
| `workflow_drafts` | `workflow_id` | `node_id` | — | On-demand | 14 days | Draft variable snapshots |
| `token_usage` | `agent_id` | `timestamp` | `tenant-index` (tenant_id, timestamp) | On-demand | 400 days | Raw token usage events |
| `token_aggregates` | `tenant_id` | `period` | — | On-demand | — | Aggregated token metrics |
| `config` | `tenant_id` | `config_key` | — | On-demand | — | Tenant configuration (limits, flags) |
| `audit_log` | `tenant_id` | `timestamp#event_id` | `actor-index` (actor_id, timestamp) | On-demand | — | Append-only audit records; archived to S3 after 90 days |
| `idempotency` | `idempotency_key` | — | — | On-demand | 24 hours | Request deduplication |
| `ws_connections` | `tenant_id` | `connection_id` | — | On-demand | 2 hours | WebSocket connection registry |

## References

- [`mission.md`](./mission.md) — goals, personas, NFRs
- [`roadmap.md`](./roadmap.md) — phased delivery plan
- [`security.md`](./security.md) — tenant isolation, RBAC, secrets, encryption
- ADR log: `docs/adr/` (to be created in Phase 0)
