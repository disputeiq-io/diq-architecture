# ADR-0007: Transactional Outbox, Consumer Inbox Deduplication & PAN/PII Redaction

- **Status**: Accepted
- **Date**: 2026-11-18

## Context

In DisputeIQ, domain state mutations (`dispute_case` creation/state transitions and evidence extraction) must emit Kafka events downstream to Drive notifications, RAG indexing, and agent workflows without dual-write anomalies. Writing to PostgreSQL and publishing directly to Kafka in the same request creates two failure modes:

1. Database commits while Kafka publish fails -> lost domain events.
2. Kafka publish succeeds before database rollback -> phantom events for non-existent cases.

Additionally, Kafka delivers at-least-once semantics, so downstream consumers such as `diq-notification-service` must remain idempotent under replay/redelivery, handle poison pills safely via Dead Letter Queues (DLQ), and enforce PCI-DSS hygiene by redacting cardholder PANs and PII before persisting extracted evidence text or publishing events.

## Decision

1. **Transactional Outbox & Live KRaft Kafka Relay (`outbox_event`)**:
   - Services that own PostgreSQL state (`diq-dispute-service`, `diq-document-service`) persist CloudEvents-compatible records (`event_id`, `tenant_id`, `aggregate_type`, `aggregate_id`, `event_type`, `topic`, `payload_json`, `status`, `created_at`) inside the **exact same `@Transactional` database commit** as the domain write.
   - `outbox_event` enforces tenant isolation via PostgreSQL Row-Level Security (`app.tenant_id`).
   - A live outbox relay publishes pending records to **KRaft Apache Kafka** (`apache/kafka:3.9.0` locally; Strimzi KRaft in GitOps clusters), driving `diq-dispute-service -> Kafka -> diq-notification-service -> SSE` real-time updates without ZooKeeper.
2. **Consumer Inbox Deduplication (`processed_event` / `InboxDeduplicator`)**:
   - `diq-notification-service` and downstream Kafka consumers record `(consumer_group, event_id)` atomically via `InboxDeduplicator.tryClaim(...)` before applying side effects (timeline updates, SSE fan-out). Duplicate redeliveries short-circuit cleanly with `DUPLICATE`.
3. **DLQ & Deterministic Replay**:
   - Transient or poison failures route to `<topic>.dlq` / `DeadLetterQueueStore` preserving `dlqId`, `tenantId`, `originalTopic`, `eventId`, `payloadJson`, and failure reason so operators can inspect and replay deterministically without corrupting timelines.
4. **Avro Contract Registry (`diq-event-schemas`)**:
   - Canonical `.avsc` schemas and Java contracts live in `io.disputeiq:diq-event-schemas`, keeping topic names (`dispute.case.filed.v1`, `dispute.case.state-changed.v1`, `document.evidence.presigned.v1`, `document.evidence.extracted.v1`) and CloudEvent headers consistent across producers and consumers.
5. **Pre-Persistence PAN/PII Redaction (`PiiRedactor`)**:
   - Structured IDP extraction passes raw OCR/receipt text through Luhn-validated PAN masking (`****-****-****-<last4>`), email masking, and phone masking before indexing or emitting `document.evidence.extracted.v1`.

## Consequences

- **Positive**: Zero dual-write drift; safe at-least-once redelivery; repeatable DLQ replay; no unmasked PANs in PostgreSQL, Kafka, or SSE streams.
- **Negative**: Slightly higher schema/table footprint (`outbox_event`, `processed_event`) per stateful service and eventual delivery lag when polled asynchronously in deployed environments.

## Alternatives Considered

- **Direct `KafkaTemplate.send()` inside controllers**: Rejected because broker outages or transaction rollbacks cause silent event loss or phantom notifications.
- **Kafka Transactions across DB + Broker**: Rejected due to XA/2PC complexity and poor ergonomics with virtual-thread JDBC pools.
