# MLOps Day 40 - Fix and Complete a Five-Stage Training Pipeline

## 🎯 Task

Make `make train-pipeline` run end to end: validate, tune, select, register, report. Fix the wiring bugs in the `Makefile` and `src/select_model.py`, and complete the two TODOs in `src/register.py` and `src/report.py`. The end state needs at least five tuning runs, the three report files, and a `fraud-detector` version with the `staging` alias and no `production` alias.

## 🧠 Concepts

- Pipeline stages chained by a `Makefile` (order matters)
- Optuna tuning with one MLflow run per trial
- Model selection against a release threshold
- Model Registry registration and aliases (`staging`)
- Consolidated report from upstream artifacts
- Reading each error in order: every fix reveals the next failure

## 🔄 Pipeline

```text
validate_data -> tune -> select_model -> register -> report
      |            |           |             |          |
validation_   10 MLflow   selection.json  fraud-     training_
status.json   trial runs                  detector   report.json
                                          @staging
```

## 🐛 Bugs Found (one per run)

| Stage | Symptom | Fix |
|---|---|---|
| `Makefile` | `select` ran before `tune`: "no runs in experiment" | Order: validate, tune, select, register, report |
| `tune.py` | `UntrustedTypesFoundException: sklearn.tree._tree.Tree` at `log_model` | `skops_trusted_types=["sklearn.tree._tree.Tree"]` |
| `select_model.py` | `KeyError: 'metrics.accuracy'` | Sort and read `metrics.f1_score` instead |
| `register.py` | No alias on the registered version (TODO) | `set_registered_model_alias` with `staging` |
| `report.py` | Report written as `{}` (TODO) | Build the dict with the five keys |

## 🔧 The Fixes

`tune.py`:

```python
mlflow.sklearn.log_model(
    model,
    name="model",
    skops_trusted_types=["sklearn.tree._tree.Tree"],
)
```

`select_model.py`:

```python
order_by=["metrics.f1_score DESC"],
...
score = float(best["metrics.f1_score"])
```

`register.py`:

```python
client.set_registered_model_alias(
    REGISTERED_MODEL_NAME, RELEASE_ALIAS, version.version
)
```

`report.py`:

```python
report = {
    "best_model": selection["model_type"],
    "best_params": best_params,
    "metrics": best_metrics,
    "total_trials": total_trials,
    "validation_status": validation["status"],
}
```

## ✅ Verify

```bash
make train-pipeline; echo "exit=$?"
cat reports/training_report.json
python3 -c "
import mlflow
mlflow.set_tracking_uri('http://localhost:5000')
c = mlflow.MlflowClient()
print(c.get_registered_model('fraud-detector').aliases)
print(c.get_model_version_by_alias('fraud-detector', 'staging').version)
"
```

Result:

```text
exit=0
10 trial runs, all with f1_score
training_report.json: best_model RandomForest, total_trials 10, validation_status ok
{'staging': '1'}
```

Best trial: RandomForest, `n_estimators=94`, `max_depth=5`, F1 0.4653 (release threshold 0.4).

## ⚠️ Common Issues

- **Stage order in the Makefile:** a later stage that reads an earlier stage's output fails, or worse, reads stale data.
- **Metric name mismatch:** the tuner logs `f1_score`, so the selector must sort and read the same name.
- **skops with tree models:** MLflow 3.16 plus skops 0.16 refuses tree-based models unless `Tree` is trusted. The default format cannot be changed through an environment variable.
- **Reruns add up:** each full run adds 10 trial runs and a new model version. Delete old runs and the registered model before the final run.
- **`search_model_versions` shows `aliases []`:** in MLflow 3 use `get_registered_model(...).aliases` or `get_model_version_by_alias`.
- **Warning "has no artifacts at artifact path 'model'":** normal in MLflow 3, the model is found as a logged model instead.
- **Params are strings:** `best_params` in the report holds `"94"` and `"5"` because MLflow stores params as strings.
- **Do not lower the release threshold** to make a failing gate pass, check which metric is being compared first.

## 📝 Key Takeaway

**In a multi-stage pipeline each fix only exposes the next problem, so run it repeatedly and fix one failure at a time. A zero exit code is not proof of success: TODO blocks can leave empty reports and missing aliases, so verify the actual artifacts and registry state.**