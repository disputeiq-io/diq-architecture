# ADR-0006: Layered Idempotency Strategy

- **Status**: Accepted
- **Date**: 2026-11-18

## Context

Card-network feeds, webhook callbacks, and analyst retries routinely deliver duplicate `POST`/`PATCH` requests. In dispute processing, creating duplicate dispute cases causes duplicate provisional credits and direct financial loss.

## Decision

Enforce idempotency at **three complementary layers**:

1. **Layer 1 — Edge Gateway (`Idempotency-Key` + SHA-256 Fingerprint)**:
   - Clients provide `Idempotency-Key` on mutating calls.
   - `IdempotencyStore` claims `(tenantId, key)` atomically with a 30s in-flight lease and SHA-256 request fingerprint (`method + path + body`).
   - Concurrent duplicate while in-flight returns `409 Conflict` with `Retry-After: 1`.
   - Same key with a different payload returns `422 Unprocessable Entity` (`ProblemDetail`).
   - Completed `2xx`/`4xx` responses are cached and replayed with `Idempotent-Replayed: true`. `5xx` responses release the key so callers can retry safely.
2. **Layer 2 — Service Database Transaction**:
   - `dispute_case` enforces `UNIQUE (tenant_id, idempotency_key)` in the same SQL transaction as the case insert, catching gateway lease expiry or internal retries.
3. **Layer 3 — Event Consumers (Phase 3+)**:
   - Transactional outbox paired with consumer `processed_event(consumer, event_id)` inbox deduplication yields effectively-once side effects.

## Consequences

- **Positive**: Safe client retries under network flakiness and 10x duplicate-delivery storms produce exactly one domain record.
- **Negative**: Gateway must store bounded idempotency records with TTL cleanup (Redis in production, `ConcurrentHashMap` in local profile/unit tests).

## Alternatives Considered

- **Gateway-only idempotency**: Vulnerable if the gateway crashes after downstream DB commit or if a lease expires while a slow request is still running.
