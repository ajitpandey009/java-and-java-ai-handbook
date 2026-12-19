# 13. LangChain4j Complete Guide

**LangChain4j** is the most popular framework-agnostic Java LLM library (works with plain Java, Quarkus, Helidon, Micronaut, and Spring Boot). Its killer feature is **`AiServices`** — declarative, type-safe Java interfaces backed by LLMs.

---

## 1. Spring AI vs LangChain4j (Quick Comparison)

| Dimension | Spring AI | LangChain4j |
|---|---|---|
| Ecosystem fit | Deep Spring Boot native (auto-config, Actuator, Advisors) | Framework-agnostic (plain Java, Quarkus, Spring Boot) |
| Primary abstraction | Fluent `ChatClient` | Declarative `AiServices` proxy interfaces + low-level `ChatModel` |
| Structured outputs | `.entity(MyRecord.class)` | Return type on `AiServices` method (`MyRecord extract(...)`) |
| RAG pipeline | `RetrievalAugmentationAdvisor` | `RetrievalAugmentor` (`QueryTransformer` → `QueryRouter` → `ContentRetriever` → `ContentAggregator` → `ContentInjector`) |
| Guardrails | `SafeGuardAdvisor` / custom advisors | `@InputGuardrail` / `@OutputGuardrail` (dedicated interfaces) |
| MCP | Official Spring AI MCP starters | Built-in `langchain4j-mcp` client |

*Tip*: You can use both mental models seamlessly — the concepts (embeddings, memory windows, RAG, tool calling, MCP) are identical.

---

## 2. Declarative `AiServices` + Structured Outputs

```java
public record TicketTriage(
    @Description("One of: BILLING, TECHNICAL, ACCOUNT, SECURITY") String category,
    @Description("Priority score from 1 (low) to 5 (critical)") int priority,
    @Description("Concise one-sentence summary") String summary
) {}

public interface SupportAgent {

    @SystemMessage("""
        You are a senior Java support engineer.
        Answer concisely using only the provided knowledge base.
        """)
    String chat(@MemoryId String userId, @UserMessage String message);

    @SystemMessage("Classify the incoming support ticket accurately.")
    TicketTriage triage(@UserMessage String ticketText);
}
```

Build the proxy with `AiServices`:
```java
ChatModel model = OpenAiChatModel.builder()
    .apiKey(System.getenv("OPENAI_API_KEY"))
    .modelName("gpt-4o-mini")
    .temperature(0.0)
    .timeout(Duration.ofSeconds(30))
    .maxRetries(2)
    .build();

SupportAgent agent = AiServices.builder(SupportAgent.class)
    .chatModel(model)
    .chatMemoryProvider(memoryId -> MessageWindowChatMemory.builder()
        .id(memoryId)
        .maxMessages(20)
        .chatMemoryStore(persistentStore) // implement ChatMemoryStore for Redis/JDBC!
        .build())
    .tools(new OrderTools())
    .contentRetriever(contentRetriever)
    .build();

String reply = agent.chat("user-123", "Where is my order ORD-42?");
TicketTriage triage = agent.triage("I cannot log in and received a suspicious 2FA email.");
```

### Crucial `AiServices` Details
- **`@MemoryId`** isolates conversation history per user/session — forgetting it causes all users to share one memory window!
- **Streaming**: Change the return type to `TokenStream` (plain Java) or `Flux<String>` (with `langchain4j-reactor`).
- **JSON Schema mode**: Enable strict JSON schema support in providers that offer it for near-100% reliable structured outputs.
- **`Result<T>`**: Return `Result<String>` instead of `String` when you need token usage (`TokenUsage`), finish reason, or the exact retrieved RAG `sources()` for UI citations!

---

## 3. Chat Memory (`MessageWindow` vs `TokenWindow`)

- `MessageWindowChatMemory.withMaxMessages(20)`: Keeps the last N messages (plus always preserves the `SystemMessage`).
- `TokenWindowChatMemory.withMaxTokens(2000, tokenCountEstimator)`: Safer for variable-length messages (e.g., giant pasted stack traces!) because it evicts oldest messages based on exact **token count**, never blowing up the context window.

