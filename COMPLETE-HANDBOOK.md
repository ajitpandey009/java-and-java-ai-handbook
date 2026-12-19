# The Complete Java + Java AI Handbook (Basic to Pro)

A comprehensive, detail-oriented study guide covering **Core Java**, **Modern Java (17/21/25)**, **JVM Internals & Concurrency**, **AI/ML Foundations in Java**, **Spring Boot 3 + Spring AI**, **LangChain4j**, and **Production AI Architecture**.

Every module emphasizes the *small details* that separate beginners from senior engineers: edge cases, memory/concurrency semantics, subtle API pitfalls, realistic production code, and checkpoints.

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

---

# 01. Java Basics, Types & Memory Fundamentals

## 1. How Java Code Runs

```mermaid
flowchart LR
    Src["Hello.java"] -->|javac| Byte["Hello.class (bytecode)"]
    Byte --> CL["ClassLoader + Verifier"]
    CL --> Interp["Interpreter"]
    Interp -->|hot code| JIT["JIT Compiler (C1 / C2)"]
    JIT --> Native["Native Machine Code"]
```

- **Compile-time vs runtime**: `javac` performs syntax, type, and definite-assignment checks, emitting platform-independent bytecode (`.class`).
- **Write once, run anywhere**: The JVM executes bytecode via interpretation, profiling hot paths, and JIT-compiling them into CPU-specific machine code.
- **Small detail**: Starting in Java 11 (JEP 330), you can run a single file directly with `java Hello.java` (in-memory compilation). In Java 21+, instance `main` and unnamed classes are previewed, and standardized in Java 25 (`void main() { IO.println("hi"); }`).

---

## 2. Primitives vs Reference Types

Java has **8 primitive types** (stored by value) and **reference types** (variables hold a reference/pointer to an object on the heap).

| Type | Size | Range / Precision | Default (field) |
|---|---|---|---|
| `byte` | 8-bit | -128 to 127 | `0` |
| `short` | 16-bit | -32,768 to 32,767 | `0` |
| `int` | 32-bit | -2³¹ to 2³¹ - 1 (~±2.14B) | `0` |
| `long` | 64-bit | -2⁶³ to 2⁶³ - 1 | `0L` |
| `float` | 32-bit IEEE 754 | ~6–7 decimal digits | `0.0f` |
| `double` | 64-bit IEEE 754 | ~15–16 decimal digits | `0.0d` |
| `char` | 16-bit unsigned | `'\u0000'` to `'\uffff'` (UTF-16 code unit) | `'\u0000'` |
| `boolean` | JVM-dependent | `true` / `false` | `false` |

### Subtle Details & Gotchas

1. **Integer overflow is silent**:
   ```java
   int max = Integer.MAX_VALUE; // 2_147_483_647
   System.out.println(max + 1); // -2_147_483_648 (wraps around!)
   int safe = Math.addExact(max, 1); // throws ArithmeticException
   ```
2. **Binary floating-point is not exact decimal**:
   ```java
   System.out.println(0.1 + 0.2 == 0.3); // false (0.30000000000000004)
   // Use BigDecimal with String constructor for money:
   BigDecimal sum = new BigDecimal("0.1").add(new BigDecimal("0.2")); // 0.3
   ```
   Never use `new BigDecimal(0.1)` — that preserves the binary float error!
3. **Numeric promotion in expressions**:
   `byte + byte` produces an `int`, so `byte c = a + b;` fails to compile without a cast `(byte) (a + b)`. Compound assignment `a += b;` inserts an implicit narrowing cast!
4. **Autoboxing & Integer Cache Trap**:
   ```java
   Integer a = 127, b = 127;
   System.out.println(a == b); // true (cached -128..127)
   Integer x = 128, y = 128;
   System.out.println(x == y); // false (different objects!)
   System.out.println(x.equals(y)); // true (always use .equals for wrappers)
   ```
   Unboxing a `null` wrapper throws `NullPointerException`.
5. **Local variables have NO default values**:
   Instance/static fields are zero-initialized; local variables must be *definitely assigned* before reading or the compiler rejects the code.
6. **Java is ALWAYS pass-by-value**:
   For objects, the *reference* is copied by value. You can mutate the object's fields through the copy, but reassigning the parameter does **not** change the caller's variable.
7. **`var` (Local Variable Type Inference, Java 10+)**:
   - Works only for local variables with an initializer (not fields, parameters, or return types).
   - It is **statically typed** — inferred once at compile time.
   - Cannot be initialized to `null` (`var x = null;` does not compile).
   - `var list = new ArrayList<String>();` is clear; `var x = compute();` can hurt readability.

---

## 3. Operators & Evaluation Details

- **Short-circuit vs eager**: `&&` and `||` short-circuit; `&` and `|` on booleans evaluate *both* sides.
- **Bitwise shifts**:
  - `<<` left shift
  - `>>` signed (arithmetic) right shift (preserves sign bit)
  - `>>>` unsigned (logical) right shift (fills left with `0` — useful for `(low + high) >>> 1` to avoid overflow in binary search!)
- **Evaluation order**: Left-to-right for operands in Java (unlike C/C++). Still, never write expressions with side effects like `i = i++`.
- **String concatenation**: `1 + 2 + "3"` is `"33"`, while `"1" + 2 + 3` is `"123"`.

---

## 4. Strings, String Pool & Builders

- `String` is **immutable** and `final`. Since Java 9 (Compact Strings), it uses a `byte[]` with a `coder` flag (LATIN-1 uses 1 byte/char; UTF-16 uses 2 bytes/char), cutting memory roughly in half for ASCII text.
- **String Pool** (lives in the heap since Java 7):
  ```java
  String s1 = "java";           // pooled literal
  String s2 = "java";           // same pooled object
  String s3 = new String("java"); // NEW heap object wrapping the same value
  System.out.println(s1 == s2); // true
  System.out.println(s1 == s3); // false
  System.out.println(s1 == s3.intern()); // true
  ```
- **Concatenation in loops**:
  Use `StringBuilder` (fast, non-synchronized). `StringBuffer` is synchronized (legacy — rarely needed). Inside a single expression, modern `javac` uses `invokedynamic` (`StringConcatFactory`), so `"a" + b + "c"` is already fast.
- **Unicode nuance**: `char` is a UTF-16 code unit, NOT always a full Unicode character (emojis like 😀 take 2 `char`s — a surrogate pair). Use `str.codePointCount(0, str.length())` or `str.codePoints()` for true character count.
- **Useful Java 11+ String methods**: `isBlank()`, `strip()` (Unicode-aware vs `trim()` which only strips `<= '\u0020'`), `lines()`, `repeat(n)`, `indent(n)`, `formatted(...)`.

---

## 5. Arrays

