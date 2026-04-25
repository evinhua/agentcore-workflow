# AgentCore Workflow

An automated agentic workflow platform built on Amazon Bedrock AgentCore. Build, test, deploy, and orchestrate AI agents with a professional UI, typed variable passing, step-through debugging, and full observability.

## What It Does

AgentCore Workflow is a multitenant control plane that takes an agent from idea to production:

1. **Build** agents with a guided deployment wizard — select model, configure prompt, compose tools, set guardrails
2. **Test** agents in an interactive sandbox with tool-call tracing, token counting, and test history before they touch a workflow
3. **Compose** agents into DAG workflows using a visual editor with 10 node types, typed variables, and conditional branching
4. **Debug** workflows node-by-node with single-step execution and a draft variable store
5. **Monitor** execution in real time via an observation matrix with per-step status, cost, and tracing

## Key Features

**Agent Lifecycle & Testing**
- Multitenant agent registry with strict lifecycle: `draft → testing → ready → deployed → archived`
- Interactive testing sandbox with streaming responses, tool-call inspector, and token counter
- Agents cannot be used in workflows until validated and marked ready

**Tool Catalog**
- 6 built-in tools (web search, calculator, datetime, database query, email, web crawler)
- Custom tools via UI with Python `@tool` decorator and schema definition
- Import from GitLab repos (catalog.json) or OpenAPI/Swagger schemas
- Workflow-as-tool: expose published workflows as reusable tools

**Typed Workflow Graphs**
- 10 node types: Start, End, Agent, LLM, Code, IF/ELSE, HTTP Request, Template Transform, Iteration, Variable Assigner
- Typed variable pool with namespaces: `sys.*`, `env.*`, `conversation.*`, `<node_id>.*`
- Variable reference picker showing only upstream-available variables with type badges

**Versioning & Debug**
- Draft/publish versioning with hash-based conflict detection and version restore
- Single-node test execution with draft variable persistence for step-through debugging

**Error Handling & Execution Control**
- Per-node error strategy: `fail_workflow`, `fail_branch`, or `default_value`
- Configurable retry with exponential backoff
- Execution limits: max steps and max time per run

**Observability & Cost**
- Observation matrix with per-step status, duration, tokens, and cost
- Execution tracing timeline with nested tool-call traces
- Per-tenant cost dashboard separating test vs production inference

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    React Frontend                        │
│  shadcn/ui · React Flow · Recharts · TailwindCSS        │
└──────────────────────┬──────────────────────────────────┘
                       │ HTTPS
┌──────────────────────▼──────────────────────────────────┐
│                  API Gateway (REST)                       │
│              Cognito / IAM Authorizer                     │
└──────────────────────┬──────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────┐
│                  Lambda Functions                         │
│  Agent CRUD · Tool CRUD · Test Agent · Workflow Engine    │
│  Step Executor · Token Tracking · Cost · Frontend Server  │
└───┬──────────┬──────────┬──────────┬────────────────────┘
    │          │          │          │
    ▼          ▼          ▼          ▼
 DynamoDB    SQS     Bedrock       S3
 (10 tables) (queues) AgentCore   (code + tools)
```

**Backend**: Python 3.12, AWS CDK, Lambda, DynamoDB, SQS, S3, Bedrock AgentCore
**Frontend**: React 18, Vite, TailwindCSS, shadcn/ui, React Flow, ELK.js, Recharts

## Project Structure

```
agentcore-workflow/
├── specs/                  # Project specifications
│   ├── mission.md          # Vision, pillars, non-goals
│   ├── tech-stack.md       # Technology choices and rationale
│   ├── roadmap.md          # Phased delivery plan
│   └── security.md         # Security architecture
├── prompts.md              # Development prompts for spec-driven workflow
├── cdk/                    # CDK infrastructure (planned)
├── lambdas/                # Lambda function handlers (planned)
├── frontend/               # React dashboard (planned)
└── docs/adr/               # Architecture decision records (planned)
```

## Roadmap

| Phase | Name | Duration | Focus |
|-------|------|----------|-------|
| 0 | Platform Foundation | ~3 weeks | Repo layout, CI/CD, identity, observability, local dev |
| 1 | Agent Lifecycle & Deployment Wizard | ~4 weeks | Agent CRUD, lifecycle state machine, deployment wizard UI |
| 2 | Tool Catalog | ~3 weeks | Custom tools, GitLab import, OpenAPI import, tool picker |
| 3 | Agent Testing Sandbox | ~3 weeks | Chat-based testing, tool-call inspector, readiness gate |
| 4 | Token Tracking & Cost Dashboard | ~2 weeks | Token pipeline, per-tenant limits, cost visualization |
| 5a | Workflow Engine Core | ~4 weeks | DAG execution, variable pool, SQS dispatch, execution events |
| 5b | Node Type Library & Error Semantics | ~4 weeks | 10 node types, per-node error strategies, retry config |
| 6 | Draft/Publish, Debug & DSL | ~3 weeks | Versioning, single-node debug, workflow-as-tool, DSL export/import |
| 7 | Observation Matrix & DAG Editor | ~5 weeks | React Flow editor, tracing panel, variable inspector, auto-layout |
| 8 | Security Hardening | ~3 weeks | Cognito auth, RBAC, encryption, audit logging |
| 9 | Reliability & Scale | ~3 weeks | WebSocket, load testing, CloudWatch alarms, conversation variables |

Phases 5a and 5b run in parallel. Phases 6 and 7 can overlap after Phase 5.

## Prerequisites

- AWS CLI configured with credentials
- Node.js 18+ and npm
- Python 3.12+
- AWS CDK CLI (`npm install -g aws-cdk`)
- CDK bootstrapped in your AWS account/region

## Specs

All features are spec-driven. Read the specs before contributing:

- **[Mission](specs/mission.md)** — vision, 6 pillars, non-goals, and "why this, not X?"
- **[Tech Stack](specs/tech-stack.md)** — technology choices with rationale and DynamoDB table schemas
- **[Roadmap](specs/roadmap.md)** — phased delivery with acceptance criteria per phase
- **[Security](specs/security.md)** — tenant isolation, auth, encryption, and audit architecture
- **[Prompts](prompts.md)** — actionable development prompts for each feature area

## License

MIT
