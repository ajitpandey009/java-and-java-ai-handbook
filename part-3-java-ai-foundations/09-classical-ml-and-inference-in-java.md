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
