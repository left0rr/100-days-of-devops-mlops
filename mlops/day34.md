# MLOps Day 34 — Track Cross-Validation Folds as Nested MLflow Runs

## 🎯 Task

Complete `/root/code/fraud-detection/src/models/cross_validate.py`: compute each fold's metrics and log each fold as its own nested MLflow run under one `cv-parent` run in the `fraud-detection-cv` experiment. The splitter, aggregate report and JSON persistence are already wired.

## 🧠 Concepts

- k-fold cross-validation and `StratifiedKFold` (keeps the class ratio per fold)
- Nested runs: `mlflow.start_run(nested=True)`
- Parent/child runs and the `mlflow.parentRunId` tag
- Per-fold metrics vs aggregate mean/std
- Std across folds as a stability signal

## 🔧 The Fix

```python
fold = {
    "fold": fold_idx,
    "accuracy": round(float(accuracy_score(y_test, preds)), 6),
    "f1": round(float(f1_score(y_test, preds)), 6),
    "roc_auc": round(float(roc_auc_score(y_test, proba)), 6),
}

with mlflow.start_run(run_name=f"fold-{fold_idx}", nested=True):
    mlflow.log_param("fold", fold_idx)
    mlflow.log_metric("accuracy", fold["accuracy"])
    mlflow.log_metric("f1", fold["f1"])
    mlflow.log_metric("roc_auc", fold["roc_auc"])
```

Run it:

```bash
cd /root/code/fraud-detection
python src/models/cross_validate.py
```

## ✅ Verify

```bash
python3 -c "
import json; d = json.load(open('reports/cv_results.json'))
print(list(d.keys())); print(len(d['folds']), 'folds')
"
python3 -c "
import mlflow
mlflow.set_tracking_uri('http://localhost:5000')
df = mlflow.search_runs(experiment_names=['fraud-detection-cv'])
print(df[['tags.mlflow.runName','tags.mlflow.parentRunId','status']].to_string())
"
```

Expected: seven top-level JSON keys, five folds, one `cv-parent` and `fold-1` to `fold-5` with the parent's run ID in `tags.mlflow.parentRunId`.

## 🔀 Run Hierarchy

```text
fraud-detection-cv (experiment)
└── cv-parent                 params: n_splits, cv_type
    │                         metrics: mean_accuracy, mean_f1, mean_roc_auc
    │                         artifact: cv_results.json
    ├── fold-1 ... fold-5     param: fold
                              metrics: accuracy, f1, roc_auc
```

## ⚠️ Common Issues

- **Forgot `nested=True`:** MLflow refuses to start a second run while the parent is active.
- **Key names must match the aggregate code:** `accuracy`, `f1`, `roc_auc` (day 33 used `auc_roc`).
- **AUC from `preds`:** use the class-1 probabilities `proba`.
- **Metrics on the wrong run:** per-fold metrics go inside the nested `with` block.
- **Running the scaffold unfinished:** it crashes at the aggregate step and leaves a FAILED parent. Delete it before the real run.
- **Duplicate executions:** each run creates another parent with five children.
- **Numpy types in JSON:** wrap scores in `float()`.

## 📝 Key Takeaway

**One aggregate score hides instability. Nested runs make every fold individually visible and comparable in MLflow, while the mean and std summarize how stable the model is across folds.**