- Fixed-size objects on the heap; `arr.length` is a `final` field (not a method!).
- Arrays are **covariant** (`String[]` is a subtype of `Object[]`), which can trigger `ArrayStoreException` at runtime:
  ```java
  Object[] objs = new String[2];
  objs[0] = 42; // Compiles, throws ArrayStoreException at runtime!
  ```
  This is a major reason generics are *invariant* (see Module 03).
- Utility methods: `Arrays.copyOf`, `Arrays.equals` vs `Arrays.deepEquals`, `Arrays.sort`, `Arrays.binarySearch` (array must be sorted first!).

---

## 6. Control Flow & Switch Expressions

Modern `switch` expressions (Java 14+) eliminate fall-through bugs and enforce exhaustiveness:

```java
String tier = switch (score / 10) {
    case 10, 9 -> "A";
    case 8     -> "B";
    case 7     -> {
        log("Borderline score: " + score);
        yield "C"; // yield returns a value from a block
    }
    default    -> "F";
};
```

- Labeled `break` / `continue` work for nested loops (`outer: for (...) { break outer; }`).
- In classic `switch` statements, forgetting `break` causes silent fall-through — prefer arrow (`->`) syntax everywhere.

---

## Checkpoint Exercises

1. Write a binary search that cannot overflow even for an array near `Integer.MAX_VALUE`.
2. Predict the output of `String a = "he" + "llo"; String b = "he"; String c = b + "llo"; System.out.println(a == "hello"); System.out.println(a == c);` and explain why (compile-time constant folding vs runtime concatenation).
3. Why does `new BigDecimal("1.0").equals(new BigDecimal("1.00"))` return `false`, while `compareTo` returns `0`?
4. Count actual Unicode characters vs `length()` in `"Hi 🚀!"`.

---

# 02. Object-Oriented Programming & Design

## 1. Class Initialization & Construction Order

When a class is loaded and instantiated, the exact order is:
1. Parent `static` fields and `static { ... }` blocks (in source order)
2. Child `static` fields and `static { ... }` blocks (in source order)
3. Parent instance fields and `{ ... }` initializer blocks
4. Parent constructor
5. Child instance fields and `{ ... }` initializer blocks
6. Child constructor

**Gotcha**: Calling an overridable method inside a superclass constructor invokes the subclass override *before* the subclass fields are initialized! Never call non-`final`/non-`private` methods from constructors.

---

## 2. Access Modifiers

| Modifier | Same Class | Same Package | Subclass (other pkg) | Everywhere |
|---|---|---|---|---|
| `private` | ✓ | ✗ | ✗ | ✗ |
| *(package-private)* | ✓ | ✓ | ✗ | ✗ |
| `protected` | ✓ | ✓ | ✓ (via subclass type!) | ✗ |
| `public` | ✓ | ✓ | ✓ | ✓ |

**Subtle detail on `protected`**: In another package, a subclass `Dog` can access a `protected` member inherited on a `Dog` reference, *not* on a raw `Animal` reference.

---

## 3. Overloading vs Overriding vs Hiding

| Feature | Resolved At | Applies To | Return Type |
|---|---|---|---|
| **Overloading** | Compile time (static type) | Same name, different parameter list | Any |
| **Overriding** | Runtime (actual object type) | Instance methods | Same or covariant subtype |
| **Hiding** | Compile time (static type) | `static` methods, fields | Any (for fields) |

- Always annotate overrides with `@Override` so the compiler catches signature typos.
- `private`, `static`, and `final` methods cannot be overridden.
- **Overriding & Exceptions**: An overriding method may throw fewer or narrower checked exceptions, never broader checked exceptions.
- **Static dispatch gotcha**:
  ```java
  static void print(Object o) { System.out.println("Object"); }
  static void print(String s) { System.out.println("String"); }

  Object x = "hello";
  print(x); // Prints "Object" — overloading uses compile-time type!
  ```

---

## 4. Abstract Classes vs Interfaces

| Aspect | Abstract Class | Interface |
|---|---|---|
| Multiple inheritance | Single (`extends`) | Multiple (`implements`) |
| Instance state (fields) | Yes | No (only `public static final` constants) |
| Constructors | Yes | No |
| Methods | Abstract + concrete + any visibility | Abstract, `default`, `static`, `private` (Java 9+) |
| Use when | Sharing state/template among closely related types (*is-a*) | Defining a capability/contract (*can-do*) |

**Diamond conflict with `default` methods**: If a class implements two interfaces that provide the same `default` method, the compiler forces you to override it and optionally delegate with `InterfaceA.super.foo()`.

---

## 5. The `Object` Contract (CRITICAL)

### `equals()` and `hashCode()`
Rules for `equals`:
- Reflexive (`x.equals(x)` is `true`)
- Symmetric (`x.equals(y) == y.equals(x)`)
- Transitive (`x=y` and `y=z` implies `x=z`)
- Consistent (same result while state unchanged)
- `x.equals(null)` is always `false`

**The Golden Rule**: If `a.equals(b)` is `true`, then `a.hashCode() == b.hashCode()` **must** be `true`. Violating this breaks `HashMap`, `HashSet`, and caches silently!

```java
public final class UserId {
    private final String value;

    public UserId(String value) {
        this.value = Objects.requireNonNull(value, "value must not be null");
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof UserId other)) return false;
        return value.equals(other.value);
    }

    @Override
    public int hashCode() {
        return Objects.hashCode(value);
    }
}
```

**Gotcha**: Never mutate a field that participates in `hashCode()` after inserting the object into a `HashSet` or as a `HashMap` key — the entry becomes unreachable in the wrong bucket.

---

## 6. Immutability, Records & Sealed Classes

### Defensive Immutability
To make a classic class truly immutable:
1. Declare the class `final` (or keep constructors private).
2. Make all fields `private final`.
3. Do not expose setters.
4. Make **defensive copies** of mutable inputs (e.g., `Date`, `List`, arrays) in constructors and getters (or use `List.copyOf(...)`).

### Records (Java 16+)
A record is a compact, `final`, shallowly immutable data carrier that automatically generates constructor, accessors (`name()` not `getName()`), `equals`, `hashCode`, and `toString`:

```java
public record PromptRequest(String model, String prompt, List<String> stopWords) {
    // Compact canonical constructor for validation & defensive copying
    public PromptRequest {
        Objects.requireNonNull(model, "model required");
        Objects.requireNonNull(prompt, "prompt required");
        stopWords = (stopWords == null) ? List.of() : List.copyOf(stopWords);
    }
}
```

### Sealed Classes & Interfaces (Java 17+)
Restrict which types may extend or implement a type, enabling exhaustive pattern matching:

```java
public sealed interface LlmResponse permits TextResponse, ToolCallResponse, ErrorResponse {}
public record TextResponse(String content, int tokens) implements LlmResponse {}
public record ToolCallResponse(String toolName, String argsJson) implements LlmResponse {}
public record ErrorResponse(String code, String message) implements LlmResponse {}
```

