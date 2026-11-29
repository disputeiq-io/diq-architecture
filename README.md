# diq-architecture

System architecture documentation, C4 diagrams, and Architecture Decision Records (ADRs) for the **DisputeIQ** platform (`mkdocs.yml`).

## Architecture Documentation

- [`docs/index.md`](docs/index.md): Architecture overview.
- [`docs/c4-context.md`](docs/c4-context.md): Level 1 C4 system context diagram.
- [`docs/c4-containers.md`](docs/c4-containers.md): Level 2 C4 container topology across services, databases, Kafka, and gateway.

## Architecture Decision Records (ADRs)

- [`ADR-0001`](docs/adr/ADR-0001-polyrepo-architecture.md): Polyrepo architecture across DisputeIQ services and platform tooling.
- [`ADR-0002`](docs/adr/ADR-0002-gitops-applicationsets-and-kargo.md): GitOps ApplicationSets and Kargo promotion.
- [`ADR-0003`](docs/adr/ADR-0003-istio-ambient-mesh-mtls.md): Istio ambient mesh strict mTLS.
- [`ADR-0004`](docs/adr/ADR-0004-java-virtual-threads-over-webflux.md): Java 21 Virtual Threads over WebFlux.
- [`ADR-0005`](docs/adr/ADR-0005-pooled-multi-tenancy-with-postgres-rls.md): Pooled multi-tenancy with PostgreSQL Row-Level Security (RLS).
- [`ADR-0006`](docs/adr/ADR-0006-layered-idempotency-strategy.md): Layered idempotency strategy.
- [`ADR-0007`](docs/adr/ADR-0007-transactional-outbox-and-inbox-deduplication.md): Transactional outbox and inbox deduplication.
- [`ADR-0008`](docs/adr/ADR-0008-hybrid-rag-and-agentic-triage-graph.md): Hybrid RAG (`pgvector` + FTS + RRF) and agentic triage graph.
