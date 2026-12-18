# MLOps Day 38 — Fix a Parallel-Training Bake-Off (n_jobs Backend)

## 🎯 Task

Fix `/root/code/fraud-detection/src/models/train_parallel.py` so one `RandomForestClassifier` is trained serially (`n_jobs=1`) and in parallel (`n_jobs=-1`), each run logs its real `n_jobs` and wall time, and a `speedup-summary` run logs `speedup = serial / parallel`.

## 🧠 Concepts

- `n_jobs` in scikit-learn (1 = one worker, -1 = all cores)
- Random forest trees are independent, so training parallelizes well
- Wall-time measurement with `time.perf_counter()`
- One MLflow run per configuration plus a summary run for a derived metric
- Speedup vs ideal speedup (Amdahl's law, overhead)
- MLflow Compare view

## 🐛 Bugs Found

| Bug | Symptom | Fix |
|---|---|---|
| `mlflow.log_param("n_jobs", "all")` | Both runs show the same param, Compare view cannot separate them | `mlflow.log_param("n_jobs", n_jobs)` |
| Job list not `[1, -1]` | Missing or duplicated configuration | `N_JOBS_VALUES = [1, -1]` |
| Summary run missing | No speedup recorded | `with mlflow.start_run(run_name="speedup-summary")` after the loop |
| Summary block indented inside the loop | `KeyError: -1`, parallel run never runs | Dedent to the level of the `for` |

## 🔧 The Fix

```python
N_JOBS_VALUES = [1, -1]

for n_jobs in N_JOBS_VALUES:
    run_name = "serial" if n_jobs == 1 else "parallel"
    with mlflow.start_run(run_name=run_name):
        mlflow.log_param("n_jobs", n_jobs)
        ...

with mlflow.start_run(run_name="speedup-summary"):
    mlflow.log_metric("speedup", times[1] / times[-1])
```

Run it:

```bash
cd /root/code/fraud-detection
python src/models/train_parallel.py
```

## ✅ Verify

```python
df = mlflow.search_runs(experiment_names=["parallel-training"])
print(df[["tags.mlflow.runName", "status", "params.n_jobs",
          "metrics.training_time_seconds", "metrics.speedup"]])
```

Result:

```text
serial           n_jobs=1    0.522605 s
parallel         n_jobs=-1   0.313817 s
speedup-summary  speedup=1.665317
```

## ⚠️ Common Issues

- **Hardcoded param value:** logging `"all"` for both runs hides the real configuration.
- **Block indented inside the loop:** the summary ran after the first iteration and crashed with `KeyError: -1`.
- **`start_run` without `with`:** syntax error, or a run left open.
- **Speedup inverted:** it is serial over parallel, above 1 means parallel was faster.
- **Leftover runs:** delete failed attempts before rerunning, otherwise duplicates remain.
- **Speedup close to 1:** a single-core container or very short fits. Check `nproc`.
- **One timing is noisy:** repeat and take the median for real conclusions.

## 📝 Key Takeaway

**Random forest trees are independent, so `n_jobs` buys speed without changing results. Log the real parameter value and the measured time per run, and compute the speedup in a summary run, so a Compare view can show whether the extra cores were worth it.**