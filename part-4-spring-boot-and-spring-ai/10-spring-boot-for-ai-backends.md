# 10. Spring Boot 3 for AI Backends

Before diving into Spring AI, you need rock-solid command of the Spring Boot 3 patterns that power every AI microservice: dependency injection, type-safe config, validation, error handling, HTTP clients, SSE streaming, virtual threads, and observability.

---

## 1. Core Spring Concepts & Subtle Details

- **IoC & Constructor Injection**: Always prefer **constructor injection** (fields `private final`) over `@Autowired` field injection — easier to test, guarantees non-null dependencies, avoids circular dependency smells.
- **Bean Scopes**: Default is `singleton` (one instance per `ApplicationContext`). **Never store per-user chat state in instance fields of a singleton `@Service` or `@RestController`!**
- **Auto-configuration**: Driven by `@SpringBootApplication` → `@EnableAutoConfiguration` → `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`. Override any default bean by declaring your own `@Bean` (when guarded by `@ConditionalOnMissingBean`).
- **Enable Virtual Threads in 1 line** (Spring Boot 3.2+ on JDK 21+):
  ```yaml
  spring:
    threads:
      virtual:
        enabled: true
  ```
  Tomcat, `@Async`, and scheduled tasks automatically execute on virtual threads.

---

## 2. Type-Safe Configuration (`@ConfigurationProperties`)

```java
@ConfigurationProperties(prefix = "app.ai")
@Validated
public record AiProperties(
    @NotBlank String defaultModel,
    @Min(1) @Max(8192) int maxTokens,
    @DecimalMin("0.0") @DecimalMax("2.0") double temperature,
    @NotNull Duration timeout
) {}
```
Register with `@ConfigurationPropertiesScan` on your main class. Secrets come from environment variables (`SPRING_AI_OPENAI_API_KEY`), never committed in `application.yml`.

---

## 3. REST Controllers, Validation & RFC 7807 Errors

```java
@RestController
@RequestMapping("/api/v1/chat")
public class ChatController {

    private final ChatService chatService;

    public ChatController(ChatService chatService) {
        this.chatService = chatService;
    }

    public record ChatRequest(
        @NotBlank @Size(max = 4000) String message,
        String conversationId
    ) {}

    public record ChatResponse(String reply, String conversationId) {}

    @PostMapping
    public ChatResponse chat(@Valid @RequestBody ChatRequest req) {
        String id = (req.conversationId() == null || req.conversationId().isBlank())
            ? UUID.randomUUID().toString()
            : req.conversationId();
        return new ChatResponse(chatService.ask(id, req.message()), id);
    }
}
```

Global exception handling using Spring 6's standard `ProblemDetail` (RFC 7807):
```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ProblemDetail handleValidation(MethodArgumentNotValidException ex) {
        ProblemDetail pd = ProblemDetail.forStatus(HttpStatus.BAD_REQUEST);
        pd.setTitle("Validation Failed");
        pd.setDetail(ex.getBindingResult().getFieldErrors().stream()
            .map(fe -> fe.getField() + ": " + fe.getDefaultMessage())
            .collect(Collectors.joining("; ")));
        return pd;
    }

    @ExceptionHandler(AiProviderTimeoutException.class)
    public ProblemDetail handleTimeout(AiProviderTimeoutException ex) {
        ProblemDetail pd = ProblemDetail.forStatus(HttpStatus.GATEWAY_TIMEOUT);
        pd.setTitle("Upstream AI Provider Timeout");
        pd.setDetail("The model took too long to respond. Please retry.");
        return pd;
    }
}
```

---

## 4. Streaming Responses (SSE)

LLM responses feel 5× faster when streamed token-by-token over **Server-Sent Events (SSE)**:

```java
@GetMapping(path = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<ServerSentEvent<String>> stream(@RequestParam String prompt) {
    return chatService.streamTokens(prompt)
        .map(token -> ServerSentEvent.<String>builder()
            .event("token")
            .data(token)
            .build())
        .concatWithValues(ServerSentEvent.<String>builder()
            .event("done")
            .data("[DONE]")
            .build());
}
```
*Gotcha*: Behind Nginx or API gateways, disable proxy buffering (`X-Accel-Buffering: no`) or SSE chunks will sit buffered until the stream finishes!

---

## 5. HTTP Clients: `RestClient` vs `WebClient`

- **`RestClient`** (Spring Boot 3.2+): Modern, fluent synchronous client — pairs naturally with Virtual Threads.
- **`WebClient`**: Reactive non-blocking client — required for streaming SSE/Flux responses from upstream providers.
- Always configure **explicit connect and read timeouts**! Default timeouts can hang indefinitely when an LLM API degrades.

---

## 6. Observability & Testing

- **Spring Boot Actuator** (`/actuator/health`, `/actuator/metrics`, `/actuator/prometheus`) + **Micrometer** for metrics & distributed tracing.
- **Readiness vs Liveness probes**: Don't put slow external LLM calls inside `/actuator/health/liveness` — otherwise an OpenAI outage will cause Kubernetes to restart all your pods!
- **Testcontainers**: Spin up real PostgreSQL + `pgvector/pgvector:pg16` (or Ollama / Qdrant) in JUnit 5 integration tests.

---

## Checkpoint Exercises

1. Build a Spring Boot 3 app with virtual threads enabled, `@ConfigurationProperties` record validation, and a `ProblemDetail` global exception handler.
2. Expose a streaming SSE endpoint that emits 10 words with a 150ms delay and consume it via `curl -N http://localhost:8080/...`.
3. Write a `@WebMvcTest` asserting validation returns HTTP 400 with `ProblemDetail` JSON.
