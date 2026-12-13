# MLOps Day 33 — Fix a Broken Evaluation Script and Metrics Report

## 🎯 Task

Fix `/root/code/fraud-detection/src/models/evaluate.py` so it writes a five-metric report and a confusion matrix into `reports/`, and logs one run with both files as artifacts to the `fraud-detection-eval` experiment. Only the constants and the metrics block in `main()` may change, and `model.pkl` must not be retrained.

## 🧠 Concepts

- Classification metrics: accuracy, precision, recall, F1, AUC-ROC
- Confusion matrix as an image artifact
- Hard labels (`predict`) vs probabilities (`predict_proba`)
- `mlflow.log_metric` and `mlflow.log_artifact`
- Output paths as module-level constants

## 🐛 Bugs Found

| Problem | Symptom | Fix |
|---|---|---|
| Only 2 of 5 metrics in the draft | Report fails the five-key check | Add precision, recall, f1_score, auc_roc |
| `METRICS_JSON` outside `reports/` | `metrics.json` missing from `reports/` | `os.path.join(REPORTS_DIR, "metrics.json")` |
| `roc_auc_score(y, preds)` | Wrong AUC, no crash | Pass probabilities: `roc_auc_score(y, proba)` |
| Key named `f1` | Checker expects `f1_score` | Rename the key |

The `/tmp/metrics.json` path in the draft was wrong, and my own first attempt then set `/metrics.json`, which wrote to the filesystem root. Use the reports directory and join it with the file name.

## 🔧 The Fix

```python
METRICS_JSON = os.path.join(REPORTS_DIR, "metrics.json")

metrics = {
    "accuracy": round(accuracy_score(y, preds), 6),
    "precision": round(precision_score(y, preds), 6),
    "recall": round(recall_score(y, preds), 6),
    "f1_score": round(f1_score(y, preds), 6),
    "auc_roc": round(roc_auc_score(y, proba), 6),
}
```

Run it:

```bash
cd /root/code/fraud-detection
python src/models/evaluate.py
```

## ✅ Verify

```bash
cat reports/metrics.json
ls -l reports/
python3 -c "
import mlflow
mlflow.set_tracking_uri('http://localhost:5000')
df = mlflow.search_runs(experiment_names=['fraud-detection-eval'])
print(len(df), 'run(s)'); print(df.filter(like='metrics.').T)
print([a.path for a in mlflow.MlflowClient().list_artifacts(df.run_id[0])])
"
```

Result:

```text
{"accuracy": 0.8, "auc_roc": 0.855, "f1_score": 0.826087,
 "precision": 0.730769, "recall": 0.95}
1 run(s)
['confusion_matrix.png', 'metrics.json']
```

## 📊 Metric Cheat Sheet

| Metric | Question it answers | Input |
|---|---|---|
| accuracy | How many predictions were right? | labels |
| precision | Of flagged frauds, how many were real? | labels |
| recall | Of real frauds, how many did we catch? | labels |
| f1_score | Balance of precision and recall | labels |
| auc_roc | How well does the score rank frauds above non-frauds? | probabilities |

Here recall (0.95) is much higher than precision (0.73): the model catches almost all fraud but raises false alarms.

## ⚠️ Common Issues

- **AUC from hard labels:** `roc_auc_score(y, preds)` runs without errors but gives a misleading value. Pass `predict_proba(X)[:, 1]`.
- **Key name mismatch:** the checker wants `f1_score`, not `f1`.
- **File written to the wrong directory:** a path constant like `/metrics.json` or `/tmp/metrics.json` leaves `reports/` empty.
- **Leftover runs:** the as-is run creates an extra run in `fraud-detection-eval`. Delete it so exactly one remains.
- **Artifact missing:** the script logs `metrics.json` only if the file exists, so a wrong path silently skips the attachment.
- **Extra keys:** the report must have exactly the five keys.
- **Retraining the model:** not allowed, the pre-trained `model.pkl` is the thing under evaluation.

## 📝 Key Takeaway

**An evaluation report is a contract: exact key names, exact file locations, and metrics computed from the right inputs. AUC needs probabilities, and a metric that computes without errors can still be wrong.**