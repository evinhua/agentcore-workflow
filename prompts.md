# Spec-Driven Development Prompts

A catalog of prompts for building AgentCore Workflow. Every prompt references a spec section so the LLM generates code against accepted requirements, not free-form interpretation.

**Canonical workflow — use this template first:**

```
For feature <name>:
  1. Draft the spec at specs/features/<name>.md with:
     - Goal (one paragraph)
     - Inputs / outputs / error modes (API contract)
     - Acceptance criteria as bullet list (these become test names)
     - Dependencies on other specs (mission.md, tech-stack.md, security.md, roadmap.md §N)
     - Out-of-scope list
  2. Translate each acceptance criterion into a pytest or vitest test name.
  3. Implement the minimum code that makes all tests pass.
  4. Update the phase entry in roadmap.md when acceptance criteria are met.
  5. Record any deviation from the spec in an ADR under docs/adr/.
```

Specs live under `specs/`. Implementation details (libraries, algorithms, pixel values) live in the feature spec or implementation notes, never in the high-level specs.

---

## Bootstrap Prompts

### Spec authoring

- "Generate a detailed spec for <feature> at `specs/features/<feature>.md` with: goal, inputs/outputs, acceptance criteria, error modes, NFRs (latency/throughput if applicable), security considerations, out-of-scope. Reference the relevant pillar in `mission.md` and phase in `roadmap.md`."
- "Review `specs/features/<feature>.md` for completeness. List missing acceptance criteria, ambiguous requirements, and untested scenarios."
- "Identify contradictions between `specs/features/<A>.md` and `specs/features/<B>.md`. Report with file:line citations."

### Code generation from specs

- "Implement the spec at `specs/features/<feature>.md` exactly. Do not add behavior not described in the spec. If you encounter ambiguity, pause and ask."
- "Generate pytest tests from the acceptance criteria in `specs/features/<feature>.md`, one test per criterion, named `test_<criterion_slug>`. Do not implement the feature yet."
- "Scaffold module structure for `specs/features/<feature>.md` with interfaces and typed stubs; leave implementation as `raise NotImplementedError`."

### Spec validation

- "Compare the implementation in `lambdas/<feature>/` against `specs/features/<feature>.md`. List deviations and missing behaviors."
- "Given `specs/features/<feature>.md`, enumerate the most likely failure modes and how each is handled. Flag any that are not addressed."

---

## Phase 0 — Platform Foundation

### Repo scaffolding
- "Create the monorepo layout per `specs/roadmap.md` Phase 0 deliverables: `cdk/`, `lambdas/`, `frontend/`, `specs/`, `docs/adr/`. Include language-appropriate toolchain files (pyproject.toml, package.json, tsconfig.json)."

### CI/CD
- "Generate the GitLab CI pipeline implementing Phase 0's required jobs: lint (ruff + eslint), type check (mypy + tsc), unit tests (pytest + vitest), SAST (bandit + eslint-security), secret scan (gitleaks), dep scan, CDK synth, deploy to dev on merge to main. Fail the pipeline on any stage failure; coverage floor 70% as specified in `specs/roadmap.md` Phase 0 Testing Strategy."

### Shared libraries
- "Implement the shared structured logger in `lambdas/_shared/log.py` that emits JSON with the required fields listed in `specs/tech-stack.md` → Observability. Expose a `log.event(name, **fields)` helper and reject plain-string logging via a lint rule."
- "Implement the shared `authorize(action, resource)` helper per `specs/security.md` → Authorization. Signature accepts the API Gateway request context; raises `PermissionError` on deny. Every handler's first statement must be a call to this helper — add a lint rule."

### Identity
- "Implement the Cognito user pool CDK construct per `specs/security.md` → Authentication. Include the custom claims (`tenant_id`, `roles`, `user_id`) and JWT lifetimes (15 min access / 8 h refresh). Add a Lambda authorizer that validates signature, expiry, and the revocation table."

