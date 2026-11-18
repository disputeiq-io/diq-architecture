# ADR-0003: Istio Ambient Mode for Zero-Trust mTLS and L7 Authorization

- **Status**: Accepted
- **Date**: 2026-11-18

## Context

DisputeIQ handles sensitive financial dispute records and evidence documents across multiple tenants. Security requirements mandate encrypted service-to-service traffic (mTLS), cryptographic workload identity, and fine-grained method/path authorization (for instance, preventing `diq-agent-service` from mutating dispute state directly).

## Decision

Adopt **Istio Ambient Mode** with mesh-wide `PeerAuthentication` set to `STRICT`:

1. **L4 Security (`ztunnel`)**: Per-node `ztunnel` proxies provide transparent HBONE mTLS encryption, X.509 SPIFFE SVID issuance/rotation, and L4 principal allow-lists without injecting sidecar containers into application pods.
2. **L7 Policy (`waypoint`)**: Deploy namespace/service waypoint proxies selectively where L7 HTTP method/path `AuthorizationPolicy` or Argo Rollouts canary traffic splitting is required.
3. **Default-Deny Posture**: Namespace-wide empty `AuthorizationPolicy` (`allow-nothing`) paired with explicit SPIFFE principal allow rules and an Istio egress gateway allow-listing LLM endpoints.

## Consequences

- **Positive**: Lower CPU/memory footprint than sidecars, no race conditions between application startup and sidecar proxy readiness, and zero application code changes for mTLS.
- **Negative**: Requires Kubernetes nodes compatible with `istio-cni` (handled in `diq-infra` kind configuration).

## Alternatives Considered

- **Istio Sidecar Mode**: Proven and well-known, but adds per-pod proxy memory overhead and container lifecycle coupling.
- **Application-level TLS**: Duplicates certificate management across 8 Spring Boot services.
