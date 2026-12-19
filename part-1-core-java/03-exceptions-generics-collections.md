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
