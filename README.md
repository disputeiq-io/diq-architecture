# diq-architecture

System architecture documentation, C4 diagrams, and Architecture Decision Records (ADRs) for the vendor-neutral **DisputeIQ** platform (`mkdocs.yml`, synthetic `CardNet` rulebook `RULE-CN-*`, `CN-DEMO-2026-*`, `cardnet-packet-1.0`).

## Platform Highlights

- **Live KRaft Event Backbone**: Transactional outbox relay from `diq-dispute-service` through Apache Kafka KRaft (`apache/kafka:3.9.0` locally / Strimzi KRaft in GitOps) to `diq-notification-service` (`InboxDeduplicator` + DLQ replay) and live SSE streams.
- **Optional LLM & Embedding Adapters**: Configurable OpenAI and Ollama adapters in `diq-agent-service` and `diq-knowledge-service` with mandatory pre-egress `PiiRedactor` scrubbing and deterministic `GroundednessJudge` fail-safe fallback.
- **9-Service GitOps & Zero-Trust Mesh**: Full 9-service `diq-stack` Helm umbrella chart (local/kind), Argo CD `ApplicationSets` across `dev`/`staging`/`prod`, `Kargo` freight promotion, and Istio Ambient `STRICT` mTLS with SPIFFE `AuthorizationPolicy` rules across all services.
- **Complete P0–P2 Capabilities**: Keyset cursor pagination, persisted HITL `recommendation_reviews`, Keycloak PKCE + RBAC, presigned binary upload + PAN-safe OCR, bulk triage & SLA badges, `CardNet` evidence checklist, `cardnet-packet-1.0` PDF/JSON export, recovery & AI cost analytics, Tilt `live_update`, and `tenant_e2e` cleanup.

## Architecture Documentation

- [`docs/index.md`](docs/index.md): Architecture overview.
- [`docs/c4-context.md`](docs/c4-context.md): Level 1 C4 system context diagram.
- [`docs/c4-containers.md`](docs/c4-containers.md): Level 2 C4 container topology across services, databases, Kafka, LLM adapters, and gateway.

## Architecture Decision Records (ADRs)

- [`ADR-0001`](docs/adr/ADR-0001-polyrepo-architecture.md): Polyrepo architecture across DisputeIQ services and platform tooling.
- [`ADR-0002`](docs/adr/ADR-0002-gitops-applicationsets-and-kargo.md): GitOps ApplicationSets, 9-service `diq-stack`, and Kargo promotion.
- [`ADR-0003`](docs/adr/ADR-0003-istio-ambient-mesh-mtls.md): Istio ambient mesh strict mTLS and SPIFFE authorization.
- [`ADR-0004`](docs/adr/ADR-0004-java-virtual-threads-over-webflux.md): Java 21+ Virtual Threads over WebFlux.
- [`ADR-0005`](docs/adr/ADR-0005-pooled-multi-tenancy-with-postgres-rls.md): Pooled multi-tenancy with PostgreSQL Row-Level Security (RLS).
- [`ADR-0006`](docs/adr/ADR-0006-layered-idempotency-strategy.md): Layered idempotency strategy.
- [`ADR-0007`](docs/adr/ADR-0007-transactional-outbox-and-inbox-deduplication.md): Live KRaft Kafka transactional outbox relay, inbox deduplication, and PII redaction.
- [`ADR-0008`](docs/adr/ADR-0008-hybrid-rag-and-agentic-triage-graph.md): Hybrid RAG (`pgvector` + FTS + RRF), optional OpenAI/Ollama adapters, and agentic triage graph.
