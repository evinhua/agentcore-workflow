---
status: draft
last_updated: 2026-04-25
owners: platform-team
---

# Roadmap

Each phase ships working software with tests and observability for what it introduces. Durations are engineering estimates for a team of 3-4 engineers; adjust per team size.

## Phase 0 — Platform Foundation (≈ 3 weeks)

**Goal**: everything you need *before* product features — repo layout, CI, identity, baseline observability, local dev loop.

**Deliverables**:
- Monorepo layout: `cdk/`, `lambdas/`, `frontend/`, `specs/`, `docs/adr/`
- CI/CD pipeline (GitLab CI): lint (ruff, eslint), type check (mypy, tsc), unit tests (pytest, vitest), SAST (bandit, eslint-security), secret scan (gitleaks), dependency scan, CDK synth, deploy to dev on merge to main
- Shared logger library with enforced structured fields (`tenant_id`, `trace_id`, `actor_id`, `request_id`)
- Shared `authorize(action, resource)` helper (initial stub; RBAC matrix wired in Phase 1)
- Cognito user pool + Lambda authorizer skeleton
- KMS CMK provisioning pattern: per-tenant CMK created on tenant onboarding
- Baseline CloudWatch dashboard, X-Ray enabled on all Lambdas
- ADR template and `ADR-0001: Lambda + DynamoDB + SQS instead of Step Functions`
- Local dev with LocalStack + moto; `make dev` boots a working backend without `cdk deploy`
- CONTRIBUTING.md with spec-driven workflow: no PR without a linked spec section

**Testing strategy**:
- Unit: enforced coverage floor 70%
- Contract: OpenAPI schema is the source of truth; handlers validated against it
- Integration: one end-to-end happy-path hitting LocalStack; runs in CI
- Load: smoke test that dev environment serves 10 rps

**Acceptance Criteria**:
- Engineer clones repo, runs `make dev`, hits `/health` via local API within 5 minutes
- Pushing to a branch produces a green pipeline; merging to main deploys to dev
- An unauthenticated request to any API returns 401
- A Lambda log entry contains all required structured fields

---

## Phase 1 — Agent Lifecycle & Deployment Wizard (≈ 4 weeks)

**Goal**: professional agent CRUD with enforced tenant isolation and lifecycle gate.

**Deliverables**:
- DynamoDB tables: `agents`, `config`, `audit_log`, `idempotency`
- Tenant isolation enforced end-to-end per `security.md`: IAM condition keys on DynamoDB, assumed per-tenant roles, KMS CMK per tenant
- RBAC matrix wired in `authorize()`; unit tests prove every endpoint calls it
- Agent CRUD API with full OpenAPI spec, idempotency keys, and audit logging
- Agent lifecycle state machine: `draft → testing → published → archived` (strict state machine; invalid transitions rejected with structured error)
- Deployment wizard UI (shadcn/ui multi-step form): model → system prompt → tool composition → guardrails → review & deploy
- Agent list dashboard: data table with status badges, search, sort, filter
- Agent detail page: configuration summary, version history, lifecycle timeline
- Async deployment via SQS with DLQ; progress events streamed via WebSocket
- Lambda Function URL for frontend hosting (dev) — prod will use CloudFront + S3 in Phase 9

**Testing strategy**:
- Contract tests per endpoint
- Integration: lifecycle state-machine property tests (all valid and invalid transitions)
- Cross-tenant isolation test: tenant A cannot read/write tenant B's agents (verified at IAM layer too)
- Playwright e2e: full wizard → deploy → list

**Acceptance Criteria**:
- Create an agent via the wizard; it appears as `draft` in the list within 2 seconds
- Deploy agent; status transitions `draft → testing → published` with streamed progress
- Attempt to transition `archived → draft` returns 409 with a clear error
- Cross-tenant read attempt returns 403 at IAM layer (verified via CloudTrail)
- Every mutation produces an `audit_log` entry with full actor context

---

## Phase 2 — Tool Catalog (≈ 3 weeks)

**Goal**: create, import, and compose tools per tenant alongside built-in tools.

**Deliverables**:
- DynamoDB `tools` table with IAM condition keys enforced
- Built-in catalog: 6 tools (web search, calculator, datetime, database query, email, web crawler)
- Custom tool creation UI: name, description, category, Python code editor, input/output schema, version
- Tool validation Lambda: syntax check, `@tool` decorator presence, schema validation
- S3 `tool-artifacts` bucket with versioning and per-tenant prefix + CMK
- GitLab tool import: repo URL + PAT (stored in Secrets Manager) → `catalog.json` → select tools → register
- OpenAPI tool import: paste schema → each endpoint becomes a tool with auto-extracted params and auth config
- Tool detail page: code preview, usage count across agents, version history
- Tool picker in agent wizard: unified built-in + custom tools
- Delete-tool safety: block deletion when in use; return list of dependent agents

