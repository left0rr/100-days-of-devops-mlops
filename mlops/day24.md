# MLOps Day 24 — MLflow Autologging

## 🎯 Task

Complete the two TODOs in `/root/code/autolog_experiment.py` so that a `LogisticRegression.fit()` call is autologged into a new experiment named `autolog-demo`, capturing all constructor parameters, training metrics, and the model artifact.

## 🧠 Concepts

- MLflow autologging (`mlflow.sklearn.autolog`)
- Active experiment (`mlflow.set_experiment`)
- Implicit vs explicit parameters
- Autolog hooks the `fit()` call at call time
- Manual logging vs autologging

## 🔧 Commands

```python
mlflow.sklearn.autolog()
mlflow.set_experiment("autolog-demo")

model = LogisticRegression(C=1.0, max_iter=100, random_state=42)
model.fit(X, y)
```

Run the script:

```bash
cd /root/code
/root/code/ml-env/bin/python autolog_experiment.py
```

Expected output:

```text
Autolog run complete — check the MLflow UI
```

## 📊 What Autolog Captures

| Item | Captured |
|---|---|
| Parameters | Every constructor parameter from `get_params()`, defaults included (`C`, `max_iter`, `solver`, `tol`, `penalty`, ...) |
| Metrics | Training metrics, e.g. `training_accuracy_score`, `training_f1_score` |
| Artifacts | `model/` with `MLmodel`, `model.pkl`, `conda.yaml`, `requirements.txt` |

## ✅ Verify

```python
import mlflow

mlflow.set_tracking_uri("http://localhost:5000")
df = mlflow.search_runs(experiment_names=["autolog-demo"])
print(df.T.to_string())
```

In the UI: open `autolog-demo`, then check Parameters, Metrics, and the `model/` folder under Artifacts.

## ⚠️ Common Issues

- **Wrong order:** autolog and `set_experiment` must run before `model.fit()`. Afterwards, nothing is logged or the run lands in `Default`.
- **Generic vs flavor call:** use `mlflow.sklearn.autolog()` to match the task.
- **Only training metrics:** a plain `fit()` without an eval dataset logs `training_*` metrics only.
- **MLflow 3.x:** the model may also appear under "Logged models".
- **Experiment missing at first:** expected, `set_experiment` creates it on first use.
- **Connection refused:** check that the tracking server is running on port 5000.

## 📝 Key Takeaway

**Autologging replaces manual `log_param` and `log_metric` boilerplate: enable it before `fit()`, point it at an experiment, and MLflow records every parameter (defaults included), training metrics, and the model automatically.**