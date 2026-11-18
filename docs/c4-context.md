# C4 Level 1 — System Context

```mermaid
flowchart LR
    Analyst["Dispute Analyst / Team Lead / Tenant Admin"]
    Network["Simulated Card Network Feed (diq-network-simulator)"]
    DisputeIQ["DisputeIQ Platform (Kubernetes + Istio Ambient Mesh)"]
    IdP["Keycloak OIDC Identity Provider"]
    LLM["LLM Provider (Ollama Local / Hosted API via Egress Gateway)"]
    Obs["Observability & LLM Telemetry (Grafana, Tempo, Loki, Langfuse)"]

    Analyst -->|"HTTPS + OIDC PKCE (diq-web)"| DisputeIQ
    Network -->|"HTTPS + Client Credentials + Idempotency-Key"| DisputeIQ
    DisputeIQ -->|"OIDC JWKS / Token Validation"| IdP
    DisputeIQ -->|"mTLS -> Egress Gateway (PII-Redacted Prompts)"| LLM
    DisputeIQ -->|"OTLP Traces / Metrics / Logs"| Obs
```

## External Actors & Systems

| Actor / System | Interaction | Security Boundary |
|---|---|---|
| **Dispute Analyst / Lead / Admin** | Uses `diq-web` console for triage, case timeline, Copilot, and knowledge admin | TLS 1.3 + OIDC PKCE JWT |
| **Card Network Feed (`diq-network-simulator`)** | Pushes inbound disputes and retries deliberately to test idempotency | TLS 1.3 + OAuth2 client-credentials + `Idempotency-Key` |
| **Keycloak IdP** | Issues JWTs containing `tenant_id` organization claims and RBAC roles | OIDC / JWKS |
| **LLM Provider** | Generates embeddings, structured extractions, and cited drafts | Istio Egress Gateway allow-list + PII redaction |
