# DisputeIQ Architecture

**DisputeIQ** is a vendor-neutral, multi-tenant, event-driven SaaS platform for card issuers and
acquirers to triage, investigate, and resolve payment disputes (chargebacks) with GenAI-assisted
evidence analysis, Retrieval-Augmented Generation (RAG), and a synthetic `CardNet` rulebook
(`RULE-CN-*`, `CN-DEMO-2026-*`, `cardnet-packet-1.0`).

## Core Architectural Pillars

1. **Multi-Tenant Isolation & RBAC**: Keycloak OIDC PKCE JWT `tenant_id` and role claims resolved at `diq-gateway`, carried in-process via `ScopedValue` (`TenantContext`), enforced in PostgreSQL via Row-Level Security (`FORCE ROW LEVEL SECURITY`), prefixed in MinIO/S3 evidence buckets, and filtered in `pgvector` queries.
2. **Zero-Trust Mesh & GitOps**: Kubernetes + Istio Ambient mesh (`PeerAuthentication` `STRICT`), SPIFFE `AuthorizationPolicy` rules across all 9 services, Strimzi KRaft Kafka, a full 9-service `diq-stack` umbrella chart for local/kind, and `dev`/`staging`/`prod` Argo CD `ApplicationSets` with `Kargo` freight promotion.
3. **Live KRaft Kafka Outbox & Layered Idempotency**: Three-layer idempotency (`Idempotency-Key` in Redis at gateway, unique `(tenant_id, idempotency_key)` in Postgres, consumer `processed_event` inbox) paired with a live KRaft Apache Kafka (`apache/kafka:3.9.0` local / Strimzi KRaft in GitOps) transactional outbox relay (`dispute-svc -> Kafka -> notification-svc -> SSE`) and DLQ replay.
4. **Java Virtual Threads**: `spring.threads.virtual.enabled=true` and `Executors.newVirtualThreadPerTaskExecutor()` for I/O-bound LLM calls, hybrid vector/FTS retrieval, and S3 operations without reactive stack complexity.
5. **Responsible GenAI & Optional Model Adapters**: Optional OpenAI and Ollama LLM/embedding adapters in `diq-agent-service` and `diq-knowledge-service` with mandatory pre-egress `PiiRedactor` scrubbing, `TenantTokenBudget` enforcement, `GroundednessJudge` fail-safe deterministic fallback, HITL `recommendation_reviews`, and CI eval gates.
6. **Production Analyst Capabilities (P0–P2)**: Keyset cursor pagination, presigned binary upload + PAN-safe OCR, bulk triage with SLA countdown badges, `CardNet` reason-code evidence checklist, `cardnet-packet-1.0` JSON/PDF packet export, per-tenant recovery analytics, Tilt `live_update`, and QA tenant cleanup.
