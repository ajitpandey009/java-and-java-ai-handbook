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
