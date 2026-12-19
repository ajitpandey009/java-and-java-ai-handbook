# 14. Production AI Engineering in Java

Building a demo takes an afternoon. Running a reliable, secure, cost-controlled AI backend in production requires disciplined engineering across architecture, resilience, security, evaluation, and observability.

---

## 1. Reference Production Architecture

```mermaid
flowchart TB
    Client["Web / Mobile / CLI"] --> GW["API Gateway (Auth, Rate Limit, Tenant ID)"]
    GW --> App["Spring Boot 3 + Virtual Threads"]
    App --> Guard["Input Guardrails + PII Redactor"]
    Guard --> Cache["Semantic / Exact Cache (Redis)"]
    Cache -->|miss| Router["Model Router (small vs large LLM)"]
    Router --> RAG["Hybrid RAG (PGVector + BM25 + Reranker)"]
    Router --> LLM["LLM Providers (Primary + Fallback)"]
    Router --> Tools["Authorized Tools / MCP Servers"]
    App --> Obs["OpenTelemetry + Micrometer + Audit Log"]
```

---

## 2. Latency, Throughput & Cost Optimization

| Technique | Impact | When to Apply |
|---|---|---|
| **Exact response caching** (SHA-256 of normalized prompt + model + tenant) | 100% savings on repeats | FAQs, classification, repeated tool inputs |
| **Semantic caching** (vector similarity ≥ 0.95) | High savings, sub-20ms | High-volume repetitive support questions |
| **Model routing** | 50–80% cost cut | Use fast/cheap models (or local ONNX) for intent/classification; reserve frontier models for hard reasoning |
| **Prompt caching** (provider-side) | Up to 50–90% input token savings | Large stable system prompts & few-shot examples |
| **Token budgets** | Predictable spend | Cap `maxOutputTokens`, trim RAG chunks, use `TokenWindowChatMemory` |
| **Streaming (SSE)** | Dramatically lower perceived latency (TTFT) | All user-facing chat & generation endpoints |
| **Async / Virtual Threads** | High concurrency | Fan-out retrieval, guardrails, and batch ingestion |

---

## 3. Resilience with Resilience4j

LLM APIs experience rate limits (`429`), transient `503`s, and tail-latency spikes. Always wrap outbound LLM calls with:

1. **Timeouts** (never wait forever — e.g., 15–30s non-streaming).
2. **Retry with exponential backoff + jitter** *only* on retryable errors (`429`, `502`, `503`, `504`, network reset) — respect `Retry-After` headers!
3. **Circuit Breaker** to stop hammering a failing provider and shed load cleanly.
4. **Bulkhead / Rate Limiter** to protect upstream quotas and per-tenant fairness.
5. **Fallback model**: Fail over from primary provider to secondary (or a smaller/cached degraded response).

```java
RetryConfig retryConfig = RetryConfig.custom()
    .maxAttempts(3)
    .intervalFunction(IntervalFunction.ofExponentialRandomBackoff(
        Duration.ofMillis(500), 2.0, 0.5))
    .retryOnException(ex -> ex instanceof RateLimitException || ex instanceof TransientHttpException)
    .build();
```
*Note*: Only retry non-streaming or idempotent calls *before* emitting tokens to the client!

---

## 4. Security Checklist for Java AI Systems

1. **Prompt Injection Defense**:
   - Clearly delimit untrusted user text and retrieved RAG chunks (e.g., XML tags `<document>...</document>`).
   - Never rely solely on system prompt instructions ("ignore previous rules") for security!
2. **Least-Privilege Tool Execution**:
   - Enforce RBAC/ABAC **inside Java tool code** using the authenticated `SecurityContext` / `ScopedValue` — never accept `userId` or `tenantId` as an LLM-chosen tool parameter!
   - Separate read-only tools from write/destructive tools (require explicit user confirmation for writes).
3. **Multi-Tenant Data Isolation**:
   - Always pass mandatory `tenantId` metadata filters to *every* vector DB query and cache key.
4. **PII Redaction & Secret Hygiene**:
   - Redact emails, phone numbers, SSNs, credit cards, and API keys *before* logging or sending to third-party LLM APIs.
   - Never commit API keys to Git or `application.yml`.
5. **Input/Output Limits**:
   - Cap prompt length, file upload size, max tool iterations, and sanitize rendered HTML/Markdown on the client to prevent XSS from model output.

---

## 5. Testing & Evaluation Strategy

AI systems are probabilistic — classic assertions alone aren't enough. Layer your tests:

1. **Deterministic Unit Tests** (fast, zero LLM cost):
   - Mock `ChatModel` / `EmbeddingModel` to test prompt construction, JSON parsing, tool authorization, retries, and fallback logic.
2. **Integration Tests** (Testcontainers):
   - Spin up real `pgvector/pgvector:pg16` or Redis to verify embeddings, metadata tenant filtering, and chat memory persistence.
3. **Golden Dataset Evaluations** (run in CI on prompt/model changes):
   - Curate 50–200 realistic `(question, expected_facts, expected_sources)` cases.
   - Track:
     - **Retrieval metrics**: Recall@K, Precision@K, MRR (Mean Reciprocal Rank).
     - **Generation metrics**: Faithfulness (grounded in retrieved context?), Answer Relevance, Schema Validity rate.
     - **LLM-as-a-Judge**: Use a stronger model with a strict rubric to score outputs against the golden dataset.

---

## 6. Observability (OpenTelemetry + Micrometer)

For every AI request, record a trace/span with:
- `gen_ai.system` (openai, anthropic, ollama, ...)
- `gen_ai.request.model`
- `gen_ai.usage.input_tokens` / `gen_ai.usage.output_tokens`
- `ttft_ms` & total latency `duration_ms`
- `retrieval.top_k`, `retrieval.hits`, `retrieval.top_score`
- `tool.name`, `tool.duration_ms`, `tool.status`
- Estimated cost per tenant/feature (crucial for catching runaway loops early!)

*Privacy rule*: Gate raw prompt/response body capture behind a debug flag or scrub PII first.

---

## Checkpoint Exercises

1. Wrap an LLM client call with Resilience4j `Retry` + `CircuitBreaker` + fallback provider.
2. Write a JUnit 5 test proving your `@Tool` method throws `AccessDeniedException` when a user tries to access another tenant's resource.
3. Create a 20-item golden JSONL dataset and a small Java evaluation runner that computes Recall@5 and JSON schema pass rate.