*Gotcha*: When implementing a custom `ChatMemoryStore`, remember that `updateMessages` replaces the stored list using `ChatMessageSerializer.messagesToJson(messages)`.

---

## 4. Modular RAG Pipeline in LangChain4j

```mermaid
flowchart LR
    Q["User Query"] --> QT["QueryTransformer (compress/expand)"]
    QT --> QR["QueryRouter"]
    QR --> CR1["Vector ContentRetriever"]
    QR --> CR2["Web/SQL ContentRetriever"]
    CR1 --> CA["ContentAggregator (RRF / Reranker)"]
    CR2 --> CA
    CA --> CI["ContentInjector"]
    CI --> LLM["LLM"]
```

```java
// 1. Ingest documents
List<Document> docs = FileSystemDocumentLoader.loadDocuments(Path.of("docs"));
EmbeddingStoreIngestor ingestor = EmbeddingStoreIngestor.builder()
    .documentSplitter(DocumentSplitters.recursive(400, 60))
    .embeddingModel(embeddingModel)
    .embeddingStore(pgVectorStore)
    .build();
ingestor.ingest(docs);

// 2. Configure retrieval with score threshold & metadata filter
ContentRetriever retriever = EmbeddingStoreContentRetriever.builder()
    .embeddingStore(pgVectorStore)
    .embeddingModel(embeddingModel)
    .maxResults(5)
    .minScore(0.72)
    .dynamicFilter(query -> metadataKey("tenantId")
        .isEqualTo(query.metadata().invocationParameters().get("tenantId")))
    .build();
```

For higher accuracy, plug in a `ReRankingContentAggregator` backed by a Cohere or local ONNX/DJL cross-encoder scoring model.

---

## 5. Tools & MCP Client

Define tools with `@Tool` and `@P`:
```java
class MathTools {
    @Tool("Calculate compound interest accurately")
    double compoundInterest(
        @P("Principal amount") double principal,
        @P("Annual rate as decimal, e.g. 0.08") double rate,
        @P("Number of years") int years
    ) {
        return principal * Math.pow(1 + rate, years);
    }
}
```

Connect to any MCP server using `DefaultMcpClient` + `McpToolProvider`:
```java
McpTransport transport = new StdioMcpTransport.Builder()
    .command(List.of("npx", "-y", "@modelcontextprotocol/server-filesystem", "/tmp/docs"))
    .build();

McpClient mcpClient = new DefaultMcpClient.Builder()
    .transport(transport)
    .build();

ToolProvider toolProvider = McpToolProvider.builder()
    .mcpClients(mcpClient)
    .build();
```

---

## 6. Guardrails & Moderation

LangChain4j supports first-class input/output guardrails around `AiServices` calls:
- **Input guardrails**: Reject prompt injection patterns, oversized inputs, or PII before calling the LLM.
- **Output guardrails**: Verify JSON validity, block leaked secrets/system prompts, check hallucination/grounding rules, and optionally trigger a retry/reprompt on failure.

---

## 7. Multi-Agent Pattern with `AiServices`

A clean Java pattern is exposing specialized `AiServices` interfaces as tools or orchestrating them via plain Java control flow:
1. `PlannerAgent` returns `record Plan(List<String> steps)`.
2. Java code iterates (or runs in parallel on virtual threads) calling `ResearchAgent` / `CoderAgent`.
3. `ReviewerAgent` validates output and returns `record Review(boolean approved, String feedback)`.
4. Hard cap on loop iterations (`maxRounds = 3`).

---

## Checkpoint Exercises

1. Build a plain-Java LangChain4j `AiServices` assistant returning `Result<TicketTriage>` and print both the structured fields and `result.tokenUsage()`.
2. Swap `MessageWindowChatMemory` for `TokenWindowChatMemory` and verify it never exceeds your configured token budget when pasting a huge log file.
3. Add a custom `ContentRetriever` returning mock docs and verify `result.sources()` exposes citations cleanly.