---

## 7. SOLID Principles & Key Design Patterns

| Principle | Practical Meaning |
|---|---|
| **S**RP | One reason to change per class |
| **O**CP | Open for extension, closed for modification (strategy/plugins) |
| **L**SP | Subtypes must honor base type contracts without surprises |
| **I**SP | Prefer small focused interfaces over fat ones |
| **D**IP | Depend on abstractions (`ChatModel`), not concrete clients (`OpenAiClient`) |

Patterns you'll constantly see in Java & Spring AI / LangChain4j:
- **Builder**: Constructing complex immutable configs (`ChatOptions.builder()...build()`)
- **Strategy**: Swapping embedding providers or chunking strategies at runtime
- **Decorator / Advisor**: Wrapping LLM calls with logging, caching, retries, RAG context injection
- **Factory**: Creating model clients by provider name
- **Adapter**: Wrapping third-party SDKs behind a unified `ChatModel` interface
- **Singleton**: Spring beans (prefer DI-managed singletons over hand-rolled static ones)

---

## Checkpoint Exercises

1. Implement a `Money(BigDecimal amount, Currency currency)` record with validation and safe `add(Money other)` that throws on currency mismatch.
2. Explain why `equals` using `getClass()` vs `instanceof` matters in inheritance hierarchies (symmetry vs LSP).
3. Model a `PaymentMethod` sealed hierarchy (`Card`, `BankTransfer`, `Wallet`) and write an exhaustive `switch` calculating processing fees.

---

# 03. Exceptions, Generics & Collections Internals

## 1. Exception Handling Details

```mermaid
flowchart TD
    T["Throwable"] --> E["Error (JVM fatal: OOM, StackOverflowError)"]
    T --> EX["Exception"]
    EX --> CK["Checked Exceptions (IOException, SQLException)"]
    EX --> RT["RuntimeException (Unchecked: NPE, IAE, ISE)"]
```

- **Checked vs Unchecked**:
  - Checked: Recoverable external conditions the caller can meaningfully handle.
  - Unchecked: Programming bugs or unrecoverable domain violations.
- **Try-with-resources (Java 7+)**:
  Always use it for `AutoCloseable` resources (streams, JDBC connections, ONNX `OrtSession` / `OnnxTensor`, DJL `NDManager`).
  - Resources are closed in **reverse** declaration order.
  - **Suppressed exceptions**: If both the `try` body and `close()` throw, the `try` exception is primary and the `close()` exception is attached via `e.getSuppressed()`. (In classic `finally`, the `finally` exception silently masked the original!)
- **Never swallow exceptions** (`catch (Exception e) {}`) and **never return inside `finally`** (it overrides exceptions and return values).
- **Preserve root causes**: `throw new AiProviderException("Failed to call model", e);`

---

## 2. Generics, Type Erasure & PECS

Java generics are enforced at **compile time** and **erased** at runtime to raw types (plus compiler-inserted casts and bridge methods).

### What You Cannot Do with Generics
- `new T()` or `new T[10]` (type `T` is erased at runtime)
- `x instanceof List<String>` (use `x instanceof List<?>`)
- Primitives as type arguments (`List<int>` ✗ → `List<Integer>` ✓)
- Overloading two methods that erase to the same signature: `foo(List<String>)` and `foo(List<Integer>)` won't compile together.

### Invariance & Wildcards (PECS)
Generics are **invariant**: `List<Dog>` is **NOT** a subtype of `List<Animal>`.

Use **PECS** (*Producer Extends, Consumer Super*):
```java
// Producer: we only READ items from src
public static double sum(List<? extends Number> src) {
    double total = 0;
    for (Number n : src) total += n.doubleValue();
    return total;
}

// Consumer: we only WRITE Integers into dst
public static void addNumbers(List<? super Integer> dst) {
    dst.add(1);
    dst.add(2);
}
```

- `List<? extends T>`: safe to read as `T`, cannot add anything (except `null`).
- `List<? super T>`: safe to add `T`, reading yields `Object`.
- Unbounded `List<?>`: unknown element type, read-only as `Object`.

---

## 3. Collections Framework Internals

### Big-O Cheat Sheet

| Structure | Access by Index | Search | Insert (end / key) | Ordered? | Thread-safe? |
|---|---|---|---|---|---|
| `ArrayList` | O(1) | O(n) | Amortized O(1) | Insertion | No |
| `LinkedList` | O(n) | O(n) | O(1) at ends | Insertion | No |
| `ArrayDeque` | N/A | O(n) | Amortized O(1) ends | FIFO/LIFO | No |
| `HashMap` | N/A | O(1) avg | O(1) avg | No | No |
| `LinkedHashMap` | N/A | O(1) avg | O(1) avg | Insertion or Access (LRU!) | No |
| `TreeMap` | N/A | O(log n) | O(log n) | Sorted (Red-Black Tree) | No |
| `ConcurrentHashMap` | N/A | O(1) avg | O(1) avg | No | Yes (lock-free reads, bucket locks) |
| `PriorityQueue` | N/A | O(n) | O(log n) | Min-heap order | No |

### Subtle Internals You Should Know

1. **`ArrayList` growth**: Default capacity is 10 (allocated lazily on first `add`). Grows by **1.5×** (`old + (old >> 1)`). If you know the approximate size, pre-size it: `new ArrayList<>(expectedSize)`.
2. **`HashMap` internals (Java 8+)**:
   - Backing array size is always a **power of 2** (index = `(n - 1) & hash`).
   - `hash(key)` spreads upper bits into lower bits: `(h = key.hashCode()) ^ (h >>> 16)`.
   - Default load factor is **0.75**; resizes (doubles) when `size > capacity * 0.75`.
   - **Treeification**: When a bucket reaches **8** entries *and* table capacity is at least **64**, the linked list converts into a **Red-Black tree**, turning worst-case lookup from O(n) to **O(log n)**. It untreeifies at **6**.
   - Allows **one `null` key** and multiple `null` values.
3. **`ConcurrentHashMap`**:
   - **Forbids `null` keys and `null` values** (to avoid ambiguity in concurrent `get()` returning `null` — missing vs mapped to null).
   - Never use `if (!map.containsKey(k)) map.put(k, v)` — it's a race condition! Use `computeIfAbsent`, `putIfAbsent`, or `merge`.
   - **Gotcha**: Don't do blocking I/O or slow computation inside `computeIfAbsent` — it holds the bin lock!
4. **LRU Cache in 5 lines with `LinkedHashMap`**:
   ```java
   Map<String, String> lru = new LinkedHashMap<>(16, 0.75f, true) {
       @Override
       protected boolean removeEldestEntry(Map.Entry<String, String> eldest) {
           return size() > 100;
       }
   };
   ```
