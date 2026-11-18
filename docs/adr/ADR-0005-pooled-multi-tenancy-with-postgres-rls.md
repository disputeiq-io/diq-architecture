# ADR-0005: Pooled Multi-Tenancy with PostgreSQL Row-Level Security

- **Status**: Accepted
- **Date**: 2026-11-18

## Context

DisputeIQ serves multiple card issuers and acquirers (tenants) in a shared SaaS deployment. Cross-tenant data leakage is a regulatory and contractual failure, yet provisioning an isolated database cluster per small/medium tenant inflates operational overhead.

## Decision

Adopt a **pooled multi-tenancy model backed by PostgreSQL Row-Level Security (RLS)** and defense in depth across all layers:

1. **Identity & Edge**: Keycloak issues JWTs carrying `tenant_id`. `diq-gateway` strips any inbound `X-Tenant-Id` header, resolves `TenantId` from the verified JWT claim, and applies per-tenant rate limits (`TenantRateLimiter`).
2. **Application Scope**: Bind `TenantContext` via Java 21 `ScopedValue` (never `ThreadLocal`) and explicitly propagate across virtual-thread fan-out via `TenantAware.wrap(...)`.
3. **Database Enforcement**: Every tenant-owned table includes `tenant_id UUID NOT NULL`, an index leading with `tenant_id`, `ENABLE ROW LEVEL SECURITY`, and `FORCE ROW LEVEL SECURITY` using `current_setting('app.tenant_id', true)::uuid`. The application DB role (`diq_app`) has `NOBYPASSRLS`.
4. **Global Rules**: Shared card-network rulebooks use `TenantId.GLOBAL` (`00000000-0000-0000-0000-000000000000`), readable across tenants and writable only by platform admins.
5. **Silo Upgrade Path**: Enterprise tenants requiring physical isolation can be routed to dedicated database schemas/instances without changing domain logic.

## Consequences

- **Positive**: Strong database-level blast-radius containment even if a repository query forgets a `WHERE tenant_id = ...` clause; low cost per tenant.
- **Negative**: Connection pools require transaction-scoped `set_config('app.tenant_id', :tenantId, true)` so pooled connections never retain stale settings.

## Alternatives Considered

- **Database-per-tenant**: Strong physical isolation, higher baseline cost and migration fan-out complexity; retained as a future enterprise silo tier.
- **Application-only filtering**: Single missed SQL `WHERE` predicate exposes another tenant's rows.
