# ADR-0002: GitOps Strategy with ApplicationSets, Per-Service OCI Charts, and Kargo

- **Status**: Accepted
- **Date**: 2026-11-18

## Context

Deploying a microservice platform across `dev`, `staging`, and `prod` environments requires clear visibility of deployed versions, safe rollback of individual failing services, and automated promotion gates (including AI evaluation gates and canary metrics).

## Decision

Use a centralized GitOps repository (`diq-gitops`) combining:

1. **Argo CD `ApplicationSets`** scanning `envs/<env>/apps/*.yaml` (`dev`, `staging`, `prod`) release manifests to generate independent `Application` resources across all 9 services.
2. **Per-service OCI Helm charts** pushed to `ghcr.io/disputeiq-io/charts`, built atop a shared `diq-helm-library` chart for uniform probes, PDBs, restricted Pod Security Standards, and Istio Ambient `AuthorizationPolicy` rules per service.
3. **Kargo** (`Warehouse`, `Stage`, `PromotionTask`) to promote verified freight (`dev` -> `staging` -> `prod`) through Git commits/PRs.
4. **Argo Rollouts** with Prometheus + Istio traffic-splitting canary analysis for progressive delivery.
5. Maintain a full **9-service `charts/diq-stack` umbrella chart** (all 8 backend services plus `diq-web`) for single-command local/kind installs alongside Strimzi KRaft Kafka and Istio Ambient `STRICT` mTLS policies.

## Consequences

- **Positive**: Small blast radius (each service syncs and rolls back independently), clean version auditability in `envs/<env>/apps/*.yaml`, and automated canary rollback on SLO regression.
- **Negative**: More moving parts than a pure umbrella chart.
- **Mitigation**: `diq-helm-library` eliminates duplicated Helm boilerplate across services.

## Alternatives Considered

- **Single Helm Umbrella Chart for all environments**: Couples every service into one Helm release; a failing migration hook in one service blocks deployment or rollback of unrelated services.
