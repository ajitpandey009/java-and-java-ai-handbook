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
