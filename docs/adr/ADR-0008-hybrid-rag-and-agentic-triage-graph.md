# ADR-0008: Hybrid RAG Retrieval (Dense + BM25 RRF) & Stateful Agentic Triage Graph

- **Status**: Accepted
- **Date**: 2026-11-18

## Context

Card-network dispute adjudication depends on both exact lexical markers (reason codes like `10.4`, `13.1`, `12.6`, synthetic `CardNet` rule identifiers like `RULE-CN-10.4-CE30`, ARN/order references) and semantic concepts (e.g., *"customer claims parcel was stolen from porch"* mapping to *"Merchandise Not Received — carrier Proof of Delivery"*). Pure dense vector search misses exact reason-code numbers; pure keyword search misses semantic paraphrases.

Furthermore, automated dispute representment cannot rely on an unconstrained single-turn LLM prompt:
1. Unverified citations risk hallucinating non-existent network rules.
2. Unredacted claims or OCR evidence risk leaking PANs/PII to external model providers.
3. High-concurrency triage bursts can exhaust per-tenant token budgets or pin platform threads during parallel retrieval and model I/O.

## Decision

1. **Parallel Virtual-Thread Hybrid Retrieval + Reciprocal Rank Fusion (RRF)**:
   - `diq-knowledge-service` executes **Dense Cosine Similarity** search and **Sparse BM25/Lexical FTS** search concurrently on Java Virtual Threads using `Executors.newVirtualThreadPerTaskExecutor()` and `TenantAware.wrap(tenantId, ...)` so `ScopedValue<TenantId>` propagates safely to child virtual threads.
   - Results are merged via **Reciprocal Rank Fusion**:
     $$RRF(d) = \sum_{m \in \{dense, sparse\}} \frac{1}{k + rank_m(d)} \quad (k = 60)$$
     followed by reason-code alignment reranking.
2. **Multi-Tenant Vector & Policy Isolation (`GLOBAL` + `tenant_id` RLS)**:
   - Shared card-network rulebooks are stored under `TenantId.GLOBAL` (`00000000-0000-0000-0000-000000000000`) and are readable by all tenants.
   - Tenant-specific playbooks and precedents are isolated by `tenant_id` via PostgreSQL Row-Level Security (`tenant_id = current_setting('app.tenant_id', true)::uuid OR tenant_id = '00000000-0000-0000-0000-000000000000'::uuid` on `SELECT`, strict `tenant_id` match on `INSERT`/`UPDATE`).
3. **Stateful 6-Node Triage Graph (`diq-agent-service`)**:
   - Executes a deterministic checkpointed graph:
     1. `LOAD_CASE_CONTEXT`
     2. `SCRUB_PII_GUARD` (pre-LLM `PiiRedactor` gate)
     3. `RETRIEVE_RULEBOOK_HYBRID`
     4. `EVALUATE_EVIDENCE_GAPS`
     5. `DRAFT_CITED_REPRESENTMENT` (versioned prompt `triage-v1`)
     6. `GROUNDEDNESS_AND_PII_JUDGE` (`GroundednessJudge` verifies every `[RULE-CN-*]` citation belongs to the retrieved chunk set, checks egress for zero unmasked PANs, and enforces `TenantTokenBudget`).
   - Emits `ai.case.triaged.v1` and `ai.recommendation.generated.v1` via transactional outbox; never transitions case state to `RESPONDED` without human approval.
4. **Optional OpenAI / Ollama Adapters with Mandatory Pre-Egress Scrubbing & Fail-Safe Fallback**:
   - Both `diq-agent-service` (chat/triage/Copilot generation) and `diq-knowledge-service` (chunk/query embeddings) support optional **OpenAI** (hosted) and **Ollama** (local) provider adapters alongside a deterministic baseline implementation.
   - Every external model or embedding request passes through mandatory pre-egress `PiiRedactor` scrubbing (Luhn-validated PAN, email, and phone masking) and `TenantTokenBudget` accounting before leaving the service boundary.
   - If no external provider is configured, an upstream call times out/errors, or `GroundednessJudge` rejects an ungrounded/non-compliant response, the pipeline automatically fails safe to the deterministic citation-verified fallback so analyst workflows never stall or emit ungrounded output.
5. **CI Evaluation Gate**:
   - `TriageEvalHarnessUseCase` runs a golden evaluation suite in JUnit (`AgentEvalGateTest`) enforcing Reason-Code Decision Accuracy $\ge 0.90$, Retrieval Recall@5 $\ge 0.90$, Citation Precision $= 1.00$, and Groundedness $\ge 0.90$, with HITL analyst feedback (`recommendation_reviews`) exporting anonymized edge cases back into the golden eval suite.

## Consequences

- **Positive**: High recall on both exact rule codes and natural-language claims; zero hallucinated citations; zero cross-tenant playbook leakage; deterministic CI eval regression gate.
- **Negative**: Maintaining both vector embeddings and lexical token indices adds storage overhead per chunk.
