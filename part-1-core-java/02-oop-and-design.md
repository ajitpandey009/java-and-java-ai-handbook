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
