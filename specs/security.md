---
status: draft
last_updated: 2026-04-25
owners: platform-team
---

# Security

This spec defines tenant isolation, authentication, authorization, encryption, secrets, and auditability for AgentCore Workflow. Every feature spec must reference the controls here rather than re-specifying them.

## Threat Model (summary)

| Threat | Mitigation |
|---|---|
| Cross-tenant data read via application bug | IAM condition keys scope every DynamoDB/S3 operation to the caller's `tenant_id` — defense in depth below the application-layer check |
| Privilege escalation via a tenant's Code-node Python | Per-tenant Lambda with an empty execution role; no AWS API access from tenant code; outbound network via allowlist only |
| Secret exfiltration via workflow output | Secrets stored in Secrets Manager, referenced by ARN in env vars; the value never materialises in DynamoDB and is masked in API responses |
| Compromised JWT replay | Short-lived JWTs (15 min access, 8 h refresh); server-side revocation list checked on every request |
| Tool import pulling malicious code | GitLab PATs scoped read-only; imported tools run in the same sandboxed Code-node runtime; code scanned for known-bad patterns |
| DoS via runaway workflow | Per-tenant max steps per run, max wall time, max concurrent runs, and token rate limits with 429 enforcement |
| Audit log tampering | Append-only DynamoDB table with no update/delete IAM permissions to any application role; daily export to S3 with object-lock |
| Unauthorized cross-account access | API Gateway fronted by WAF; AuthZ via Cognito + IAM; CloudTrail monitoring for unusual API patterns |

## Authentication

- **Identity provider:** Amazon Cognito user pool per deployment; supports federation to external IdPs via SAML/OIDC.
- **Token:** JWT issued by Cognito. Access token lifetime 15 minutes; refresh token 8 hours. Token includes custom claims: `tenant_id`, `roles` (array), `user_id`.
- **Transport:** all API Gateway endpoints require `Authorization: Bearer <jwt>`. Lambda authorizer validates signature, expiration, revocation list, and extracts claims into the request context.
- **Revocation:** logout and admin-forced revocation add the token's `jti` to `token_revocation` table (TTL = token expiry).

## Tenant Identity Propagation

Tenant identity travels through the stack as follows:

1. Cognito issues JWT with `tenant_id` claim.
2. Lambda authorizer copies `tenant_id` into the API Gateway request context.
3. Handler Lambdas read `tenant_id` from context — never from request body.
4. Handler Lambdas assume the per-tenant execution role via `sts:AssumeRole` with `PrincipalTag/tenantId` set (see IAM).
5. All DynamoDB / S3 / KMS calls occur under the assumed role and are authorized by IAM condition keys.

Rule: **no handler may read `tenant_id` from the request body or query parameters.** Enforced by lint rule and code review.

## Authorization (RBAC)

Roles are assigned per (user, tenant) pair in Cognito group membership.

| Role | Description |
|---|---|
| `owner` | Full control; manages tenant config, users, billing |
| `editor` | Creates/edits agents, tools, workflows; publishes versions |
| `runner` | Triggers workflow runs; views observations; cannot edit definitions |
| `viewer` | Read-only across all resources |
| `auditor` | Read-only on audit log and runs; no resource list/read |

### Permission matrix

| Action | owner | editor | runner | viewer | auditor |
|---|:-:|:-:|:-:|:-:|:-:|
| Create/update agent | ✓ | ✓ | | | |
| Test agent (sandbox) | ✓ | ✓ | | | |
| Publish agent | ✓ | ✓ | | | |
| Delete agent | ✓ | | | | |
| Create/update tool | ✓ | ✓ | | | |
| Import tool from GitLab/OpenAPI | ✓ | ✓ | | | |
| Create/update workflow draft | ✓ | ✓ | | | |
| Publish workflow | ✓ | ✓ | | | |
| Trigger workflow run | ✓ | ✓ | ✓ | | |
| Cancel workflow run | ✓ | ✓ | ✓ | | |
| View observation matrix | ✓ | ✓ | ✓ | ✓ | |
| View cost dashboard | ✓ | | | | |
| Read audit log | ✓ | | | | ✓ |
| Manage tenant config | ✓ | | | | |
| Manage users / roles | ✓ | | | | |

Enforcement is in a shared `authorize(action, resource)` helper called at the top of every handler. Unit tests assert every endpoint calls `authorize` before any data access.

## IAM (defense in depth)

### Tenant-scoped IAM

Each tenant has an IAM role `tenant-<tenant_id>-exec` with:

- `PrincipalTag/tenantId = <tenant_id>`
- Trust policy allowing only the handler Lambda's execution role to `sts:AssumeRole`
- Session duration 15 minutes
- Session tags propagated

### Condition keys on every DynamoDB access

All DynamoDB actions (`GetItem`, `Query`, `PutItem`, `UpdateItem`, `DeleteItem`, `BatchGetItem`, `BatchWriteItem`) are gated with:

```json
{
  "Condition": {
    "ForAllValues:StringEquals": {
      "dynamodb:LeadingKeys": ["${aws:PrincipalTag/tenantId}"]
    }
  }
}
```

