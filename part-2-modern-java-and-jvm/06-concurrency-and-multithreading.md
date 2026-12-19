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
