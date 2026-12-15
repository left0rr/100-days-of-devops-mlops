# MLOps Day 35 — Fix a Broken Optuna Tuner with MLflow Logging

## 🎯 Task

Fix `/root/code/fraud-detection/src/models/tune.py` so all 20 Optuna trials are recorded as MLflow runs in the `hyperopt-tuning` experiment and `configs/best_params.yaml` holds the highest-F1 configuration.

## 🧠 Concepts

- Optuna studies, trials and `suggest_int`
- Optimization direction (`maximize` vs `minimize`)
- `study.best_params` and `study.best_value`
- One MLflow run per trial for the Compare view
- Cross-validated scoring with `cross_val_score` and `StratifiedKFold`

## 🐛 Bugs Found

| Bug | Symptom | Fix |
|---|---|---|
| `direction="minimize"` | `best_params` is the worst trial | `direction="maximize"` |
| No MLflow run in `objective` | Experiment stays empty | Log each trial inside `objective` |

## 🔧 The Fix

```python
study = optuna.create_study(direction="maximize", study_name=EXPERIMENT_NAME)
```

```python
score = float(np.mean(scores))

with mlflow.start_run(run_name=f"trial-{trial.number}"):
    mlflow.log_param("n_estimators", n_estimators)
    mlflow.log_param("max_depth", max_depth)
    mlflow.log_metric("f1_score", score)

return score
```

Run it:

```bash
cd /root/code/fraud-detection
python src/models/tune.py
```

## ✅ Verify

```bash
cat configs/best_params.yaml
python3 -c "
import mlflow
mlflow.set_tracking_uri('http://localhost:5000')
df = mlflow.search_runs(experiment_names=['hyperopt-tuning'], order_by=['metrics.f1_score DESC'])
print(len(df), 'runs')
print(df[['params.n_estimators','params.max_depth','metrics.f1_score']].head(3))
"
```

Expected: 20 runs, and the top run's `n_estimators` and `max_depth` match the YAML.

## 🔎 How the Search Works

```text
Optuna study (maximize f1)
  trial 0..19
    suggest n_estimators in [50, 500], max_depth in [3, 20]
    3-fold stratified CV -> mean f1
    log params + f1_score as one MLflow run
  best_params -> configs/best_params.yaml
```

## ⚠️ Common Issues

- **Direction left at `minimize`:** the search optimizes for the worst model.
- **No per-trial logging:** Optuna tracks trials internally, but MLflow only sees what you log.
- **Logging after `return`:** that code never executes.
- **Metric named `f1`:** the checker reads `f1_score`.
- **Old runs left in the experiment:** delete them before rerunning so the best-trial comparison is unambiguous.
- **Extra or renamed YAML keys:** exactly `n_estimators` and `max_depth`.

## 📝 Key Takeaway

**An optimizer does exactly what its direction says, so a flipped `minimize` returns the worst configuration without any error. Log every trial as its own MLflow run so the search stays inspectable, and cross-check the saved best against the top run.**