5. **Fail-fast vs Fail-safe iterators**:
   - `ArrayList`/`HashMap` iterators track `modCount` and throw `ConcurrentModificationException` if structurally modified outside `iterator.remove()`.
   - `CopyOnWriteArrayList`/`ConcurrentHashMap` iterators are *weakly consistent* (never throw CME, may or may not reflect concurrent writes).
6. **Unmodifiable collections (`List.of`, `Map.of`, `Set.of`)**:
   - Truly immutable, reject `null` elements/keys/values with `NullPointerException`, and throw `UnsupportedOperationException` on mutation.
   - `Collections.unmodifiableList(backing)` is only a **read-only view** — mutating `backing` still changes the view!
7. **`ArrayDeque` > `Stack` and `LinkedList`**:
   `Stack` is legacy and synchronized; `LinkedList` has high per-node memory overhead and poor CPU cache locality. Prefer `ArrayDeque`.

---

## 4. `Comparable` vs `Comparator`

- `Comparable<T>`: natural ordering inside the class (`compareTo`).
- `Comparator<T>`: external, composable ordering strategies:
  ```java
  Comparator<Document> byScoreDescThenTitle =
      Comparator.comparingDouble(Document::score).reversed()
                .thenComparing(Document::title, Comparator.nullsLast(String::compareTo));
  ```
- **Overflow bug**: Never write `return a - b;` inside a comparator! Use `Integer.compare(a, b)` instead.
- `TreeSet`/`TreeMap` judge equality using `compareTo == 0`, *not* `equals()`.

---

## Checkpoint Exercises

1. Implement a generic `copy(List<? super T> dst, List<? extends T> src)` method and test it with `List<Integer>` → `List<Number>` → `List<Object>`.
2. Explain why `HashMap` uses `capacity = 2^k` and why `hash ^ (hash >>> 16)` helps.
3. Group a list of words into anagrams using `Map<String, List<String>>` and `computeIfAbsent`.

---

# 04. Functional Java, Streams, Optional & Date/Time

## 1. Lambdas & Functional Interfaces

A `@FunctionalInterface` has **exactly one abstract method** (it may have any number of `default`/`static` methods).

Core interfaces in `java.util.function`:
| Interface | Signature | Use Case |
|---|---|---|
| `Predicate<T>` | `T -> boolean` | Filtering |
| `Function<T, R>` | `T -> R` | Mapping / transforming |
| `Consumer<T>` | `T -> void` | Side effects (logging, saving) |
| `Supplier<T>` | `() -> T` | Lazy creation / defaults |
| `BiFunction<T, U, R>` | `(T, U) -> R` | Combining two values |
| `UnaryOperator<T>` | `T -> T` | Same-type transformation |

*Performance tip*: Use primitive specializations (`IntPredicate`, `DoubleUnaryOperator`, `ToDoubleFunction<T>`) in hot math/AI loops to avoid boxing overhead.

### Crucial Lambda Details
1. **Effectively final capture**: Lambdas can capture local variables only if they are `final` or *effectively final* (never reassigned). Instance fields have no such restriction (captured via `this`).
2. **`this` inside a lambda**: Refers to the **enclosing class instance**, unlike anonymous inner classes where `this` refers to the inner class itself.
3. **Method references** (4 kinds):
   - Static: `Integer::parseInt`
   - Bound instance: `logger::info`
   - Unbound instance: `String::toLowerCase`
   - Constructor: `ArrayList::new`

---

## 2. Stream API Internals & Pitfalls

A stream is a **single-use, lazy pipeline** — it does **not** store data and does **not** mutate the source.

```
Source -> Intermediate Ops (lazy) -> Terminal Op (triggers execution)
```

- **Stateless intermediate ops**: `filter`, `map`, `flatMap`, `peek` (process element-by-element via vertical loop fusion).
- **Stateful intermediate ops**: `distinct`, `sorted`, `limit`, `skip` (may buffer elements before proceeding).
- **Short-circuiting terminal ops**: `findFirst`, `findAny`, `anyMatch`, `allMatch`, `noneMatch`.

### Essential Collectors

```java
// 1. Grouping + downstream aggregation
Map<String, Double> avgScoreBySource = docs.stream()
    .collect(Collectors.groupingBy(
        Doc::source,
        Collectors.averagingDouble(Doc::score)
    ));

// 2. Partitioning (boolean key, always has both true and false keys)
Map<Boolean, List<Doc>> relevant = docs.stream()
    .collect(Collectors.partitioningBy(d -> d.score() >= 0.75));

// 3. toMap (ALWAYS handle duplicate keys!)
Map<String, String> titleById = docs.stream()
    .collect(Collectors.toMap(
        Doc::id,
        Doc::title,
        (existing, replacement) -> existing // merge function prevents IllegalStateException
    ));

// 4. Teeing (Java 12+): run two collectors in one pass
record Stats(long count, double avg) {}
Stats stats = docs.stream().collect(Collectors.teeing(
    Collectors.counting(),
    Collectors.averagingDouble(Doc::score),
    Stats::new
));
```

### Stream Pitfalls
1. **Reusing a stream** throws `IllegalStateException: stream has already been operated upon or closed`.
2. **Side effects in `map`/`filter`** break correctness, especially in parallel streams.
3. **`peek()` is for debugging only**: If a terminal op short-circuits or optimizes away elements (e.g., `count()` in Java 9+), `peek()` may not run!
4. **Parallel stream traps**:
   - Uses the shared global `ForkJoinPool.commonPool()`.
   - **Never** perform blocking I/O (HTTP, DB, LLM calls) inside `.parallelStream()` — it starves the entire JVM's common pool!
   - Only wins for large, CPU-bound, easily splittable data (`ArrayList`, arrays) with no shared mutable state.
5. **`.toList()` (Java 16+) vs `Collectors.toList()`**:
   - `stream.toList()` returns an **unmodifiable** list that *permits* `null` elements (unlike `List.of()`).

---

## 3. `Optional<T>` Discipline

`Optional` is designed **specifically for method return types** to force callers to confront absence.

**Good:**
```java
Optional<String> findApiKey(String provider) { ... }

String key = findApiKey("openai")
    .filter(k -> !k.isBlank())
    .orElseThrow(() -> new IllegalStateException("Missing OPENAI_API_KEY"));
```

**Anti-patterns (avoid):**
- `opt.get()` without checking — throws `NoSuchElementException`.
- Using `Optional` as a **method parameter**, **class field**, or **DTO/record field** (not `Serializable`, adds wrapper overhead).
- `opt.orElse(expensiveCall())` — `expensiveCall()` runs **even when `opt` is present**! Use `opt.orElseGet(() -> expensiveCall())` for lazy evaluation.
- Wrapping collections in `Optional<List<T>>` — return `List.of()` (empty list) instead.

---

## 4. Modern Date & Time (`java.time`)

Always use `java.time` (immutable, thread-safe). Never use `java.util.Date`, `Calendar`, or `SimpleDateFormat` (mutable and *not* thread-safe!).

