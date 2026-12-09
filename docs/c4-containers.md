# C4 Level 2 — Container Architecture

```mermaid
flowchart TB
    Web["diq-web (React 19 + TS SPA)"]
    Sim["diq-network-simulator (B2B Retry Feed)"]
    Ingress["Istio Ingress Gateway (TLS + JWT RequestAuth)"]
    Gateway["diq-gateway (Spring Cloud Gateway MVC on Virtual Threads)"]
    Redis[("Redis / Valkey (Idempotency + Rate Limit)")]

    TenantSvc["diq-tenant-service"]
    DisputeSvc["diq-dispute-service"]
    DocSvc["diq-document-service"]
    KnowledgeSvc["diq-knowledge-service"]
    AgentSvc["diq-agent-service (LangGraph4j + Spring AI)"]
    NotifSvc["diq-notification-service (SSE)"]

    PG[("PostgreSQL 17 + pgvector (RLS)")]
    MinIO[("MinIO S3 Evidence Store")]
    Kafka[("Apache Kafka KRaft (3.9.0 local / Strimzi GitOps)")]
    LLM[("Optional OpenAI / Ollama Adapters (+ Deterministic Fallback)")]

    Web -->|HTTPS| Ingress
    Sim -->|HTTPS| Ingress
    Ingress -->|mTLS| Gateway
    Gateway --> Redis
    Gateway -->|mTLS| TenantSvc
    Gateway -->|mTLS| DisputeSvc
    Gateway -->|mTLS| DocSvc
    Gateway -->|mTLS| KnowledgeSvc
    Gateway -->|mTLS| AgentSvc
    Gateway -->|"mTLS (SSE)"| NotifSvc

    TenantSvc --> PG
    DisputeSvc --> PG
    DocSvc --> PG
    DocSvc --> MinIO
    KnowledgeSvc --> PG
    KnowledgeSvc -->|"Pre-scrubbed Embeddings"| LLM
    AgentSvc --> PG
    AgentSvc -->|"mTLS REST (Hybrid RAG)"| KnowledgeSvc
    AgentSvc -->|"Pre-scrubbed Prompts + Judge Fallback"| LLM

    DisputeSvc -->|"Transactional Outbox Relay"| Kafka
    DocSvc <-->|"Outbox / Inbox"| Kafka
    AgentSvc <-->|"Checkpointed Events"| Kafka
    KnowledgeSvc <-->|"Ingestion / Precedents"| Kafka
    Kafka -->|"Inbox Dedupe -> SSE"| NotifSvc
```

## Service Ports & Ownership (Local & Mesh Baseline)

| Service | Default Port | Database / Store | Owned Domain |
|---|---|---|---|
| `diq-gateway` | 8080 | Redis / Valkey | Edge routing, Keycloak OIDC JWT + RBAC, tenant resolution, rate limiting, idempotency |
| `diq-tenant-service` | 8081 | `tenant_db` | Organizations, plans, LLM budgets, QA tenant, feature flags |
| `diq-dispute-service` | 8082 | `dispute_db` (RLS) | Dispute aggregate, state machine, keyset pagination, analytics, bulk transitions, outbox relay |
| `diq-document-service` | 8083 | `doc_db` + MinIO | Presigned binary uploads (PDF/PNG/JPEG), Tika/OCR parsing, PAN/PII redaction |
| `diq-knowledge-service` | 8084 | `knowledge_db` (`pgvector`, RLS) | `CardNet` (`RULE-CN-*`) & playbook ingestion, optional OpenAI/Ollama embeddings, hybrid RAG search |
| `diq-agent-service` | 8085 | `agent_db` | LangGraph4j triage/drafting, Case Copilot SSE, HITL `recommendation_reviews`, optional OpenAI/Ollama LLM + evals |
| `diq-notification-service` | 8086 | Redis fan-out | Kafka consumer (`InboxDeduplicator`), DLQ replay, live SSE timeline & SLA alerts |
| `diq-network-simulator` | 8087 | In-memory / Config | At-least-once `CN-DEMO-2026-*` duplicate-storm simulator for idempotency & chaos tests |
| `diq-web` | 5173 | Browser storage (none sensitive) | Analyst triage console, RBAC/PKCE login, evidence checklist, `cardnet-packet-1.0` export, analytics, Copilot |

## Event Backbone, AI Adapters & GitOps Topology

- **Live KRaft Event Relay**: `diq-dispute-service` writes domain mutations and `outbox_event` rows atomically in PostgreSQL and relays events through Apache Kafka KRaft (`apache/kafka:3.9.0` in local Compose; Strimzi KRaft in GitOps) to `diq-notification-service`, which deduplicates via `InboxDeduplicator` and streams live updates over SSE.
- **Optional OpenAI / Ollama Adapters**: `diq-agent-service` (triage & Case Copilot) and `diq-knowledge-service` (embeddings) support optional OpenAI and Ollama providers with mandatory pre-egress `PiiRedactor` scrubbing, `TenantTokenBudget` enforcement, and deterministic `GroundednessJudge` fail-safe fallback.
- **GitOps & Zero-Trust Mesh**: `diq-gitops` packages all 9 services in the `charts/diq-stack` umbrella chart for local/kind installs, manages `dev`/`staging`/`prod` environments via Argo CD `ApplicationSets` and `Kargo` freight promotion, and enforces Istio Ambient `STRICT` mTLS with SPIFFE `AuthorizationPolicy` rules across all services.

## Implemented P0–P2 Platform Capabilities

- **Core Readiness (P0)**: Keyset cursor pagination on `GET /api/v1/disputes`, PostgreSQL-persisted HITL `recommendation_reviews` with RLS, Keycloak OIDC PKCE login + role-based guards (`DISPUTE_ANALYST` / `DISPUTE_SUPERVISOR`), and presigned MinIO/S3 binary upload with async PAN-safe OCR.
- **Analyst UX & AI (P1)**: Sortable triage queue with `< 24h`/`< 72h`/`Expired` SLA badges and bulk transitions, `CardNet` reason-code evidence completeness checklist (`RULE-CN-10.4-CE30`, `RULE-CN-13.1-POD`, `RULE-CN-12.6-DUP`, `RULE-CN-13.7-CANCEL`), HITL feedback promotion to golden evals, vendor-neutral `cardnet-packet-1.0` JSON/PDF representment packet export, and theme/keyboard shortcuts.
- **Platform & DX (P2)**: `diq-infra/Tiltfile` Kubernetes `live_update` inner loop, per-tenant recovery & LLM cost analytics dashboard, and isolated QA tenant (`tenant_e2e`) cleanup automation.
