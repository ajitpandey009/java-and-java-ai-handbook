# 15. Capstone Projects & Master Cheat Sheet

Apply everything from Parts 1–6 by building these four progressively harder capstone projects. Keep the quick-reference cheat sheet handy for daily coding and interviews.

---

## Part A: 4 Progressive Capstone Projects

### Capstone 1 — Pure Java SIMD Vector Search Engine (Core + Modern Java + Math)
- **Goal**: Build an in-memory semantic search engine with zero external AI frameworks.
- **Must include**:
  - `DocumentVector` record with normalized `float[]` and metadata `Map<String, String>`.
  - Scalar vs `jdk.incubator.vector` SIMD dot product & cosine similarity.
  - Top-K search using a bounded `PriorityQueue` (`O(N log k)`).
  - Pre-filtering by metadata + JSON persistence with Jackson.
  - **JMH benchmark** comparing scalar vs SIMD on 10,000 × 1536d vectors.

### Capstone 2 — Local Low-Latency Classifier Microservice (ONNX / DJL + Spring Boot)
- **Goal**: Serve a real ML model completely inside the JVM with < 10 ms p99 latency.
- **Must include**:
  - Spring Boot 3 service loading an `.onnx` model (e.g., sentiment analysis or fraud scoring) once as a singleton bean.
  - Safe `try-with-resources` tensor lifecycle (`OnnxTensor`, `OrtSession.Result`).
  - Startup warmup + bounded native thread config (`intraOpNumThreads`).
  - Container memory limit tested under load with `jcmd` / JFR to confirm zero native memory leaks.

### Capstone 3 — Production RAG + Tool Calling + MCP Assistant (Spring AI)
- **Goal**: End-to-end enterprise knowledge assistant over your own PDF/Markdown docs.
- **Must include**:
  - PGVector via Docker + Testcontainers integration test.
  - Idempotent ETL ingestion pipeline with `docHash` and `tenantId` metadata.
  - Hybrid/filtered RAG with source citations + `MessageWindowChatMemory` persisted in JDBC/Redis.
  - SSE token streaming endpoint (`/api/v1/chat/stream`).
  - At least 2 authorized `@Tool` methods + 1 external MCP server connection.
  - Resilience4j retries/timeouts + Micrometer token/cost metrics + OpenTelemetry traces.

### Capstone 4 — Multi-Agent Code Review & Security Pipeline (LangChain4j)
- **Goal**: Declarative multi-agent reviewer using LangChain4j `AiServices`.
- **Must include**:
  - `DiffParserAgent`, `SecurityAuditorAgent`, `PerformanceReviewerAgent`, and `SummaryAgent` returning strict Java record outputs.
  - Parallel execution of auditor + performance agents on virtual threads.
  - Input & output guardrails + `TokenWindowChatMemory`.
  - Evaluator-optimizer loop (max 2 retries) when output fails schema or rubric checks.
  - 25-case golden evaluation suite measuring precision, recall, and false-positive rate.

---

## Part B: Master Quick-Reference Cheat Sheet

### Core Java Essentials
- **Pass-by-value**: Always (for objects, the reference is copied by value).
- **Integer cache**: `-128..127` only; always compare wrappers with `.equals()`.
- **String**: Immutable, `byte[]` compact strings (Java 9+), use `StringBuilder` in loops, `codePoints()` for true Unicode count.
- **Money**: `new BigDecimal("0.1")`, never `new BigDecimal(0.1)`.
- **`equals` & `hashCode`**: Equal objects *must* have equal hash codes; never mutate key fields inside a `HashMap`/`HashSet`.
- **Generics**: Erased at runtime; invariant; **PECS** (`? extends` read, `? super` write).
- **`HashMap`**: Power-of-2 capacity, load factor `0.75`, treeifies at bucket size `8` (when capacity ≥ `64`), untreeifies at `6`.
- **`ConcurrentHashMap`**: No `null` keys/values; atomic `computeIfAbsent` (avoid blocking I/O inside it!).
- **Streams**: Single-use, lazy; never block inside `.parallelStream()`; `stream.toList()` is unmodifiable (allows nulls).
- **`Optional`**: Return types only; prefer `orElseGet()` over `orElse()` for expensive defaults.

### Modern Java & Concurrency
- **Virtual Threads**: Great for blocking I/O (LLM/DB/HTTP), NOT CPU math; never pool them; cap downstream concurrency with `Semaphore`.
- **JDK 24+**: Fixed `synchronized` pinning for virtual threads (JEP 491).
- **JMM**: `volatile` guarantees visibility, NOT atomicity of `x++`; use `AtomicInteger` / `LongAdder` / locks.
- **`CompletableFuture`**: Always pass a dedicated `Executor` for I/O; use `orTimeout` + `exceptionally`.
- **`ScopedValue`** (JDK 25): Lightweight immutable context propagation replacing `ThreadLocal` with virtual threads.
- **JVM Flags**: `-XX:MaxRAMPercentage=75.0` (lower to `50–60%` with native ONNX/DJL models!), `-XX:+UseZGC`, `-XX:+HeapDumpOnOutOfMemoryError`.

### Java AI Foundations
- **Normalized cosine similarity** = plain dot product.
- **Softmax stability**: Always subtract `max(logits)` before `Math.exp()`.
- **Temperature**: `0.0` for extraction/JSON/tools; `0.2–0.4` for RAG; `0.7+` for creative writing.
- **Token rule**: ~1 token ≈ 4 English chars (use `jtokkit` for exact counts).
- **Native memory trap**: ONNX `OnnxTensor`/`Result` and DJL `NDArray`/`Predictor` hold off-heap memory — ALWAYS close them via `try-with-resources`!
- **Thread safety**: `OrtSession` & `ZooModel` are thread-safe (share); DJL `Predictor` is NOT thread-safe (per-request/pool).

### Spring AI & LangChain4j
- **Spring AI**: `ChatClient` (fluent), `.entity(Record.class)` (structured output), `Advisor`s (memory, RAG, logging), `@Tool` / `@ToolParam`, `spring-ai-starter-mcp-client` & server.
- **LangChain4j**: `AiServices` (declarative interfaces), `@MemoryId`, `TokenWindowChatMemory`, `Result<T>` (usage + sources), `RetrievalAugmentor`, `@InputGuardrail` / `@OutputGuardrail`.
- **RAG Golden Rule**: 80% quality comes from clean ETL, 300–512 token overlapping chunks, rich metadata (`tenantId`, `source`, `docHash`), hybrid search, and reranking.
- **Tool Security**: NEVER let the LLM supply `userId`/`tenantId` for authorization — always enforce permissions in Java code.
- **Agent Safety**: Always set `maxIterations`, `maxTokens`, and wall-clock timeouts.
