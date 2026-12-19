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