| Class | Meaning | Has Timezone? | Typical Use |
|---|---|---|---|
| `Instant` | Machine timestamp (UTC epoch) | UTC only | Logs, DB timestamps, JWT expiry, tracing |
| `LocalDate` | Date only (`2026-12-19`) | No | Birthdays, billing dates |
| `LocalTime` | Time only (`14:30:00`) | No | Store hours |
| `LocalDateTime` | Date + time | No | Ambiguous without zone! Avoid for instants |
| `ZonedDateTime` | Date + time + zone (`Asia/Kolkata`) | Yes (DST-aware) | User-facing schedules & calendars |
| `Duration` | Machine time span (s, ns) | N/A | Timeouts, LLM latency (`Duration.ofSeconds(30)`) |
| `Period` | Calendar span (Y, M, D) | N/A | Subscriptions, age |

```java
Instant start = Instant.now();
// ... call LLM ...
Duration latency = Duration.between(start, Instant.now());

ZonedDateTime ist = start.atZone(ZoneId.of("Asia/Kolkata"));
DateTimeFormatter fmt = DateTimeFormatter.ISO_OFFSET_DATE_TIME;
System.out.println(fmt.format(ist));
```

---

## Checkpoint Exercises

1. Rewrite a nested loop collecting top-3 documents per category (sorted by score desc) using Streams and `Collectors.groupingBy`.
2. Demonstrate the difference between `orElse(computeDefault())` and `orElseGet(this::computeDefault)` with a print statement.
3. Convert a UTC `Instant` to both `America/New_York` and `Asia/Kolkata` and verify DST handling around March/November.

---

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

---

# 06. Concurrency & Multithreading

Concurrency bugs are notoriously non-deterministic. Mastering the **Java Memory Model (JMM)** gives you certainty instead of guesswork.

---

## 1. The Java Memory Model (JMM) & Happens-Before

Modern CPUs have per-core caches, store buffers, and instruction reordering. Without synchronization, Thread B may **never see** Thread A's write, or may see writes **out of order**.

**Happens-Before** guarantees visibility and ordering:
1. **Program order**: Each action in a thread happens-before later actions in the same thread.
2. **Monitor lock**: Unlocking a `synchronized` monitor happens-before every subsequent lock of the *same* monitor.
3. **`volatile`**: A write to a `volatile` field happens-before every subsequent read of that field.
4. **Thread start/join**: `t.start()` happens-before any action in `t`; all actions in `t` happen-before `t.join()` returns.
5. **Transitivity**: If A → B and B → C, then A → C.

---

## 2. `volatile` vs `synchronized` vs `Atomic*`

| Mechanism | Visibility | Atomicity (compound ops like `x++`) | Blocking? | Best For |
|---|---|---|---|---|
| `volatile` | ✓ | ✗ (`count++` is read-modify-write!) | No | Single-writer flags (`volatile boolean stopped`), double-checked locking |
| `AtomicInteger` / `AtomicReference` | ✓ | ✓ (lock-free CAS) | No | Counters, token usage tallies, lock-free state transitions |
| `LongAdder` | ✓ | ✓ (striped cells) | No | High-contention metrics counters (faster than `AtomicLong`) |
| `synchronized` | ✓ | ✓ | Yes | Simple critical sections protecting invariants |
| `ReentrantLock` | ✓ | ✓ | Yes | `tryLock` with timeout, interruptible waits, fairness, multiple `Condition`s |
| `StampedLock` | ✓ | ✓ | Optimistic reads | Read-heavy caches (not reentrant!) |

**Classic trap**: `volatile int count = 0; count++;` is **NOT thread-safe**. Two threads can read `5`, both add `1`, and both write `6`.

---

## 3. `CompletableFuture` Composition & Error Handling

When orchestrating parallel LLM/RAG calls (e.g., querying vector DB + keyword search + user profile simultaneously):

```java
ExecutorService ioPool = Executors.newVirtualThreadPerTaskExecutor();

CompletableFuture<List<Doc>> vectorFuture =
    CompletableFuture.supplyAsync(() -> searchVectorDb(query), ioPool)
        .orTimeout(2, TimeUnit.SECONDS)
        .exceptionally(ex -> List.of()); // graceful degradation

CompletableFuture<List<Doc>> keywordFuture =
    CompletableFuture.supplyAsync(() -> searchKeywordDb(query), ioPool)
        .orTimeout(2, TimeUnit.SECONDS)
        .exceptionally(ex -> List.of());

List<Doc> merged = vectorFuture
    .thenCombine(keywordFuture, (v, k) -> mergeAndRank(v, k))
    .join();
```

### Subtle `CompletableFuture` Details
- Always pass a dedicated `Executor` for I/O work — otherwise it uses `ForkJoinPool.commonPool()`.
- `thenApply` transforms a value (`T -> U`); `thenCompose` flattens a nested future (`T -> CompletableFuture<U>`).
- `thenApply` runs on the completing thread; `thenApplyAsync` dispatches to an executor.
- Use `CompletableFuture.allOf(f1, f2, f3).join()` to wait for multiple heterogeneous calls, then read each result with `f.join()`.
- `exceptionally` handles errors only; `handle((val, ex) -> ...)` runs on both success and failure.

---

## 4. Classic Concurrency Hazards

1. **Deadlock**: Circular lock acquisition (Thread 1 holds A waits for B; Thread 2 holds B waits for A).
   - **Prevention**: Always acquire locks in a consistent global order, or use `tryLock(timeout)`.
2. **Livelock**: Threads keep reacting to each other without making progress (use randomized jitter/backoff).
3. **Starvation**: Low-priority tasks never get CPU/locks (use fair locks if strictly required).
4. **False Sharing**: Two hot mutable fields modified by different threads sit on the same 64-byte CPU cache line, causing cache ping-pong. (`LongAdder` avoids this with `@Contended` padding.)
5. **Publishing `this` during construction**: Starting a thread or registering a listener inside a constructor leaks a partially initialized object.

---

## 5. Thread-Safe Collections & Synchronizers

- `ConcurrentHashMap`: Go-to concurrent map (no nulls!).
- `CopyOnWriteArrayList`: Great for tiny, rarely written, frequently read lists (e.g., listeners/interceptors). Terrible for frequent writes.
- `BlockingQueue` (`ArrayBlockingQueue`, `LinkedBlockingQueue`): Producer-consumer pipelines with natural **backpressure**.
- `Semaphore`: Rate/concurrency limiting (e.g., max N concurrent LLM requests).
- `CountDownLatch`: One-shot gate waiting for N tasks to finish.
- `CyclicBarrier`: Reusable rendezvous point for N threads.

---

## Checkpoint Exercises

