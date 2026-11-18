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
    Kafka[("Apache Kafka KRaft + Apicurio Registry")]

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
    AgentSvc --> PG
    AgentSvc -->|"mTLS REST (Hybrid RAG)"| KnowledgeSvc

    DisputeSvc <-->|"Outbox / Inbox (mTLS)"| Kafka
    DocSvc <-->|"Outbox / Inbox (mTLS)"| Kafka
    AgentSvc <-->|"Checkpointed Events (mTLS)"| Kafka
    KnowledgeSvc <-->|"Ingestion / Precedents (mTLS)"| Kafka
    NotifSvc <--|"Consume Updates"| Kafka
```

## Service Ports & Ownership (Local & Mesh Baseline)

| Service | Default Port | Database / Store | Owned Domain |
|---|---|---|---|
| `diq-gateway` | 8080 | Redis / Valkey | Edge routing, tenant claim resolution, rate limiting, idempotency |
| `diq-tenant-service` | 8081 | `tenant_db` | Organizations, plans, LLM budgets, feature flags |
| `diq-dispute-service` | 8082 | `dispute_db` (RLS) | Dispute aggregate, state machine, SLA deadlines, outbox |
| `diq-document-service` | 8083 | `doc_db` + MinIO | Presigned evidence uploads, parsing, structured IDP extraction |
| `diq-knowledge-service` | 8084 | `knowledge_db` (`pgvector`, RLS) | Rulebook/policy/precedent ingestion & hybrid RAG search |
| `diq-agent-service` | 8085 | `agent_db` | LangGraph4j triage/drafting state graph, tools, Case Copilot |
| `diq-notification-service` | 8086 | Redis fan-out | Live SSE timeline updates and SLA warning alerts |
| `diq-network-simulator` | 8087 | In-memory / Config | At-least-once dispute simulator for idempotency & chaos tests |
| `diq-web` | 5173 | Browser storage (none sensitive) | Analyst triage console, diff draft editor, Copilot |