### Local dev
- "Add a `make dev` target that boots LocalStack with DynamoDB, SQS, S3, and Lambda, runs the FastAPI-equivalent local server, and exits with a usable endpoint in under 60 seconds. Document in `README.md`."

### ADR
- "Draft `docs/adr/0001-not-step-functions.md` capturing the decision in `specs/tech-stack.md` → ADR-0001. Include context, decision, consequences (pros and cons), and the revisit triggers named there."

---

## Phase 1 — Agent Lifecycle & Deployment Wizard

### Infrastructure
- "Generate the CDK construct for the `agents` DynamoDB table per `specs/tech-stack.md` → DynamoDB Table Summary. Partition `tenant_id`, sort `agent_id`, GSI `status-index` on `(tenant_id, status)`, on-demand billing, encryption with the per-tenant CMK construct from Phase 0. Include the IAM condition keys from `specs/security.md` → 'Condition keys on every DynamoDB access'."
- "Generate the CDK construct for the `audit_log` DynamoDB table. No `UpdateItem`/`DeleteItem` permissions in any application role per `specs/security.md` → Audit Log. Add a daily S3 export with object-lock (compliance mode, 7-year retention)."
- "Generate the CDK construct for the `idempotency` DynamoDB table (24 h TTL) per `specs/tech-stack.md` → Reliability."

### API
- "Implement the agent CRUD API per `specs/features/agents-api.md` (to be authored first). Requirements: handlers read `tenant_id` only from request context (not body), call `authorize()` first, accept `Idempotency-Key` header, write audit log on every mutation."
- "Implement the agent lifecycle state machine per `specs/mission.md` → Pillar 1: `draft → testing → published → archived`. Reject invalid transitions with structured error `{code: 'INVALID_TRANSITION', from, to, allowed}`. Emit an `audit_log` entry on every transition."

### UI
- "Design the shadcn/ui component tree for the agent deployment wizard (5 steps: model → system prompt → tools → guardrails → review). Output a component tree spec as markdown. Do not write React yet."
- "Implement the wizard component tree from the spec. Use shadcn/ui Stepper, Select, Textarea, Checkbox, Card. Validation per step must block progress. Accessibility: every form field has a label; keyboard navigation works; screen-reader announcements on step change."
- "Generate Playwright e2e tests for the wizard golden path + validation failure per step."

---

## Phase 2 — Tool Catalog

### CRUD
- "Implement the tool CRUD API per `specs/features/tools-api.md`. Validation: Python code contains the `@tool` decorator and compiles; input/output schemas are valid JSON Schema. Reject tool deletion when referenced by any agent; return dependent agents in the error payload."

### Import flows
- "Implement GitLab tool import per `specs/features/tools-gitlab.md`: accept repo URL + PAT (store the PAT in Secrets Manager per `specs/security.md` → Secrets Manager Usage), fetch `catalog.json`, present selectable tools, register chosen tools with the current tenant."
- "Implement OpenAPI tool import per `specs/features/tools-openapi.md`: parse 3.x schemas; each path/operation becomes one tool; extract path/query/header/body params; detect auth mode (none, API key, bearer); store auth credentials as Secrets Manager references."

### UI
- "Build the tool catalog page card grid: built-in tools (locked) + custom tools (editable), filter by category, search by name, show usage count. Reference `specs/roadmap.md` Phase 2 deliverables."
- "Build the custom tool creation form per the wizard spec: name, description, category, code editor with syntax highlighting, input/output schema fields, 'Validate' button calling the validation endpoint."

---

## Phase 3 — Agent Testing Sandbox

### Backend
- "Implement `test_agent` Lambda per `specs/features/agent-sandbox.md`: streaming response via Lambda Function URL, full trace capture (tool calls, tokens, latency), session stored in `test_sessions` (30-day TTL per `specs/tech-stack.md`)."
- "Define the streaming event protocol for the sandbox in `specs/features/agent-sandbox.md` → Streaming Protocol. Events: `chunk`, `tool_call_start`, `tool_call_end`, `token_usage`, `complete`, `error`. Include JSON schemas per event. Implement the server-side emitter and a client parser."