This ensures that even if application code constructs a query with the wrong partition key, IAM rejects it. Tables whose partition key is not `tenant_id` (e.g., `test_sessions` keyed by `agent_id`) use a secondary mechanism: the agent ownership is verified via a `GetItem` on the `agents` table before any `test_sessions` read/write.

### Condition keys on S3

S3 object keys are prefixed with `tenants/<tenant_id>/...`; IAM policy restricts access via:

```json
{
  "Condition": {
    "StringLike": {
      "s3:prefix": ["tenants/${aws:PrincipalTag/tenantId}/*"]
    }
  }
}
```

### Condition keys on KMS

KMS CMK key policies grant `Decrypt` / `Encrypt` only to principals tagged `tenantId = <tenant_id>`.

## Encryption

### At rest

| Resource | Key |
|---|---|
| DynamoDB tables (all) | Per-tenant CMK where the table holds tenant data; shared CMK for `idempotency`, `ws_connections`, `token_revocation` |
| S3 buckets | Per-tenant CMK (SSE-KMS) |
| Secrets Manager | AWS-managed key (`aws/secretsmanager`) |
| CloudWatch Logs | Shared CMK; log retention 30 days |
| SQS queues | Shared CMK (message bodies encrypted) |

### Envelope encryption for env-var secrets

Workflow-level "secret" environment variables:

1. UI sends secret value over TLS to the API.
2. Handler calls `KMS.Encrypt` with the tenant's CMK; stores the ciphertext blob in DynamoDB.
3. API responses mask the value as `"********"`; retrieving the original requires a separate `reveal` endpoint (logged to audit) that decrypts on demand.
4. At execution, the step executor decrypts just-in-time; plaintext is never logged.

### In transit

All inter-service communication uses TLS 1.2 minimum. API Gateway enforces TLS 1.2+. VPC endpoints used for DynamoDB / S3 / KMS / Secrets Manager to keep traffic off the public internet.

## Secrets Manager Usage

- **Tool credentials** (GitLab PATs, third-party API keys): one secret per credential, named `tenants/<tenant_id>/tools/<tool_id>/<credential_name>`. Rotation policy: 90 days for rotatable credentials; manual rotation notice otherwise.
- **HTTP Request node auth**: references a Secrets Manager ARN, not raw tokens. Step executor resolves the secret at invocation.
- **Never store secrets in DynamoDB** except the envelope-encrypted env-var secrets described above.

## Code Node Isolation

See `tech-stack.md` → Code Node Sandboxing. Security-relevant constraints:

- Per-tenant Lambda with an empty IAM role (logs only).
- 30-second execution limit.
- Outbound network restricted to a tenant-declared domain allowlist via VPC + NAT.
- No access to parent Lambda's environment variables.
- Output size capped at 1 MB to prevent log-flooding.

## Audit Log

Every control-plane mutation writes to the `audit_log` DynamoDB table:

- Partition: `tenant_id`, Sort: `timestamp#event_id`
- Fields: `actor_id`, `actor_type` (human | service | api_key), `action`, `resource_type`, `resource_id`, `before_hash`, `after_hash`, `source_ip`, `user_agent`, `request_id`
- No `UpdateItem` or `DeleteItem` permission on this table for any application role.
- Daily export to S3 with object-lock (compliance mode, 7-year retention).

Readable actions (list/get) are **not** audit-logged by default to avoid noise; they are captured in CloudWatch Logs for forensic reconstruction.

## WebSocket & Streaming Security

- WebSocket connect requires JWT in query string; Lambda authorizer validates before `$connect`.
- Connection registered with `(tenant_id, connection_id)` in `ws_connections` table.
- Outgoing messages checked against the connection's `tenant_id` — no cross-tenant broadcast ever.
- Lambda Function URLs for streaming use IAM auth; signed requests from the SPA via a short-lived STS token obtained through `/auth/stream-credentials`.

## Rate Limiting & Quotas

Per tenant (configurable in `config` table; defaults shown):

| Limit | Default | Enforcement |
|---|---|---|
| API requests per minute | 600 | API Gateway usage plan |
| Concurrent workflow runs | 10 | Pre-invocation check against `workflow_runs` |
| Max steps per workflow run | 50 | Step executor check after each node |
| Max wall time per run | 20 min | Step executor check after each node |
| Input/output tokens per day | 1,000,000 | Pre-invocation check against `token_aggregates` |
| Code-node executions per hour | 500 | Pre-invocation check |

Breach returns HTTP 429 with a `Retry-After` header and a structured error body.

## Secure SDLC

- Dependency scanning (GitLab dependency scanner) on every pipeline run.
- Secret scanning (gitleaks) on every commit.
- Static analysis (bandit for Python, ESLint security plugin for TypeScript) required to pass before merge.
- Container / Lambda image scanning via ECR on publish.
- Threat-model review required for any new node type or external integration.
- Pen test annually and on major feature launches.

## Compliance Posture

Design-level compatibility with SOC 2 Type II and ISO 27001 controls. Formal certification is out of scope for the initial release. Specific controls captured per phase in the roadmap.

## References

- [`mission.md`](./mission.md) — NFRs, success criteria
- [`tech-stack.md`](./tech-stack.md) — service selection and Code-node sandboxing
- [`roadmap.md`](./roadmap.md) — phase-by-phase security deliverables