1. Reproduce a race condition with `count++` across 10 threads × 100,000 iterations, then fix it with `AtomicInteger` and `LongAdder` and compare timing.
2. Implement a bounded **RateLimitedLlmExecutor** using a `Semaphore` + virtual threads that enforces max concurrency and per-call timeout.
3. Diagnose a deadlock by capturing a thread dump with `jstack <pid>` or `jcmd <pid> Thread.print`.

---

# 07. JVM Internals, GC & Performance Tuning

Knowing how the JVM allocates, collects, and compiles code lets you solve latency spikes, OOM crashes, and throughput bottlenecks systematically.

---

## 1. Runtime Data Areas

```mermaid
flowchart TB
    subgraph Shared["Shared Across All Threads"]
        Heap["Heap (Young: Eden/S0/S1 + Old Gen)"]
        Meta["Metaspace (Class metadata, native mem)"]
    end
    subgraph PerThread["Per Thread"]
        Stack["JVM Stack (Frames, locals, operand stack)"]
        PC["PC Register"]
        Native["Native Method Stack"]
    end
    OffHeap["Direct / Off-Heap Buffers (NIO, ONNX, DJL, FFM)"]
```

- **Stack**: Stores method frames and primitive/reference *local variables*. Fixed size (configurable via `-Xss`). Overflowing recursion causes `StackOverflowError`.
- **Heap**: Stores all object instances and arrays. Managed by the Garbage Collector.
- **Metaspace**: Replaced PermGen in Java 8. Lives in **native memory**; holds loaded class definitions. Unbounded by default unless capped with `-XX:MaxMetaspaceSize`.
- **Off-Heap (Native)**: Memory allocated by `ByteBuffer.allocateDirect`, ONNX Runtime tensors, PyTorch/DJL native engines, and FFM `Arena`. **CRITICAL for Java AI**: JVM `-Xmx` does *NOT* cap native memory! In Docker/Kubernetes, always leave headroom in container memory limits for native ML models and direct buffers.

---

## 2. ClassLoading & Delegation

Hierarchy: **Bootstrap** (`java.base`) → **Platform** (standard JDK modules) → **Application** (your classpath).

By default, Java uses **parent-first delegation**: before loading a class, a loader asks its parent. This prevents spoofing core classes like `java.lang.String`. (Frameworks like servlet containers or plugin systems sometimes use child-first loaders for isolation.)

---

## 3. Garbage Collectors Compared

| Collector | Flag | Pause Target | Best For |
|---|---|---|---|
| **G1 GC** | `-XX:+UseG1GC` (default) | ~10–200 ms tunable | Balanced throughput & latency, general Spring Boot services |
| **Generational ZGC** | `-XX:+UseZGC -XX:+ZGenerational` (default ZGC mode in JDK 23+) | **< 1 ms** (sub-millisecond!) | Huge heaps (16 GB–TB), ultra-low-latency APIs, AI gateways |
| **Shenandoah** | `-XX:+UseShenandoahGC` | Low ms | Low-latency OpenJDK builds |
| **Parallel GC** | `-XX:+UseParallelGC` | Higher pauses | Batch jobs, offline ETL & embedding ingestion |
| **Serial GC** | `-XX:+UseSerialGC` | Stop-the-world | Tiny containers / CLI tools (< 100 MB) |

### Essential JVM Flags for Production
```bash
java \
  -XX:MaxRAMPercentage=75.0 \
  -XX:+UseZGC \
  -XX:+HeapDumpOnOutOfMemoryError \
  -XX:HeapDumpPath=/var/log/heapdump.hprof \
  -Xlog:gc*:file=/var/log/gc.log:time,uptime,level,tags:filecount=5,filesize=10m \
  -jar app.jar
```
*Tip*: In containers, prefer `-XX:MaxRAMPercentage=75.0` over hard-coding `-Xmx` (and drop it to `50–60%` if running ONNX/DJL native models in-process!).

---

## 4. JIT Compilation (C1, C2 & Escape Analysis)

- **Tiered Compilation**: Code starts interpreted → C1 (fast compile, basic opts) → C2 (heavy optimization for hot paths).
- **Method inlining**: Eliminates call overhead and unlocks further optimizations. Keep hot helper methods small and clean.
- **Escape Analysis**: If an object never escapes a method, the JIT can perform **scalar replacement** (allocating fields in CPU registers instead of the heap!) and **lock elision** (removing unnecessary synchronization).
- **Benchmarking rule**: Never micro-benchmark with `System.currentTimeMillis()`. Use **JMH** (Java Microbenchmark Harness) to account for warmup, dead-code elimination, and constant folding.

---

## 5. Diagnostics & Profiling Toolkit

| Tool | Purpose |
|---|---|
| `jcmd <pid> help` | Swiss army knife: GC, heap histograms, thread dumps, JFR |
| `jcmd <pid> Thread.print` | Thread dump (deadlocks, blocked/waiting threads) |
| `jcmd <pid> GC.class_histogram` | Top heap consumers by class |
| `jcmd <pid> JFR.start duration=60s filename=app.jfr` | Low-overhead (~1%) **Java Flight Recorder** profiling (CPU, allocations, locks, I/O) |
| **JDK Mission Control (JMC)** | Visual analyzer for `.jfr` files |
| **async-profiler** | Flame graphs for both Java AND native (C++/ONNX) CPU frames |
| **Eclipse MAT** | Analyzing `.hprof` heap dumps via dominator tree & GC roots |

### Types of `OutOfMemoryError`
1. `Java heap space` — leak (unbounded `Map`/`List`, static cache, listener never removed) or `-Xmx` too small.
2. `Metaspace` — dynamic class generation leak (proxies/classloaders).
3. `Direct buffer memory` — unclosed NIO direct buffers or Netty leaks.
4. `Unable to create native thread` — OS thread limit hit (check virtual threads or `-Xss`).
5. **Linux OOM Killer (Exit code 137)** — total RSS (heap + metaspace + native ONNX/DJL tensors + stacks) exceeded container limit!

---

## 6. Modern I/O & NIO.2

Use `java.nio.file.Path` and `Files` (not legacy `java.io.File`):
```java
Path docPath = Path.of("data", "policy.md");
String content = Files.readString(docPath, StandardCharsets.UTF_8);

// Streaming huge files line-by-line (always close with try-with-resources!)
try (Stream<String> lines = Files.lines(docPath, StandardCharsets.UTF_8)) {
    long count = lines.filter(l -> !l.isBlank()).count();
}
```

---

## Checkpoint Exercises

1. Run a simple Java service, start a 30-second JFR recording with `jcmd`, and inspect top allocated classes.
2. Explain why a Spring Boot app with `-Xmx1g` inside a `1.2Gi` Kubernetes pod running ONNX Runtime can still be OOM-killed with exit code 137.
3. Write a streaming line counter using `Files.lines()` that processes a file safely without leaking file descriptors.

---

# 08. AI/ML Math & LLM Fundamentals for Java Developers

