# DisputeIQ Architecture

**DisputeIQ** is a multi-tenant, event-driven SaaS platform for card issuers and acquirers to
triage, investigate, and resolve payment disputes (chargebacks) with GenAI-assisted evidence
analysis and Retrieval-Augmented Generation (RAG).

## Core Architectural Pillars

1. **Multi-Tenant Isolation**: Keycloak JWT `tenant_id` claim resolved at `diq-gateway`, carried in-process via `ScopedValue` (`TenantContext`), enforced in PostgreSQL via Row-Level Security (`FORCE ROW LEVEL SECURITY`), prefixed in S3 evidence buckets, and filtered in `pgvector` queries.
2. **Zero-Trust Networking**: Kubernetes + Istio ambient mesh (`PeerAuthentication` `STRICT`), SPIFFE identity `AuthorizationPolicy` rules, Strimzi Kafka mTLS + ACLs, and dedicated LLM egress gateway.
3. **Reliability & Idempotency**: Three-layer idempotency (`Idempotency-Key` in Redis at gateway, unique `(tenant_id, idempotency_key)` constraint in Postgres, consumer `processed_event` inbox + transactional outbox).
4. **Java Virtual Threads**: `spring.threads.virtual.enabled=true` and `Executors.newVirtualThreadPerTaskExecutor()` for I/O-bound LLM calls, hybrid vector/FTS retrieval, and S3 operations without reactive stack complexity.
5. **Responsible GenAI**: Synthetic rulebook only, PAN/PII redaction prior to embedding/LLM calls, groundedness & citation checks, LangGraph4j human-in-the-loop interrupts, and CI eval gates.
