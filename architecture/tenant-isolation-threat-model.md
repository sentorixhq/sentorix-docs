# Sentorix — Multi-Tenant Credential Isolation Threat Model

## 1. Overview & Context

Sentorix is a network-layer AI Governance Gateway proxy. It intercept prompts, scans for PII, applies compliance policies, and forwards redacted inputs to third-party LLMs (OpenAI, Anthropic, AWS Bedrock).

Because Sentorix handles API credentials and compliance logs for multiple corporate customers, **tenant isolation is the primary security boundary of the product**. A failure in this boundary (e.g. cross-tenant log bleed, credential exposure, or prompt leakage) would be a catastrophic security incident.

This threat model outlines the current security architecture, maps threat vectors, and details specific mitigation controls required to defend against isolation breaches.

---

## 2. Current Tenant Isolation Architecture

Sentorix enforces multi-tenant isolation at several distinct layers of the stack:

```
┌────────────────────────────────────────────────────────┐
│                      Client App                        │
│                 X-Sentorix-API-Key                     │
└──────────────────────────┬─────────────────────────────┘
                           │
                           ▼
┌────────────────────────────────────────────────────────┐
│              ALB / API Authentication                  │
│  - Gateway matches API Key to Tenant ID in database.  │
│  - Request context gets tagged with Tenant ID.         │
└──────────────────────────┬─────────────────────────────┘
                           │
                           ▼
┌────────────────────────────────────────────────────────┐
│             ECS Fargate Task Context                   │
│  - In-process Presidio NER scans text.                 │
│  - Strict memory scoping: no multi-tenant state.       │
└────────────────────────┬───────────────────┬───────────┘
                         │                   │
                         ▼ (Sync)            ▼ (Async)
┌──────────────────────────┐       ┌─────────────────────┐
│       LLM Forward        │       │  SQS Audit Queue    │
│  - Fetch tenant API key  │       │  - Publish event    │
│    from Secrets Manager. │       │    with Tenant ID   │
└──────────────────────────┘       └─────────┬───────────┘
                                             │
                                             ▼
                                   ┌─────────────────────┐
                                   │  Lambda Processor   │
                                   └────┬───────────┬────┘
                                        │           │
                                        ▼           ▼
                                   ┌─────────┐ ┌─────────┐
                                   │S3 Bucket│ │DynamoDB │
                                   │ (Tenant │ │ (Tenant │
                                   │ Prefix) │ │ Keyed)  │
                                   └─────────┘ └─────────┘
```

* **Authentication & Mapping**: Incoming requests must present an `X-Sentorix-API-Key`. The gateway matches this key to a specific `tenant_id`. All subsequent steps are executed under the logical scope of this `tenant_id`.
* **Execution Context Isolation**: Presidio PII scanning and policy evaluation are done **in-process** using memory-resident variables. No request data is persisted locally in the container filesystem. Each ECS Fargate container runs statelessly.
* **Credential Isolation**: Customer API keys for LLM providers (e.g., OpenAI, Anthropic) are retrieved from AWS Secrets Manager. Secrets are scoped with regional paths, and the ECS task IAM role determines access permissions.
* **Audit Pipeline Separation**: Asynchronous audit logging publishes events to SQS. The event object explicitly carries the `tenant_id`. The Lambda worker writes logs to:
  - **S3**: Files are saved under partition prefix `s3://sentorix-audit-logs/{tenant-id}/year/month/day/{request-id}.json`.
  - **DynamoDB**: Partition Key (Hash Key) is `tenant_id`, and Sort Key is `timestamp`. This enforces strict partition index-level boundaries for dashboard queries.

---

## 3. Threat Matrix & Mitigation Analysis

The table below outlines key threat scenarios and their active/proposed mitigations.

| Threat Reference | Threat Vector | Target | Severity | Active Mitigations | Proposed Enhancements |
|---|---|---|---|---|---|
| **T-01** | **Cross-Tenant Credential Leakage**<br>An attacker accesses database parameters or memory context and gains access to another tenant's LLM credentials. | Secrets Manager | Critical | Secrets are retrieved at startup or dynamically per request using the logical `tenant_id` mapping. The ECS task role is constrained to the `sentorix/*` secrets namespace. | Implement regional Secrets Manager CMKs (Customer Managed Keys) so each tenant's credentials are encrypted with a tenant-controlled KMS key. |
| **T-02** | **Noisy-Neighbor Resource Exhaustion**<br>One tenant floods the gateway with requests, causing exhaustion of shared ECS tasks or LLM provider rate limits. | ALB / ECS compute | High | Stateless ECS tasks scale horizontally via auto-scaling policies based on CPU utilization. API-level rate limits are applied per API-key. | Migrate the in-memory rate limiter to a shared, high-performance Redis cluster to coordinate limits across ECS instances. |
| **T-03** | **Data Leakage in Memory**<br>Concurrent threads in the gateway share variables or cache, leading to client A's prompt being sent to client B's LLM endpoint. | Python runtime context | Critical | Request scopes are bound strictly to local coroutine execution scopes. `asyncio` context prevents shared-state leaks. Presidio runs on encapsulated data. | Add runtime audit checks and write strict unit tests that simulate concurrent requests for multiple tenants to verify memory safety. |
| **T-04** | **Audit Trail Bleed-Over**<br>A tenant queries logs via the dashboard and receives another tenant's audit trail. | DynamoDB / S3 | High | DynamoDB queries from the dashboard must specify the `tenant_id` Partition Key. S3 listings are scoped by `tenant_id` prefix. | Enforce Fine-Grained Access Control (FGAC) / Row-Level Security (RLS) on DynamoDB via IAM policies to prevent query execution without matching tenant IAM claims. |
| **T-05** | **Man-in-the-Middle Log Snooping**<br>Logs in SQS transit or storage are intercepted. | SQS / S3 | Medium | SQS and S3 enforce TLS in transit. S3 bucket encryption is set to AES-256. S3 Object Lock prevents modifications. | Enable SQS Server-Side Encryption (SSE) using AWS KMS. |

---

## 4. Short-Term Remediation Action Items

To harden the multi-tenant isolation model before onboarding the first paying customer:

1. **Redis Rate Limiting**: Implement a distributed Redis-based rate-limiter (Issue 3 in known issues) to enforce strict, unbypassable per-tenant rate limits.
2. **KMS KMS Encryption**: Transition to KMS customer-managed keys (CMK) for the SQS queue and S3 bucket to ensure data is encrypted on a per-tenant key configuration.
3. **Partition Key Enforcement**: Ensure all backend endpoints reading from DynamoDB validate user IAM claims to enforce strict partition isolation.
