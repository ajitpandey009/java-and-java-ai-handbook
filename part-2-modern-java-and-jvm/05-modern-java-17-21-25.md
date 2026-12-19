# 05. Modern Java (17 / 21 / 25)

Modern Java has dramatically reduced boilerplate while adding game-changing concurrency and native/SIMD capabilities ideal for AI workloads.

---

## 1. Key Language Features (Java 17 → 21 → 25)

### Text Blocks (Java 15+)
Essential for clean prompt templates and JSON payloads:
```java
String systemPrompt = """
    You are a concise Java architect.
    Respond strictly in JSON with keys: "summary", "risks".
    """; // trailing newline included; incidental indentation stripped automatically
```
- Tip: Use `\` at the end of a line to suppress the newline, and `\s` to preserve trailing whitespace.

### Pattern Matching for `instanceof` & `switch` (Java 16 / 21)
Combine sealed types, records, and guarded patterns (`when`) for expressive, compiler-verified exhaustive branching:

```java
sealed interface AiEvent permits TokenChunk, ToolInvocation, Done {}
record TokenChunk(String text) implements AiEvent {}
record ToolInvocation(String name, Map<String, Object> args) implements AiEvent {}
record Done(int totalTokens) implements AiEvent {}

String describe(AiEvent event) {
    return switch (event) {
        case TokenChunk(String text) when text.isBlank() -> "";
        case TokenChunk(String text)                     -> text;
        case ToolInvocation(String name, _)              -> "[tool:" + name + "]";
        case Done(int total)                             -> "[done:" + total + " tokens]";
    };
}
```
Notice `_` (unnamed pattern/variable, finalized in Java 22) clearly signals an intentionally unused binding.

### Null Handling in `switch` (Java 21)
Classic `switch` throws `NullPointerException` on `null`. Modern `switch` lets you handle it explicitly:
```java
case null -> "missing";
```

### Sequenced Collections (Java 21)
Unified interfaces (`SequencedCollection`, `SequencedSet`, `SequencedMap`) finally give `getFirst()`, `getLast()`, `addFirst()`, `addLast()`, and `reversed()` across `List`, `Deque`, `LinkedHashSet`, and `LinkedHashMap` without `list.get(list.size() - 1)` boilerplate.

### Other High-Value Java 21–25 Features
- **Unnamed Variables & Patterns (`_`)** (Java 22): Catch exceptions `catch (NumberFormatException _)` or ignore lambda/loop variables cleanly.
- **Stream Gatherers** (Java 24): Custom intermediate stream operations (sliding windows, fixed-size batches, stateful scans) — super useful for chunking text/tokens in RAG!
  ```java
  List<List<String>> batches = chunks.stream()
      .gather(Gatherers.windowFixed(16))
      .toList();
  ```
- **Flexible Constructor Bodies** (Java 25): Validate arguments *before* calling `super(...)` or `this(...)`.
- **Compact Source Files & Instance `main`** (Java 25): Rapid prototyping without `public class Main { public static void main(String[] args) { ... } }`.
- **Module Import Declarations** (Java 25): `import module java.base;`.
- **Scoped Values** (Java 25): Immutable, lightweight, inherited context propagation — the modern replacement for `ThreadLocal` with virtual threads (great for propagating `traceId`, `tenantId`, and LLM token budgets!).

---

## 2. Virtual Threads (Project Loom, Java 21+)

AI backends spend **90%+ of their wall-clock time waiting on network I/O** (LLM APIs, vector databases, embedding endpoints, MCP servers). Virtual threads let you write simple, blocking, readable code that scales to tens or hundreds of thousands of concurrent requests.

| Aspect | Platform Thread | Virtual Thread |
|---|---|---|
| Managed by | OS kernel | JVM scheduler |
| Stack memory | ~1 MB fixed reserved | Few hundred bytes (grows/shrinks on heap) |
| Blocking I/O | Ties up OS thread | **Unmounts** from carrier thread; carrier runs another VT |
| Pool them? | Yes (`FixedThreadPool`) | **NO!** Create one per task (`newVirtualThreadPerTaskExecutor()`) |
| Daemon? | Configurable | Always daemon |

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    List<Future<String>> futures = prompts.stream()
        .map(p -> executor.submit(() -> callLlm(p)))
        .toList();
    for (var f : futures) {
        results.add(f.get());
    }
}
```

### Critical Virtual Thread Gotchas
1. **Never pool virtual threads**: Use a `Semaphore` to limit concurrency to downstream rate-limited LLM APIs (e.g., max 20 concurrent OpenAI calls).
2. **Thread pinning (Java 21 vs Java 24+)**: In Java 21–23, blocking inside a `synchronized` block or native/JNI call *pinned* the virtual thread to its OS carrier thread. **Java 24 (JEP 491)** resolved `synchronized` pinning! On JDK 21, prefer `ReentrantLock` around blocking I/O.
3. **Avoid heavy `ThreadLocal` caching**: With 100,000 virtual threads, per-thread object pools explode memory. Use `ScopedValue` for context propagation.
4. **Virtual threads do NOT speed up CPU-bound work**: For matrix math or local ONNX CPU inference, use a bounded platform thread pool sized near `Runtime.getRuntime().availableProcessors()`.

---

## 3. Foreign Function & Memory (FFM) API (Java 22+)

Replaces fragile JNI with a safe, fast pure-Java API to call native C libraries (BLAS, llama.cpp, CUDA bindings, ONNX) and manage off-heap memory via `Arena` + `MemorySegment`:

```java
try (Arena arena = Arena.ofConfined()) {
    MemorySegment vec = arena.allocate(ValueLayout.JAVA_FLOAT, 1536);
    vec.setAtIndex(ValueLayout.JAVA_FLOAT, 0, 0.42f);
} // deterministic off-heap deallocation — no GC pause, no manual free()
```

---

## 4. Vector API (SIMD Acceleration — Incubator)

Compiles Java vector math directly to CPU SIMD instructions (AVX-512, AVX2, ARM NEON), delivering **4x–16x** speedups for dot products, cosine similarity, and L2 distance inside the JVM. (See Module 08 for a full pure-Java vs SIMD implementation.)

To enable incubator module when experimenting:
```bash
java --add-modules jdk.incubator.vector MyVectorApp.java
```

---

## Checkpoint Exercises

1. Refactor a chain of `if (x instanceof ...)` checks into a sealed interface + exhaustive `switch` with record patterns.
2. Fetch 20 URLs (or simulated 200ms sleeps) concurrently using `newVirtualThreadPerTaskExecutor()` and cap concurrency at 5 using a `Semaphore`.
3. Use `Gatherers.windowSliding(3)` (JDK 24+) to create overlapping chunks from a list of sentences.
