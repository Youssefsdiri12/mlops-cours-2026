# Benchmark de latence — german-credit, modèle v9

1000 appels par backend, après 10 appels de chauffe · x86_64 · Python 3.12.15

| Backend | P50 (ms) | P95 (ms) | P99 (ms) |
|---|---|---|---|
| sklearn_pipeline | 14.404 | 20.832 | 26.964 |
| onnx_python | 0.315 | 0.635 | 0.972 |
| onnx_batch_100 | 1.131 | 1.558 | 2.418 |

Accélération ONNX vs scikit-learn (P50, 1 ligne) : x45.8
