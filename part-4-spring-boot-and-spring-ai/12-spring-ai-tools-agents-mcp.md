# 12. Spring AI: Tool Calling, Agents & MCP

LLMs become genuinely useful when they can **take actions**, **query live systems**, and **coordinate workflows** — safely and deterministically.

---

## 1. Tool / Function Calling (`@Tool`)

**Key mental model**: The LLM **never executes your Java code**. It outputs a structured JSON request saying *"call `getOrderStatus` with `{orderId: 'ORD-42'}`"*. Spring AI invokes your Java method locally, feeds the result back to the LLM, and the LLM produces the final answer.

```mermaid
sequenceDiagram
    participant U as User
    participant App as Spring AI App
    participant LLM as LLM
    participant Tool as Java @Tool Method

    U->>App: "Where is order ORD-42?"
    App->>LLM: Prompt + JSON schema of available tools
    LLM-->>App: ToolCallRequest(getOrderStatus, {orderId: "ORD-42"})
    App->>Tool: Execute getOrderStatus("ORD-42")
    Tool-->>App: {"status": "SHIPPED", "eta": "2026-12-21"}
    App->>LLM: Tool result message
    LLM-->>App: "Order ORD-42 is shipped and arrives Dec 21."
    App-->>U: Final answer
```

```java
@Component
public class OrderTools {
    private final OrderRepository orderRepo;

    public OrderTools(OrderRepository orderRepo) {
        this.orderRepo = orderRepo;
    }

    @Tool(description = "Look up the live shipping status and ETA for a customer order by order ID.")
    public OrderStatus getOrderStatus(
        @ToolParam(description = "Order identifier, e.g. ORD-1042") String orderId
    ) {
        return orderRepo.findStatusById(orderId)
            .orElseThrow(() -> new IllegalArgumentException("Order not found: " + orderId));
    }
}
```

Attach tools to a `ChatClient` call:
```java
String reply = chatClient.prompt()
    .user("Where is order ORD-1042?")
    .tools(orderTools)
    .call()
    .content();
```

### Tool-Calling Best Practices & Safety Rules
1. **Descriptions are your API contract**: Write crystal-clear `@Tool` and `@ToolParam` descriptions — vague names cause wrong invocations.
2. **Keep tool payloads compact**: Don't return a 50KB DB entity; return a tiny DTO record with only the fields the model needs.
3. **Never trust LLM-generated arguments blindly**: Enforce **authorization** (e.g., does the current authenticated user *own* `ORD-1042`?) inside your Java method, *never* rely on the prompt!
4. **Human-in-the-loop for destructive actions**: Reads are safe; refunds, deletes, emails, and SQL writes should require explicit confirmation or strict policy checks.
5. **Handle exceptions gracefully**: Return structured, informative error messages so the LLM can self-correct or ask the user for clarification rather than crashing.

---

## 2. Agentic Workflow Patterns in Java

Before building an open-ended autonomous loop (which is harder to control, debug, and bound in cost), prefer **deterministic workflows**:

| Pattern | When to Use | How to Implement |
|---|---|---|
| **Prompt Chaining** | Fixed multi-step pipeline (Extract → Validate → Summarize) | Sequential `chatClient.prompt()` calls |
| **Routing** | Different intents need different models/prompts (Billing vs Tech vs General) | Classify with small fast model → `switch` to specialist |
| **Parallelization** | Independent checks (toxicity + policy + factuality) | Virtual threads / `CompletableFuture.allOf` |
| **Evaluator-Optimizer** | Output quality improves with critique (code/SQL/writing) | Loop: Generate → Evaluate (max N iterations, e.g., 3!) |
| **Orchestrator-Workers** | Dynamic sub-tasks determined at runtime | Planner outputs `List<SubTask>` → workers run in parallel → synthesizer merges |

**Golden rule for agents**: Always enforce **max iterations**, **max total tokens**, and **wall-clock timeout** so a confused agent never enters an infinite paid loop!

---

## 3. Model Context Protocol (MCP)

**MCP** is an open standard ("USB-C for AI tools") allowing AI apps to discover and invoke external tools, resources, and prompts over **stdio** (local processes) or **Streamable HTTP / SSE** (remote servers).

### Spring AI MCP Client
Dependency: `spring-ai-starter-mcp-client`

```yaml
spring:
  ai:
    mcp:
      client:
        stdio:
          connections:
            filesystem:
              command: npx
              args: ["-y", "@modelcontextprotocol/server-filesystem", "/tmp/workspace"]
```

Inject `ToolCallbackProvider` and wire it directly into `ChatClient`:
```java
String reply = chatClient.prompt()
    .user("Summarize all markdown files in the workspace.")
    .toolCallbacks(mcpToolCallbackProvider)
    .call()
    .content();
```

### Spring AI MCP Server
Dependency: `spring-ai-starter-mcp-server-webmvc`

Expose your own `@Tool` beans to *any* MCP host (Claude Desktop, IDE agents, other Java microservices):
```java
@Bean
public ToolCallbackProvider weatherToolProvider(WeatherTools weatherTools) {
    return MethodToolCallbackProvider.builder()
        .toolObjects(weatherTools)
        .build();
}
```

---

## 4. Multimodal Inputs (Vision / Audio)

Spring AI supports sending images/PDFs alongside text using `Media`:
```java
String diagnosis = chatClient.prompt()
    .user(u -> u.text("Explain the error shown in this screenshot.")
                .media(MimeTypeUtils.IMAGE_PNG, screenshotResource))
    .call()
    .content();
```

---

## Checkpoint Exercises

1. Build a `@Tool` that queries a mock inventory service and test authorization enforcement (rejecting requests for another user's order).
2. Implement an **Evaluator-Optimizer** loop (max 3 iterations) that writes a Java regex, tests it against unit test cases in real Java, and feeds any failures back to the LLM.
3. Expose a Spring AI MCP server with 2 tools and connect to it from a separate Spring AI MCP client app.
