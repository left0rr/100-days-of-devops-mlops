# MLOps Day 36 — Fix a Multi-Model Bake-Off Orchestrator

## 🎯 Task

Fix `/root/code/fraud-detection/src/models/bakeoff.py` so it picks the candidate with the highest `f1_score` from the `bakeoff` MLflow experiment and writes `reports/winner.json` with exactly three keys: `model_type`, `run_id`, `f1_score`. The three trainer scripts (`train_rf.py`, `train_gb.py`, `train_lr.py`) are correct and stay untouched.

## 🧠 Concepts

- Bake-off: comparing model families on the same data and metric
- `mlflow.search_runs` with `order_by`
- Run tags as metadata (`tags.candidate`)
- DataFrame column naming from `search_runs` (`metrics.*`, `params.*`, `tags.*`)
- Picking a winner from sorted results (`iloc[0]`)
- Compare view in the MLflow UI

## 🐛 Bugs Found

| Bug | Symptom | Fix |
|---|---|---|
| `order_by=["metrics.f1_score ASC"]` | The worst model wins | `DESC` |
| `model_type` missing from the report | Fails the three-key check | Add `"model_type": winner["tags.candidate"]` |

## 🔧 The Fix

```python
runs = mlflow.search_runs(
    experiment_ids=[exp.experiment_id],
    order_by=["metrics.f1_score DESC"],
    max_results=10,
)

winner = runs.iloc[0]
report = {
    "model_type": winner["tags.candidate"],
    "run_id": winner["run_id"],
    "f1_score": float(winner["metrics.f1_score"]),
}
```

Run order, each trainer exactly once:

```bash
cd /root/code/fraud-detection
python src/models/train_rf.py
python src/models/train_gb.py
python src/models/train_lr.py
python src/models/bakeoff.py
cat reports/winner.json
```

## ✅ Verify

```bash
python3 -c "
import mlflow
mlflow.set_tracking_uri('http://localhost:5000')
df = mlflow.search_runs(experiment_names=['bakeoff'], order_by=['metrics.f1_score DESC'])
print(len(df), 'runs')
print(df[['run_id','tags.candidate','metrics.f1_score']].to_string())
"
cat reports/winner.json
```

Expected: three runs, and the top row's `run_id`, `tags.candidate` and `metrics.f1_score` match `winner.json`. That comparison is the proof that the saved winner is the real one. The tag values must be one of `random_forest`, `gradient_boosting`, `logistic_regression`, which you can check with `grep -n candidate src/models/train_*.py`.

## 🔎 search_runs Column Names

```text
metrics.<name>   numeric metrics        metrics.f1_score
params.<name>    hyperparameters        params.n_estimators
tags.<name>      run tags               tags.candidate
run_id           the run's ID           run_id
```

## ⚠️ Common Issues

- **Sorted ascending:** the bug that returns the worst model without any error.
- **Wrong column name:** it's `tags.candidate`, not `candidate` or `tags.model_type`.
- **Extra keys in the report:** exactly three.
- **Running a trainer twice:** a duplicate candidate run can win, or break the three-run check. Delete extras so one run per candidate remains.

## 📝 Key Takeaway

**A comparison script is only as correct as its sort direction and the fields it reports. Sorting the wrong way produces a confident answer that is simply wrong, so always cross-check the saved winner against the top row of the experiment.**