**Testing strategy**:
- Unit: OpenAPI parser covers auth modes (none, API key, bearer), path/query/body params, array/object schemas
- Integration: GitLab import against a test repo fixture
- Security: fuzz the code validator with adversarial inputs

**Acceptance Criteria**:
- Create a custom tool via UI; it appears in the agent wizard's tool picker
- Import tools from a GitLab `catalog.json`; each tool registers with correct metadata
- Import an OpenAPI schema with 5 endpoints; 5 tools appear with correct parameters
- Delete a tool used by 2 agents → blocked with clear error naming the agents

---

## Phase 3 — Agent Testing Sandbox (≈ 3 weeks)

**Goal**: interactive testing gate that validates agents before workflow use.

**Deliverables**:
- DynamoDB `test_sessions` table (TTL 30 days)
- Test agent Lambda with full trace capture (tool calls, token counts, latency)
- Streaming responses via Lambda Function URL
- Chat UI: message history, streaming bubbles, tool call inspector (name, input, output, duration, status), running token counter, estimated cost
- Test history page per agent with summary metrics and replay link
- Lifecycle transitions: `draft → testing` on first test; `testing → published` on user action
- Readiness gate helper used by workflow phases later
- Test session observability: X-Ray trace per session correlates through tool calls

**Testing strategy**:
- Contract: streaming event protocol (`chunk`, `tool_call_start`, `tool_call_end`, `complete`, `error`)
- Integration: mock Bedrock to produce deterministic traces; verify inspector parses correctly
- E2E: open sandbox → send 5 prompts with a tool-using agent → mark published

**Acceptance Criteria**:
- Open sandbox for a `draft` agent; status transitions to `testing`
- Send prompts; streaming response renders with tool-call cards
- Token counter matches server-side record exactly
- Mark `published`; agent becomes available for workflow composition
- Attempt to use `draft` agent in a workflow (once Phase 5 lands) → 400 with clear message

---

## Phase 4 — Token Tracking & Cost Dashboard (≈ 2 weeks)

**Goal**: per-tenant token limits and cost visibility.

**Deliverables**:
- Token usage pipeline: invoke/test → SQS → `token_usage` → DynamoDB Streams → aggregation Lambda → `token_aggregates`
- Per-tenant token limit with 429 enforcement
- Cost dashboard UI: per-agent token usage (test vs production split), per-tenant aggregate, test/prod breakdown
- Cost Explorer integration for infrastructure cost by tenant tag
- Tenant configuration page: view/edit token limits, see current usage %

**Testing strategy**:
- Unit: aggregation logic
- Integration: soak test driving 10k invocations and asserting exact token accounting
- Contract: 429 response shape includes `Retry-After` and current-usage/limit

**Acceptance Criteria**:
- Token usage from test and production invocations tracked with 100% attribution
- Tenant exceeding limit receives 429; limit enforced pre-invocation
- Cost dashboard shows correct breakdown by agent and test/prod split
- Reset of daily counter happens at configured tenant timezone boundary

---

## Phase 5a — Workflow Engine Core (≈ 4 weeks)

**Goal**: minimal end-to-end DAG execution with 3 core node types.

**Deliverables**:
- DynamoDB tables: `workflows`, `workflow_runs`, `workflow_observations`, `workflow_drafts`
- Node type registry pattern
- Core nodes: Start, End, Agent (only `published` agents allowed)
- Typed variable pool with `sys.*` and `<node_id>.*` namespaces
- Step executor Lambda: DAG evaluation, observations write, next-step dispatch via SQS
- Workflow CRUD API
- Workflow execution API: trigger, status, cancel (idempotency keys honored)
- Execution event stream: `workflow.started`, `node.started`, `node.succeeded`, `node.failed`, `workflow.succeeded`, `workflow.failed`
- Minimal CLI for DAG authoring (operators can compose workflows without the visual editor which arrives in Phase 7)

**Testing strategy**:
- Property tests: DAG evaluation returns the correct ready-set for arbitrary graphs
- Integration: 3-node linear workflow; branching workflow with diamond
- Load: 10 concurrent runs per tenant

**Acceptance Criteria**:
- Create a 3-node workflow (Start → Agent → End) via CLI; trigger run; see completion
- Agent node rejects `draft` agents at workflow creation time
- Runs can be canceled; in-flight nodes complete but no new nodes dispatch
- Execution events stored in `workflow_observations` with correct ordering

