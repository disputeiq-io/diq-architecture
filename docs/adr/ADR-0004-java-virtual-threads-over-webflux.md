# ADR-0004: Java Virtual Threads over Reactive WebFlux

- **Status**: Accepted
- **Date**: 2026-11-18

## Context

DisputeIQ microservices are overwhelmingly I/O-bound: LLM inference calls take 1-30 seconds, hybrid RAG queries combine `pgvector` HNSW search and Postgres full-text search, and document extraction streams files from MinIO S3. We need high concurrency without sacrificing code readability, stack-trace debuggability, or standard Spring MVC/JDBC tooling.

## Decision

Standardize on **Java 21+ Virtual Threads (Project Loom)** across all backend services:

1. Enable `spring.threads.virtual.enabled=true` across Spring Boot services and use **Spring Cloud Gateway Server MVC** (servlet-based) on virtual threads rather than Netty/WebFlux.
2. Perform parallel I/O fan-out (e.g., dense + sparse retrieval) via `Executors.newVirtualThreadPerTaskExecutor()` with explicit timeouts.
3. Prohibit `java.lang.ThreadLocal` via Checkstyle (`IllegalType`) and ArchUnit; use **`ScopedValue` (`TenantContext`)** with explicit child-task wrapping (`TenantAware.wrap(...)`) so tenant identity never leaks across pooled or spawned tasks.
4. Bound downstream concurrency (LLM APIs, JDBC pools) explicitly with `Semaphore` bulkheads and sized Hikari connection pools.

## Consequences

- **Positive**: Imperative, readable code with clear stack traces, full compatibility with blocking JDBC/JPA/Flyway/Testcontainers, and high concurrency under slow I/O.
- **Negative**: Virtual threads do not accelerate CPU-bound parsing; downstream connection pools become the primary bottleneck if unguarded.
- **Mitigation**: Bulkhead semaphores per tenant and load benchmarks (`k6`) verifying pool saturation behavior.

## Alternatives Considered

- **Spring WebFlux / Reactor**: High concurrency, but complicates debugging, requires R2DBC instead of standard JPA/JDBC ecosystem, and introduces steep cognitive overhead across the team.
