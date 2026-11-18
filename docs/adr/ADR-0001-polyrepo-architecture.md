# ADR-0001: Polyrepo Architecture with Centralized Standards

- **Status**: Accepted
- **Date**: 2026-11-18

## Context

DisputeIQ comprises 8 backend services, 1 frontend application, shared platform starters, Avro event contracts, Helm library templates, GitOps manifests, and infrastructure definitions. Enterprise payment engineering teams often operate independent service repositories with autonomous release cadences while enforcing uniform security, code quality, and contract compatibility rules.

## Decision

Adopt a **polyrepo structure** under the `disputeiq-platform` organization where each microservice, shared library, schema package, and infrastructure unit resides in its own repository, anchored by central governance tooling:

1. `diq-standards`: Single source of truth for Checkstyle, ESLint, Prettier, Commitlint, Lefthook, Renovate presets, and the synced `disputeiq-engineering` AI `SKILL.md`.
2. `diq-org-github` (`.github`): Org-level reusable GitHub Actions workflows (`java-service.yml`, `web-app.yml`, `helm-chart.yml`).
3. `diq-platform-libs`: Versioned Maven `diq-parent` POM, `diq-build-config`, and Spring Boot starters (`diq-common-starter`, plus tenancy/idempotency/outbox/AI starters in subsequent phases).
4. `diq-event-schemas`: Versioned Avro contracts checked for `BACKWARD` compatibility before publication.

## Consequences

- **Positive**: Independent CI/CD pipelines, clear service ownership (`CODEOWNERS`, `catalog-info.yaml`), strict bounded-context boundaries, and realistic enterprise polyrepo workflows.
- **Negative**: Cross-cutting upgrades require dependency bumps across repositories.
- **Mitigation**: Automated Renovate grouping, `diq-parent` inheritance, and a strict expand-migrate-contract protocol for schema changes.

## Alternatives Considered

- **Monorepo (Maven reactor + Turborepo)**: Simpler local cross-service refactoring, but weakens service isolation, couples release lifecycles, and hides contract-evolution discipline.