---

## Phase 5b — Node Type Library & Error Semantics (≈ 4 weeks)

**Goal**: remaining 7 node types, error strategies, and execution control.

**Deliverables**:
- Node types: LLM, Code (per-tenant Lambda sandbox per `security.md`), IF/ELSE (conditional routing), HTTP Request, Template Transform (Jinja2), Iteration (parallel sub-graph per element), Variable Assigner
- `env.*` variable namespace with envelope-encrypted secrets
- Per-node error strategies: `fail_workflow`, `fail_branch`, `default_value`
- Retry with exponential backoff (default 0; Agent and HTTP default 3)
- Execution limits: max steps per run (default 50), max wall time (default 20 min)
- Event additions: `node.retry`, `node.streaming_chunk`, `workflow.partial_success`
- Pre-execution validation: every agent node references a `published` agent; every variable reference resolves

**Testing strategy**:
- Per node: unit contract tests against input/output schema
- Integration: fail_branch in diamond DAG → partial success
- Security: Code-node attempts to reach AWS API → denied
- Chaos: kill step-executor mid-run → workflow resumes correctly on replay

**Acceptance Criteria**:
- Workflow with all 10 node types runs end-to-end
- Iteration node with 10 elements runs in parallel and completes
- Code node cannot access the platform's DynamoDB (verified by attempt + CloudTrail deny)
- `fail_branch` on one path allows other paths to complete with `workflow.partial_success`
- Max-steps exceeded returns a clear error and marks run `failed`

---

## Phase 6 — Draft/Publish, Debug & DSL (≈ 3 weeks)

**Goal**: workflow versioning, step-through debugging, portability.

**Deliverables**:
- Draft/publish versioning with incrementing version numbers and immutable snapshots
- Hash-based conflict detection on draft saves (409 on mismatch)
- Version history UI with diff summary and "Restore to Draft"
- Single-node test execution: `POST /workflows/{id}/draft/nodes/{node_id}/run`
- Draft variable persistence in `workflow_drafts` for step-through debugging
- Single-node run UI: "Test Run" button on each node's config panel
- Workflow-as-tool: published workflows exposed as reusable tools; call-depth tracking (default max depth 3 per tenant)
- DSL export/import (JSON); import reports missing agent/tool references
- Workflow replay: `POST /runs/{id}/replay` with pinned agent versions and original inputs

**Testing strategy**:
- Property: arbitrary draft edit → publish → edit → restore v1 round-trips identically
- Concurrency: two users saving same draft → second gets 409
- Determinism: replay of a completed run produces identical observation trace (barring external HTTP responses)

**Acceptance Criteria**:
- Draft → publish → edit → restore from v1; draft content matches v1 byte-for-byte after restore
- Concurrent save conflict returns 409 with the current server hash
- Single-node run of node B uses outputs from prior single-node run of node A
- Published workflow appears as a tool in agent wizard; recursion beyond max depth returns clear error
- Export a workflow, import into another tenant; missing agents listed in validation error

---

## Phase 7 — Observation Matrix & DAG Editor (≈ 5 weeks)

**Goal**: visual workflow monitoring and drag-and-drop builder.

**Deliverables**:
- Observation matrix page (live updates via WebSocket, not polling): step name, node type, agent/model, status badge, duration, tokens in/out, cost
- Execution tracing timeline: per-node duration bars, status, expandable detail, nested tool-call traces, per-element iteration sub-traces
- Variable inspect panel: grouped by source node, real-time updates during execution
- Run history page with filtering
- React Flow DAG editor with 10 node types, status badges during execution
- Agent picker shows only `published` agents from current tenant
- Block selector: hover edge → `+` button opens categorized node picker
- Edge validation: no cycles, required connections
- IF/ELSE conditional edges with true/false labels
- Node config panel per node type (error strategy, retries, variable mappings)
- Auto-layout via ELK.js layered algorithm; nested layouts for iteration containers
- Alignment help lines and snap-to-grid
- Pre-run checklist validates all configs, agent readiness, variable resolution
- Variable reference picker: upstream variables grouped by node with type badges
- Resizable panel layout persisted to localStorage

**Testing strategy**:
- Playwright e2e for each node type's config flow
- Visual regression on canvas rendering
- Load: observation matrix handles 50-step workflow with live updates without frame drops

**Acceptance Criteria**:
- Drag nodes onto canvas, connect, configure, save — workflow runs correctly
- Trigger a run and watch all steps transition live in the matrix
- Click a step → full input/output, tool traces, metrics open in tracing panel
- Variable inspect panel reflects pool state in real time
- Cycle attempt rejected with visual feedback
- Pre-run checklist catches missing config before execution
- Only `published` agents appear in node agent picker

