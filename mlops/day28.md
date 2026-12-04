# MLOps Day 28 — MLflow Projects

## 🎯 Task

Fix the `MLproject` command in `/root/code/trainer/` so all four declared parameters reach `train.py` with the right flag names, then run the `train` entry point twice and record two FINISHED runs in the `trainer` experiment.

## 🧠 Concepts

- MLflow Projects and the `MLproject` file
- Entry points, declared parameters and defaults
- `command:` template with `{param}` placeholders
- `mlflow run` and `-P` overrides
- Reproducible runs with one command

## 🔧 The fix

Broken:

```yaml
command: >
  python train.py
  --n_est {n_estimators}
```

Fixed:

```yaml
command: >
  python train.py
  --n_estimators {n_estimators}
  --max_depth {max_depth}
  --test_size {test_size}
  --random_seed {random_seed}
```

Flag names must match the argparse declarations in `train.py`, which stays untouched.

## 🚀 Run

```bash
cd /root/code/trainer
export MLFLOW_TRACKING_URI=http://localhost:5000

# explicit overrides
mlflow run . -e train -P n_estimators=200 -P max_depth=10 --experiment-name trainer --env-manager local

# defaults
mlflow run . -e train --experiment-name trainer --env-manager local
```

## ✅ Verify

```python
df = mlflow.search_runs(experiment_names=["trainer"])
print(df[["run_id", "status", "params.n_estimators", "params.max_depth"]])
```

Expected: two FINISHED runs (200/10 and 100/5) plus the original FAILED run.

## 🔎 How `{param}` works

```text
-P max_depth=10   ->   {max_depth} replaced by 10   ->   --max_depth 10
no -P given       ->   {max_depth} replaced by default 5
```

Declaring a parameter does nothing until the command forwards it.

## ⚠️ Common Issues

- **Wrong flag name:** `--n_est` instead of `--n_estimators`.
- **Missing parameters:** every declared parameter must appear in `command:`.
- **Editing `train.py`:** forbidden, the fix is only in `MLproject`.
- **Wrong experiment:** pass `--experiment-name trainer` or runs land in `Default`.
- **Deleting the failed run:** keep it, the diagnosis trail depends on it.
- **YAML indentation:** use spaces, indent continuation lines deeper than `command`.
- **Runs missing in UI:** set `MLFLOW_TRACKING_URI`, otherwise runs go to a local `mlruns` folder.
- **Environment build is slow or fails:** use `--env-manager local`.

## 📝 Key Takeaway

**An MLflow Project turns a training script into a one-command reproducible run. The `MLproject` command is the contract between declared parameters and the script's CLI, so every parameter must be forwarded with the exact flag name.**