### UI
- "Build the sandbox chat UI per `specs/features/agent-sandbox.md`: message list, streaming bubbles, expandable tool-call cards, running token counter, 'Mark as Published' button. Use shadcn/ui ScrollArea, Card, Badge."
- "Build the tool call inspector component: collapsible panel per invocation with name, formatted JSON input, formatted JSON output, duration, status (success | error)."

---

## Phase 4 — Token Tracking & Cost Dashboard

- "Implement the token usage pipeline per `specs/features/token-tracking.md`: invocation → SQS → `token_usage` write → DynamoDB Stream → aggregation Lambda → `token_aggregates`. All writes must include `tenant_id`, `agent_id`, `run_id`, `session_id`, `is_test`."
- "Implement per-tenant token limit enforcement per `specs/security.md` → Rate Limiting & Quotas: 429 with `Retry-After` and structured body `{current_usage, limit, reset_at}`. Check happens pre-invocation."
- "Build the cost dashboard with Recharts per `specs/roadmap.md` Phase 4 deliverables. Include test vs production split."

---

## Phase 5a — Workflow Engine Core

### Tables
- "Generate the CDK constructs for `workflows`, `workflow_runs`, `workflow_observations`, `workflow_drafts` per `specs/tech-stack.md` → DynamoDB Table Summary. Include GSIs and TTLs as specified. Enforce IAM condition keys."

### Engine
- "Implement the DAG evaluator per `specs/features/workflow-engine.md`: given (workflow definition, current step statuses), return steps ready to execute (all deps completed), honoring IF/ELSE branching (only the taken branch's downstream is eligible)."
- "Implement the step executor Lambda SQS consumer: receive completed-step message, evaluate DAG, enqueue next runnable steps, write observations per the execution event schema in `specs/features/workflow-events.md`."
- "Implement `trigger_workflow` with idempotency: dedupe on `Idempotency-Key` via conditional write to the `idempotency` table per `specs/tech-stack.md` → Reliability."

### Node types (core 3)
- "Implement `StartNodeExecutor`, `EndNodeExecutor`, `AgentNodeExecutor` per `specs/features/node-types.md`. Agent node rejects any agent not in state `published` — return 400 at workflow creation time."

### Events
- "Define the execution event schema in `specs/features/workflow-events.md`: events (`workflow.started`, `node.started`, `node.succeeded`, `node.failed`, `workflow.succeeded`, `workflow.failed`), fields per event, ordering guarantees, delivery (at-least-once via WebSocket)."

---

## Phase 5b — Node Types & Error Semantics

### Nodes
- "For each of: LLM, IF/ELSE, HTTP Request, Template Transform, Iteration, Variable Assigner — write the per-node spec at `specs/features/node-<type>.md` with input/output schema, config panel fields, execution semantics, error modes, and acceptance criteria. Then implement the executor against its spec."
- "Implement the Code node per `specs/features/node-code.md` and `specs/security.md` → Code Node Isolation. Per-tenant Lambda with an empty IAM role. 30-second execution limit. 256 MB memory ceiling. Egress via tenant-declared domain allowlist only. Output capped at 1 MB."

### Variables
- "Implement the typed variable pool per `specs/features/variable-pool.md`: addressed by `[node_id, variable_name]`, types (string, number, boolean, array, object, file), type enforcement on read and write."
- "Implement variable namespaces (`sys.*`, `env.*`, `conversation.*`, `<node_id>.*`) per `specs/features/variable-pool.md`. Env secrets use envelope encryption per `specs/security.md` → Envelope encryption for env-var secrets."

### Error handling
- "Implement per-node error strategies (`fail_workflow`, `fail_branch`, `default_value`) per `specs/features/error-handling.md`. Test in a diamond DAG: A→B→D, A→C→D where B fails. Validate that `fail_branch` yields `workflow.partial_success`."
- "Implement retry with exponential backoff + jitter. Defaults: 0 retries; Agent and HTTP Request nodes 3 retries. Emit `node.retry` events with attempt number and next delay."