---

## Phase 8 — Security Hardening (≈ 3 weeks)

**Goal**: close security gaps identified in threat model; prepare for external review.

**Deliverables**:
- Full RBAC matrix implementation (editor/runner/viewer/auditor roles) per `security.md`
- Audit log UI: filter by actor, resource, time; export CSV
- Per-tenant CMK rotation tooling
- Secrets Manager integration for all tool credentials
- WAF rules on API Gateway (rate limit, IP reputation, common-attack rulesets)
- Pen test (external vendor) and remediation
- SOC 2-aligned control documentation

**Testing strategy**:
- Automated RBAC matrix test: generate permission table from code and compare to spec
- Manual pen test
- Chaos: revoke a tenant's CMK mid-run → run fails cleanly with clear error, no data leak

**Acceptance Criteria**:
- Every endpoint is gated by the correct RBAC check (verified by generated matrix)
- Pen test report closed with no high-severity findings
- CMK rotation completes without downtime for running workflows

---

## Phase 9 — Reliability & Scale (≈ 3 weeks)

**Goal**: meet availability, latency, and throughput SLOs under load.

**Deliverables**:
- WebSocket API for all live updates (replace any remaining polling)
- DLQ alarms + replay tooling per SQS queue
- CloudWatch alarms: workflow failure rate, Lambda errors, DynamoDB throttles, SQS age
- PagerDuty integration
- Load testing: k6 script driving 10 concurrent workflow runs per tenant across 10 tenants
- Static site hosting migration to CloudFront + S3 (from Lambda Function URL)
- Conversation variables for chat-mode workflows (`conversation.*` namespace)

**Testing strategy**:
- Sustained 30-minute load test at target SLO
- Fault injection: kill random Lambdas mid-run; assert recovery
- Latency percentile tracking in CI

**Acceptance Criteria**:
- Status updates arrive via WebSocket within 2 s of step completion (p95)
- Sustained 100 concurrent workflow runs across tenants without errors
- p95 end-to-end workflow latency meets SLO
- Alarms page on simulated failure within 5 min

---

## Phase 10 — Release Engineering (≈ 2 weeks)

**Goal**: polish for external-facing release.

**Deliverables**:
- Multi-environment CD (dev → staging → prod) with manual prod approval
- Schema migration tooling for DynamoDB (guarded backfills with idempotency)
- Blue/green deploy for Lambdas behind aliases
- Public docs site: API reference, deployment guide, tool authoring guide, agent testing guide, workflow authoring guide
- Onboarding flow: first tenant creation via admin UI; welcome workflow template
- Billing integration (if customer-facing): Stripe or internal billing hook

**Acceptance Criteria**:
- Prod deploys require manual approval; dev and staging are continuous
- Schema migrations run without downtime
- New engineer can deploy stack to a fresh account using only the public docs

---

## Future Phases (post-initial release)

- **HITL (Human-in-the-loop) Node** — pause workflow for approval or form input; resume on submit; TTL for expiring pauses
- **Knowledge Retrieval Node** — integrate Bedrock Knowledge Bases
- **Scheduled triggers** — cron-style workflow triggers via EventBridge Scheduler
- **Webhook trigger UI** — generate signed webhook URLs for workflow trigger
- **A/B evaluation harness** — run golden dataset against agent versions
- **Multi-region** — cross-region DynamoDB global tables; regional failover

## Dependency Map

```
Phase 0 (Foundation)
  └── Phase 1 (Agent Lifecycle)
        └── Phase 2 (Tool Catalog)
              └── Phase 3 (Testing Sandbox)
                    └── Phase 4 (Token & Cost)
                          └── Phase 5a (Workflow Engine Core)
                                └── Phase 5b (Node Library)
                                      ├── Phase 6 (Draft/Debug/DSL)
                                      └── Phase 7 (Observation & Editor)
                                            └── Phase 8 (Security Hardening)
                                                  └── Phase 9 (Reliability)
                                                        └── Phase 10 (Release Eng)
```

- Phases 2 and 3 can overlap
- Phases 6 and 7 can run in parallel after 5b (backend-heavy vs frontend-heavy)
- Phase 8 and Phase 9 have independent tracks that can be parallelized

## References

- [`mission.md`](./mission.md) — pillars, NFRs, personas
- [`tech-stack.md`](./tech-stack.md) — services and ADRs
- [`security.md`](./security.md) — controls enforced per phase
- [`prompts.md`](./prompts.md) — spec-driven prompts aligned to these phases