You don't need a PhD to engineer great AI systems in Java — but understanding vectors, similarity, probability distributions, and tokenization eliminates guesswork when tuning RAG, embeddings, and LLM parameters.

---

## 1. Vectors, Norms & Similarity Metrics

An **embedding** converts text, code, or images into a fixed-length `float[]` (e.g., 384, 768, or 1536 dimensions) where semantically similar items lie close together.

### Core Formulas
- **Dot Product**:
  $$a \cdot b = \sum_{i=1}^{n} a_i b_i$$
- **L2 (Euclidean) Norm**:
  $$\|a\|_2 = \sqrt{\sum_{i=1}^{n} a_i^2}$$
- **Cosine Similarity** (measures angle, ignores length; range `[-1, 1]`):
  $$\cos(\theta) = \frac{a \cdot b}{\|a\|_2 \, \|b\|_2}$$
- **Euclidean (L2) Distance**:
  $$d(a, b) = \sqrt{\sum_{i=1}^{n} (a_i - b_i)^2}$$

**Pro tip**: If your embeddings are already **L2-normalized** ($\|a\|_2 = 1$), cosine similarity simplifies to a plain **dot product**, cutting computation in half!

### Pure Java Implementation (Safe & Fast)

```java
public final class VectorMath {
    private VectorMath() {}

    public static float dotProduct(float[] a, float[] b) {
        if (a.length != b.length) {
            throw new IllegalArgumentException("Dimension mismatch: " + a.length + " vs " + b.length);
        }
        float sum = 0f;
        for (int i = 0; i < a.length; i++) {
            sum += a[i] * b[i];
        }
        return sum;
    }

    public static float cosineSimilarity(float[] a, float[] b) {
        if (a.length != b.length) {
            throw new IllegalArgumentException("Dimension mismatch");
        }
        double dot = 0.0, normA = 0.0, normB = 0.0;
        for (int i = 0; i < a.length; i++) {
            dot += (double) a[i] * b[i];
            normA += (double) a[i] * a[i];
            normB += (double) b[i] * b[i];
        }
        if (normA == 0.0 || normB == 0.0) return 0f; // guard against divide-by-zero
        return (float) (dot / (Math.sqrt(normA) * Math.sqrt(normB)));
    }

    public static float[] normalize(float[] v) {
        double normSq = 0.0;
        for (float x : v) normSq += (double) x * x;
        double norm = Math.sqrt(normSq);
        float[] out = new float[v.length];
        if (norm == 0.0) return out;
        for (int i = 0; i < v.length; i++) out[i] = (float) (v[i] / norm);
        return out;
    }
}
```
*Note*: Accumulating in `double` prevents floating-point precision loss on high-dimensional (1536–3072d) vectors.

### SIMD Acceleration with Java Vector API (`jdk.incubator.vector`)
```java
import jdk.incubator.vector.FloatVector;
import jdk.incubator.vector.VectorOperators;
import jdk.incubator.vector.VectorSpecies;

private static final VectorSpecies<Float> SPECIES = FloatVector.SPECIES_PREFERRED;

public static float dotProductSimd(float[] a, float[] b) {
    int i = 0;
    int upperBound = SPECIES.loopBound(a.length);
    FloatVector acc = FloatVector.zero(SPECIES);
    for (; i < upperBound; i += SPECIES.length()) {
        FloatVector va = FloatVector.fromArray(SPECIES, a, i);
        FloatVector vb = FloatVector.fromArray(SPECIES, b, i);
        acc = va.fma(vb, acc); // fused multiply-add in hardware!
    }
    float sum = acc.reduceLanes(VectorOperators.ADD);
    for (; i < a.length; i++) sum += a[i] * b[i]; // scalar tail
    return sum;
}
```

---

## 2. Softmax, Temperature, Top-k & Top-p

LLMs output raw scores called **logits** for every token in their vocabulary (e.g., 100,000+ tokens). **Softmax** converts logits into probabilities summing to 1:

$$P(i) = \frac{e^{(z_i - z_{\max}) / T}}{\sum_j e^{(z_j - z_{\max}) / T}}$$

*Numerical stability detail*: Subtracting $z_{\max}$ before `Math.exp()` prevents `Double.POSITIVE_INFINITY` / `NaN` overflow!

### Decoding Parameters Every Java AI Engineer Tunes
- **Temperature (`T`)**:
  - `T = 0.0`: Greedy/deterministic (best for extraction, JSON, classification, SQL, tool calls).
  - `T = 0.2–0.4`: Focused RAG answers.
  - `T = 0.7–1.0`: Creative writing, brainstorming.
- **Top-p (nucleus sampling)**: Sample only from the smallest set of tokens whose cumulative probability ≥ `p` (e.g., `0.9`).
- **Top-k**: Sample only from the `k` most probable tokens.
- **Rule of thumb**: Tune *either* temperature *or* top-p, not both aggressively at once.

---

## 3. Tokens, Context Windows & Cost Math

- **Tokenization** (BPE / WordPiece): LLMs do not read characters or words — they read subword tokens.
  - Rough English rule: **1 token ≈ 4 characters ≈ 0.75 words**.
  - Code, JSON, and non-Latin scripts often consume **more** tokens per character!
- **Exact counting in Java**: Use `jtokkit` (`com.knuddels:jtokkit`) for OpenAI encodings (`cl100k_base`, `o200k_base`) to enforce chunk sizes and prompt budgets *before* making API calls.
- **Context window**: Max `input_tokens + output_tokens` per call.
  - Always budget: `system_prompt + retrieved_chunks + chat_history + user_query + max_output_tokens <= context_window`.
- **Latency intuition**:
  - **TTFT** (Time To First Token): Dominated by input prompt length (prefill). Streaming improves *perceived* latency dramatically.
  - **Tokens/sec** (decode): Dominated by output length and model size.

---

## 4. Simple In-Memory Top-K Vector Search

```java
public record SearchHit(String id, String text, float score) {}

public static List<SearchHit> topK(
    float[] query,
    List<DocVector> corpus,
    int k
) {
    // Min-heap of size k keeps only the best k scores in O(N log k)
    PriorityQueue<SearchHit> pq = new PriorityQueue<>(
        Comparator.comparingDouble(SearchHit::score)
    );
    for (DocVector doc : corpus) {
        float sim = VectorMath.cosineSimilarity(query, doc.embedding());
        pq.offer(new SearchHit(doc.id(), doc.text(), sim));
        if (pq.size() > k) pq.poll();
    }
    List<SearchHit> results = new ArrayList<>(pq);
    results.sort(Comparator.comparingDouble(SearchHit::score).reversed());
    return results;
}
```
This exact brute-force scan is blazing fast for < 50k vectors in Java; beyond that, switch to ANN indexes (**HNSW**, **IVF-PQ**) in PGVector, Qdrant, or Lucene `KnnFloatVectorField`.

---

## Checkpoint Exercises