### Limits
- "Implement execution limits (max steps per run default 50, max wall time default 20 min) per `specs/security.md` → Rate Limiting & Quotas. Enforce after each node completion with a clear terminal error."

---

## Phase 6 — Draft/Publish, Debug & DSL

- "Implement draft/publish versioning per `specs/features/versioning.md`: mutable draft, immutable published versions with incrementing numbers, snapshot on publish, restore from any published version."
- "Implement hash-based conflict detection per `specs/features/versioning.md`: save request includes prior content hash; 409 on mismatch with current server hash in the response."
- "Implement single-node test execution (`POST /workflows/{id}/draft/nodes/{node_id}/run`) per `specs/features/debug.md`: runs the node in isolation, persists outputs to `workflow_drafts`, subsequent single-node runs can reference prior outputs (step-through debug)."
- "Build the single-node run UI per `specs/features/debug.md`: 'Test Run' button on each node config panel, form for required inputs, inline output display, streaming for agent/LLM nodes."
- "Implement workflow-as-tool per `specs/features/workflow-as-tool.md`: published workflow exposable as a reusable tool; call-depth tracking per tenant with configurable max (default 3)."
- "Implement DSL export/import per `specs/features/dsl.md`: JSON with metadata (version, created_at, tenant_id, schema_version); import validates schema and reports missing agent/tool references with actionable errors."

---

## Phase 7 — Observation Matrix & DAG Editor

### Observation
- "Build the observation matrix page per `specs/features/observation-matrix.md`: columns step name, node type, agent/model, status badge, duration, tokens, cost. Live updates via WebSocket; no polling."
- "Build the execution tracing timeline per `specs/features/observation-matrix.md`: per-node duration bars, nested tool-call traces for agent nodes, per-element sub-traces for iteration nodes."
- "Build the variable inspect panel per `specs/features/observation-matrix.md`: bottom resizable panel grouping variables by source node; live updates during execution."

### Editor
- "Build the React Flow DAG editor per `specs/features/dag-editor.md` with all 10 node types. Agent picker filters to `published` agents in the current tenant only."
- "Implement the block selector per `specs/features/dag-editor.md`: hover edge → `+` button → categorized node picker popover. Filter available node types based on container context."
- "Implement auto-layout per `specs/features/dag-editor.md` using ELK.js layered algorithm. Layout parameters live in the feature spec, not in code comments."
- "Implement the pre-run checklist per `specs/features/dag-editor.md`: validates all node configs, agent readiness, and variable resolution; shows pass/fail per node with click-through to fix."
- "Implement the variable reference picker per `specs/features/dag-editor.md`: popover of available variables grouped by upstream node, filtered to only upstream nodes in the DAG, with type badges."

---

## Security Prompts (apply across phases)

- "Generate a threat model for the workflow execution path per STRIDE. Output at `docs/threat-models/workflow-execution.md`. Map each threat to a mitigation in `specs/security.md`."
- "Generate the RBAC matrix (action × role) from the code by scanning every handler's `authorize()` call. Compare to the spec matrix in `specs/security.md` → Permission matrix. Report discrepancies."
- "Add IAM condition keys that enforce `${aws:PrincipalTag/tenantId}` on every DynamoDB operation per `specs/security.md`. Include a test that attempts cross-tenant access with a tenant-A session and asserts a 403 denied-by-IAM response."
- "Audit the codebase for any handler that reads `tenant_id` from the request body or query string. Fail CI on any such read."
- "Implement the audit log write helper per `specs/security.md` → Audit Log. Call sites: every mutating handler. The `before_hash` and `after_hash` fields are SHA-256 of the resource JSON."
- "Verify Code-node isolation per `specs/security.md` → Code Node Isolation: write an integration test that runs a Code node attempting `boto3.client('dynamodb').list_tables()` and asserts it fails (no permissions)."

---

## Observability Prompts (apply across phases)

