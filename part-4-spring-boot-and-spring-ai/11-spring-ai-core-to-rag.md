# 11. Spring AI: Core, Memory, Embeddings & RAG

**Spring AI** brings Spring's familiar portability and DI philosophy to AI engineering — switch between OpenAI, Anthropic, Gemini, Ollama, Bedrock, or Vertex AI with minimal code changes.

---

## 1. Architecture Overview

```mermaid
flowchart LR
    App["Your Service"] --> CC["ChatClient (fluent API)"]
    CC --> Adv["Advisors (Memory, RAG, Logging, SafeGuard)"]
    Adv --> CM["ChatModel (OpenAI / Anthropic / Gemini / Ollama)"]
    Adv --> VS["VectorStore (PGVector / Qdrant / Redis / Chroma)"]
    ETL["DocumentReader -> Splitter -> Enricher"] --> EM["EmbeddingModel"]
    EM --> VS
```

- **`ChatModel`**: Low-level portable interface per provider.
- **`ChatClient`**: High-level fluent API (built on `ChatModel`) — analogous to `RestClient` or `WebClient`.

---

## 2. `ChatClient`, Prompts & Structured Output

```java
@Service
public class AssistantService {
    private final ChatClient chatClient;

    public AssistantService(ChatClient.Builder builder) {
        this.chatClient = builder
            .defaultSystem("""
                You are a senior Java assistant.
                Be concise, accurate, and cite code examples when helpful.
                If you don't know, say so explicitly.
                """)
            .build();
    }

    // 1. Plain text response
    public String ask(String question) {
        return chatClient.prompt()
            .user(question)
            .call()
            .content();
    }

    // 2. Structured output mapped directly to a Java Record!
    public record CodeReview(String summary, List<String> issues, int riskScore) {}

    public CodeReview review(String code) {
        return chatClient.prompt()
            .user(u -> u.text("Review this Java code:\n```java\n{code}\n```")
                        .param("code", code))
            .options(ChatOptions.builder().temperature(0.0).build())
            .call()
            .entity(CodeReview.class); // BeanOutputConverter under the hood
    }

    // 3. Streaming tokens
    public Flux<String> stream(String question) {
        return chatClient.prompt()
            .user(question)
            .stream()
            .content();
    }
}
```

**Small details that matter**:
- Use **parameterized prompt templates** (`{code}` with `.param(...)`) rather than manual string concatenation to keep templates readable and maintainable.
- Set `temperature(0.0)` for structured output extraction.
- Always validate the returned `CodeReview` object (LLMs can still violate semantic rules like `riskScore` out of 1–10).

---

## 3. Advisors & Chat Memory

**Advisors** intercept every prompt/response in a chain (just like Servlet filters or Spring Security interceptors):
- `SimpleLoggerAdvisor`: Logs requests/responses (watch out for PII in production logs!).
- `MessageChatMemoryAdvisor`: Automatically loads & persists conversation history per `conversationId`.
- `SafeGuardAdvisor`: Blocks sensitive keywords/inputs before calling the LLM.
- `QuestionAnswerAdvisor` / `RetrievalAugmentationAdvisor`: Injects RAG context.

```java
ChatMemory chatMemory = MessageWindowChatMemory.builder()
    .chatMemoryRepository(jdbcChatMemoryRepository) // persist in Postgres/Redis in prod!
    .maxMessages(20)
    .build();

ChatClient client = builder
    .defaultAdvisors(MessageChatMemoryAdvisor.builder(chatMemory).build())
    .build();

String reply = client.prompt()
    .user("What was my last question?")
    .advisors(a -> a.param(ChatMemory.CONVERSATION_ID, userSessionId))
    .call()
    .content();
```
*Production trap*: Default `InMemoryChatMemoryRepository` loses all history on restart and doesn't work across multiple Kubernetes replicas! Always use a shared persistent store (JDBC, Redis, Cassandra) in production.

---

## 4. ETL Pipeline & Vector Stores

RAG quality is **80% data engineering / chunking / metadata** and 20% prompt tweaking.

```java
// 1. Read (TikaDocumentReader handles PDF, DOCX, PPTX, HTML, Markdown!)
var reader = new TikaDocumentReader("classpath:/docs/java-handbook.pdf");
List<Document> rawDocs = reader.get();

// 2. Transform / Split into token-aware overlapping chunks
var splitter = new TokenTextSplitter(
    400,  // defaultChunkSize (tokens)
    100,  // minChunkSizeChars
    50,   // minChunkLengthToEmbed
    1000, // maxNumChunks
    true  // keepSeparator
);
List<Document> chunks = splitter.apply(rawDocs);

// 3. Enrich metadata (CRITICAL for multi-tenant filtering & citations!)
chunks.forEach(doc -> {
    doc.getMetadata().put("tenantId", "acme");
    doc.getMetadata().put("source", "java-handbook.pdf");
});

// 4. Embed & store in PGVector / Qdrant / Chroma / Redis
vectorStore.add(chunks);
```

### Chunking Best Practices
- Start with **300–512 tokens** and **10–20% overlap** so sentences aren't sliced mid-thought.
- **Structure-aware splitting** (Markdown headers, code AST/methods, PDF sections) beats naive fixed-character slicing.
- Always store `source`, `page`, `section`, `tenantId`, `updatedAt`, and `docHash` in metadata (enables **idempotent re-ingestion** and **deletion** when a source document changes!).

---

## 5. Basic & Advanced RAG

### Simple RAG with `QuestionAnswerAdvisor`
```java
String answer = chatClient.prompt()
    .advisors(QuestionAnswerAdvisor.builder(vectorStore)
        .searchRequest(SearchRequest.builder()
            .topK(5)
            .similarityThreshold(0.72)
            .filterExpression("tenantId == 'acme'") // ALWAYS filter by tenant/ACL!
            .build())
        .build())
    .user(question)
    .call()
    .content();
```

### Modular Advanced RAG (`RetrievalAugmentationAdvisor`)
Allows composing pre-retrieval, retrieval, and post-retrieval stages:
1. **Pre-retrieval**: `RewriteQueryTransformer` (fixes vague/conversational queries like "how about the second one?").
2. **Retrieval**: Vector search + metadata filters (and optionally **hybrid search** combining BM25 keyword search + dense vectors using Reciprocal Rank Fusion).
3. **Post-retrieval**: **Reranking** (cross-encoder scores `(query, chunk)` jointly — far more accurate than bi-encoder cosine similarity!).
4. **Generation**: Instruct the LLM to answer **strictly from context** and **cite chunk IDs/sources**, or respond `"I don't have enough information in the provided documents."`

---

## Checkpoint Exercises

1. Stand up PGVector with Docker (`pgvector/pgvector:pg16`), ingest a Markdown directory with metadata, and query it with `QuestionAnswerAdvisor`.
2. Add `tenantId` metadata filtering and verify a query for `tenantA` never retrieves `tenantB` documents.
3. Build a custom Spring AI `CallAdvisor` that measures and logs LLM latency and token usage from `ChatResponse.getMetadata().getUsage()`.