1. Implement numerically stable `softmax(double[] logits, double temperature)` in Java and verify outputs sum to `1.0` even for logits like `[1000.0, 1001.0, 1002.0]`.
2. Benchmark `dotProduct` vs `dotProductSimd` on 1536-dim float arrays (run with `--add-modules jdk.incubator.vector`).
3. Build a tiny semantic cache using `topK` that returns a cached answer when cosine similarity ≥ `0.95`.

---

# 09. Classical ML & Local Inference in Java (Tribuo, ONNX, DJL)

Not every AI problem needs a giant remote LLM. For classification, regression, anomaly detection, fraud scoring, embeddings, or vision — **local in-JVM inference** gives sub-5ms latency, zero per-token cost, and full data privacy.

---

## 1. When to Use What

| Tool | Best For | Strength |
|---|---|---|
| **Tribuo** (Oracle) | Tabular classical ML (classification, regression, clustering, anomaly) | Strongly typed Java API, provenance tracking, zero Python needed |
| **ONNX Runtime Java** | Running pre-trained models exported from PyTorch/scikit-learn/XGBoost/Transformers | Ultra-fast C++ runtime, CPU/CUDA/CoreML, quantized INT8 support |
| **DJL** (Deep Java Library) | High-level deep learning inference (Hugging Face, PyTorch, ONNX, TF) | Clean Java abstractions, built-in tokenizers & translators, model zoo |
| **LLM API / Ollama** | Open-ended reasoning, generation, summarization, RAG, tool calling | Broad world knowledge, zero-shot flexibility |

---

## 2. Tribuo (Classical ML in Pure Java)

Maven dependency: `org.tribuo:tribuo-classification-sgd:4.3.2` (or `tribuo-classification-xgboost`, `tribuo-regression-sgd`).

```java
// 1. Load strongly typed CSV data into a MutableDataset<Label>
var labelFactory = new LabelFactory();
var csvLoader = new CSVLoader<>(labelFactory);
var dataSource = csvLoader.loadDataSource(Path.of("iris.csv"), "species");
var split = new TrainTestSplitter<>(dataSource, 0.7, 42L);

var trainData = new MutableDataset<>(split.getTrain());
var testData  = new MutableDataset<>(split.getTest());

// 2. Train a Logistic Regression model
var trainer = new LogisticRegressionTrainer();
Model<Label> model = trainer.train(trainData);

// 3. Evaluate
var evaluator = new LabelEvaluator();
LabelEvaluation eval = evaluator.evaluate(model, testData);
System.out.println("Accuracy: " + eval.accuracy());
System.out.println(eval.getConfusionMatrix());
```

**Why engineers love Tribuo**:
- Strongly typed `Label` / `Regressor` outputs prevent runtime casting bugs.
- Every trained `Model` carries **full provenance** (exact dataset hash, hyperparameters, timestamp, library version) for auditability and reproducibility.

---

## 3. ONNX Runtime Java (Production-Grade Local Inference)

**Typical workflow**: Train or fine-tune in Python (scikit-learn / PyTorch / Hugging Face) → export to `.onnx` (optionally quantize to INT8) → serve inside your Java Spring Boot app!

Maven dependency: `com.microsoft.onnxruntime:onnxruntime:1.20.0` (or `onnxruntime_gpu`).

```java
public final class OnnxScorer implements AutoCloseable {
    private final OrtEnvironment env;
    private final OrtSession session;

    public OnnxScorer(Path modelPath) throws OrtException {
        this.env = OrtEnvironment.getEnvironment();
        var options = new OrtSession.SessionOptions();
        options.setOptimizationLevel(OrtSession.SessionOptions.OptLevel.ALL_OPT);
        options.setIntraOpNumThreads(2); // tune to avoid thread oversubscription!
        this.session = env.createSession(modelPath.toString(), options);
    }

    public float[] predict(float[][] batchFeatures) throws OrtException {
        String inputName = session.getInputNames().iterator().next();
        // ALWAYS close tensors and results — they hold OFF-HEAP native memory!
        try (OnnxTensor input = OnnxTensor.createTensor(env, batchFeatures);
             OrtSession.Result results = session.run(Map.of(inputName, input))) {
            float[][] output = (float[][]) results.get(0).getValue();
            return output[0];
        }
    }

    @Override
    public void close() throws OrtException {
        session.close(); // OrtEnvironment is a singleton — do not close per session
    }
}
```

### Critical ONNX Runtime Details
1. **Native memory leaks**: Every `OnnxTensor` and `OrtSession.Result` wraps off-heap C++ buffers. **Always** wrap them in `try-with-resources`.
2. **Thread-safety**: `OrtSession` is **thread-safe** for concurrent `run()` calls — share one singleton session across requests (never create per request!).
3. **Thread tuning**: By default, ONNX Runtime spawns threads for all CPU cores per inference. Under high web concurrency, set `setIntraOpNumThreads(1)` or `2` to avoid massive context-switching.
4. **Warmup**: Run 1–2 dummy predictions during application startup (`@PostConstruct` / readiness probe) so first user request doesn't pay graph-initialization latency.

---

## 4. Deep Java Library (DJL)

DJL gives Java a PyTorch-like experience with automatic model downloads and built-in pre/post-processing (`Translator`).

Key building blocks:
- **`Criteria<I, O>`**: Describes what model to load (input/output types, URL or Hugging Face model name, engine `"OnnxRuntime"` / `"PyTorch"`, translator).
- **`ZooModel<I, O>`**: Loaded model (thread-safe, close on shutdown).
- **`Predictor<I, O>`**: **NOT thread-safe!** Create one per request or use a pool (cheap to create from `ZooModel`).
- **`NDManager` / `NDArray`**: Off-heap tensor management with deterministic `try-with-resources` cleanup (same leak rule as ONNX!).

```java
Criteria<String, float[]> criteria = Criteria.builder()
    .setTypes(String.class, float[].class)
    .optModelUrls("djl://ai.djl.huggingface.pytorch/sentence-transformers/all-MiniLM-L6-v2")
    .optEngine("PyTorch")
    .optTranslatorFactory(new TextEmbeddingTranslatorFactory())
    .build();

try (ZooModel<String, float[]> model = criteria.loadModel();
     Predictor<String, float[]> predictor = model.newPredictor()) {
    float[] embedding = predictor.predict("Java AI is fast and type-safe");
    System.out.println("Embedding dims: " + embedding.length); // 384
}
```

---

## Checkpoint Exercises

1. Build a small Tribuo spam/ham or Iris classifier and print its confusion matrix and F1 score.
2. Export a scikit-learn `LogisticRegression` model to `.onnx` (using `skl2onnx`) and score it from Java using `OnnxScorer`.
3. Explain the thread-safety difference between `OrtSession`, DJL's `ZooModel`, and DJL's `Predictor`.

---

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

---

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

---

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

---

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

---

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

---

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
