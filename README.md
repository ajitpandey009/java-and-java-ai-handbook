# The Complete Java + Java AI Handbook (Basic to Pro)

A comprehensive, detail-oriented study guide covering **Core Java**, **Modern Java (17/21/25)**, **JVM Internals & Concurrency**, **AI/ML Foundations in Java**, **Spring Boot 3 + Spring AI**, **LangChain4j**, and **Production AI Architecture**.

Every module emphasizes the *small details* that separate beginners from senior engineers: edge cases, memory/concurrency semantics, subtle API pitfalls, realistic production code, and checkpoints.

> **Read in one shot:** Prefer scrolling everything on a single page? Open [`COMPLETE-HANDBOOK.md`](COMPLETE-HANDBOOK.md).

---

## Learning Roadmap

```mermaid
flowchart LR
    P1["Part 1: Core Java"] --> P2["Part 2: Modern Java & JVM"]
    P2 --> P3["Part 3: Java AI Foundations"]
    P2 --> P4["Part 4: Spring Boot & Spring AI"]
    P4 --> P5["Part 5: LangChain4j"]
    P3 --> P6["Part 6: Production & Capstones"]
    P4 --> P6
    P5 --> P6
```

## Table of Contents

### Part 1 — Core Java
1. [01. Java Basics, Types & Memory Fundamentals](part-1-core-java/01-java-basics-and-types.md)
   - Compilation pipeline, JVM execution, primitives vs references, overflow, `var`, Strings & String Pool, arrays, control flow, switch expressions, gotchas
2. [02. Object-Oriented Programming & Design](part-1-core-java/02-oop-and-design.md)
   - Constructors, dispatch, hiding vs overriding, `Object` contract, immutability, records, sealed classes, SOLID, essential design patterns
3. [03. Exceptions, Generics & Collections Internals](part-1-core-java/03-exceptions-generics-collections.md)
   - Checked vs unchecked, try-with-resources & suppressed exceptions, type erasure, PECS, `HashMap`/`ConcurrentHashMap` internals, comparators
4. [04. Functional Java, Streams, Optional & Date/Time](part-1-core-java/04-functional-streams-optionals-datetime.md)
   - Lambdas, capture rules, Stream laziness & collectors, parallel stream pitfalls, `Optional` discipline, `java.time`

### Part 2 — Modern Java & JVM Internals
5. [05. Modern Java (17 / 21 / 25)](part-2-modern-java-and-jvm/05-modern-java-17-21-25.md)
   - Records, sealed types, pattern matching, sequenced collections, virtual threads, structured concurrency, scoped values, unnamed patterns, Vector API & FFM API
6. [06. Concurrency & Multithreading](part-2-modern-java-and-jvm/06-concurrency-and-multithreading.md)
   - Java Memory Model (JMM), happens-before, `volatile`, locks, `CompletableFuture`, virtual thread pinning, deadlocks, concurrent collections
7. [07. JVM Internals, GC & Performance Tuning](part-2-modern-java-and-jvm/07-jvm-internals-and-performance.md)
   - ClassLoaders, runtime memory areas, G1/ZGC/Shenandoah, JIT compilation, profiling (JFR, `jcmd`), OOM & leak diagnosis, NIO.2

### Part 3 — Java AI Foundations
8. [08. AI/ML Math & LLM Fundamentals for Java Developers](part-3-java-ai-foundations/08-ai-ml-math-for-java-devs.md)
   - Vectors, dot product, cosine similarity, softmax/temperature/top-p, tokenization, embeddings, pure-Java vector search + SIMD Vector API
9. [09. Classical ML & Local Inference in Java (Tribuo, ONNX, DJL)](part-3-java-ai-foundations/09-classical-ml-and-inference-in-java.md)
   - Tribuo pipelines, ONNX Runtime Java (tensor lifecycle & memory safety), Deep Java Library (DJL), choosing local vs API models

### Part 4 — Spring Boot 3 & Spring AI
10. [10. Spring Boot 3 for AI Backends](part-4-spring-boot-and-spring-ai/10-spring-boot-for-ai-backends.md)
    - DI & auto-configuration, validation, `@RestControllerAdvice`, `RestClient`/`WebClient`, SSE streaming, Actuator/Micrometer, Testcontainers
11. [11. Spring AI: Core, Memory, Embeddings & RAG](part-4-spring-boot-and-spring-ai/11-spring-ai-core-to-rag.md)
    - `ChatClient`, advisors, structured output, streaming, chat memory, ETL pipelines, `VectorStore`, advanced RAG & reranking
12. [12. Spring AI: Tool Calling, Agents & MCP](part-4-spring-boot-and-spring-ai/12-spring-ai-tools-agents-mcp.md)
    - `@Tool` definitions, safe execution, agentic patterns, Model Context Protocol (MCP) client & server, multimodal APIs

### Part 5 — LangChain4j
13. [13. LangChain4j Complete Guide](part-5-langchain4j/13-langchain4j-complete-guide.md)
    - `AiServices`, declarative prompts, structured outputs, persistent memory, RAG pipeline & reranking, tools, MCP, Spring Boot integration, guardrails

### Part 6 — Production Engineering & Capstones
14. [14. Production AI Engineering in Java](part-6-production-and-architecture/14-production-ai-engineering-in-java.md)
    - Architecture, caching, routing, token budgets, Resilience4j, security (prompt injection, PII), evals & testing, OpenTelemetry observability
15. [15. Capstone Projects & Master Cheat Sheet](part-6-production-and-architecture/15-capstone-projects-and-cheat-sheet.md)
    - 4 progressive project blueprints + concise quick-reference sheet for Core Java, Concurrency, JVM, Spring AI, and LangChain4j

---

## Recommended Environment Setup

- **JDK**: Install **JDK 21 LTS** (baseline for Spring Boot 3 / Spring AI / LangChain4j) and optionally **JDK 25 LTS** to test newer language and runtime features. Verify with `java -version`.
- **Build Tool**: Maven 3.9+ or Gradle 8.x.
- **IDE**: IntelliJ IDEA (recommended) or VS Code with Extension Pack for Java.
- **Local LLM Runtime**: [Ollama](https://ollama.com) for zero-cost local experimentation (`ollama pull llama3.2`, `ollama pull nomic-embed-text`).
- **Vector Database (local)**: Docker with `pgvector/pgvector:pg16` or `qdrant/qdrant`.
- **API Keys (optional)**: OpenAI, Anthropic, or Google Gemini stored **only** in environment variables (`OPENAI_API_KEY`, `GEMINI_API_KEY`, etc.) — never hard-code them.

## Suggested Study Rhythm

| Phase | Duration | Focus | Exit Criterion |
|---|---|---|---|
| **Foundation** | Weeks 1–3 | Part 1 (01–04) | Write idiomatic, null-safe, collection- and stream-fluent Java without IDE hand-holding |
| **Systems** | Weeks 4–5 | Part 2 (05–07) | Reason about happens-before, diagnose GC/CPU bottlenecks, use virtual threads safely |
| **AI Core** | Week 6 | Part 3 (08–09) | Implement cosine similarity search and run a local ONNX or DJL model in Java |
| **LLM Frameworks** | Weeks 7–9 | Parts 4–5 (10–13) | Build streaming RAG + Tool Calling + MCP services in both Spring AI and LangChain4j |
| **Production** | Week 10+ | Part 6 (14–15) | Ship at least one capstone with tests, evals, retries, rate limits, and tracing |