- "Add structured logging to every Lambda using the shared logger. Required fields from `specs/tech-stack.md` → Observability. Fail CI on any `print()` or plain-string `logger.info()` in `lambdas/`."
- "Instrument every Lambda with X-Ray via `aws-lambda-powertools`. Add custom subsegments around Bedrock invocations, DynamoDB queries, and tool calls."
- "Emit CloudWatch custom metrics for the SLIs named in `specs/tech-stack.md` → Observability: workflow success rate, step latency p50/p95, token cost per run, SQS queue depth, DLQ depth."
- "Create the CloudWatch dashboards per phase: one per pillar (agents, workflows, cost, platform). Each dashboard shows SLI widgets for the metrics emitted in that phase."
- "Define CloudWatch alarms per `specs/roadmap.md` Phase 9 Deliverables. Include alarm action → SNS → PagerDuty for sev-1, Slack for sev-2."

---

## Reliability Prompts (apply across phases)

- "Add `Idempotency-Key` support per `specs/tech-stack.md` → Reliability. Applies to: `POST /agents`, `POST /workflows`, `POST /workflows/{id}/runs`, `POST /workflows/{id}/draft/nodes/{node_id}/run`. Deduped via conditional write to the `idempotency` table with 24 h TTL."
- "Add a DLQ consumer Lambda for each SQS queue per `specs/roadmap.md` Phase 9. Expose a `/runs/{id}/replay` endpoint to replay failed workflow runs with pinned agent versions and original inputs."
- "Implement workflow replay determinism per `specs/mission.md` → Key Principles ('Deterministic replay'). Pin agent versions, seed randomness, cache external HTTP responses for the replay window."
- "Implement optimistic locking on draft saves per `specs/features/versioning.md`. Content hash is SHA-256 of the draft JSON in canonical form."

---

## Streaming Prompts

- "Implement Lambda Function URL response streaming for the sandbox and LLM node per `specs/tech-stack.md` → Streaming Strategy. Client parses the event protocol defined in `specs/features/agent-sandbox.md` → Streaming Protocol."
- "Implement the WebSocket API for execution events per `specs/features/workflow-events.md`. Connections authenticated by the Lambda authorizer at `$connect` (JWT in query string). Registry in `ws_connections` table."
- "Implement the WebSocket broadcast helper: given a `workflow_run_id`, look up all connected clients for that run's tenant and push the event. Reject any cross-tenant delivery with a logged error."

---

## Testing Prompts (apply across phases)

- "Generate pytest contract tests from `api/openapi.yaml`. Every endpoint gets a test that hits a spun-up handler and asserts response schema matches."
- "Generate a cross-tenant isolation test suite: for each resource type, a tenant-A session attempts to read/write a tenant-B resource; assert 403 at both application and IAM layers."
- "Generate a Playwright e2e suite for each phase's golden path. File per persona journey named `e2e/<persona>-<journey>.spec.ts`."
- "Write a k6 load test per `specs/roadmap.md` Phase 9: ramp to 10 concurrent workflow runs per tenant × 10 tenants, hold for 30 minutes, assert p95 SLOs hold."
- "Write a chaos test that kills the step executor mid-run and asserts the workflow resumes correctly from DynamoDB state."

---

## ADR Prompts

- "Draft ADR-00NN at `docs/adr/NNNN-<slug>.md` for the decision to <decision>. Include context, options considered, decision, consequences (pros and cons), and revisit triggers."
- "List ADRs whose revisit triggers have been reached based on current metrics (query CloudWatch for the named metrics in each ADR)."

---

## Validation & Review

- "Compare the current CDK stack output against `specs/tech-stack.md` → DynamoDB Table Summary. List missing tables, incorrect keys, missing GSIs, wrong billing mode, or missing TTL. Output a punch list."
- "Audit the RBAC matrix in code against `specs/security.md` → Permission matrix. Report any missing or incorrect `authorize()` call."
- "Run the spec-vs-code diff for each feature spec. Report deviations, especially undocumented error codes and fields missing from API responses."
