# MLOps Day 32 — Make a Training Script Reproducible (Seed Discipline)

## 🎯 Task

Modify `/root/code/fraud-detection/src/models/train.py` so consecutive runs on the same data produce identical metrics, and `check_determinism.sh` exits `0`. The probe, the dataset and the MLflow wiring must not change.

## 🧠 Concepts

- Reproducibility: same code + same data = same results
- Sources of randomness in a sklearn training script
- Seed discipline: one `SEED` constant used everywhere
- `random_state` in `train_test_split` and in estimators
- Byte-level comparison of metrics files as a determinism check
- Feature importances as a sensitive fingerprint of a model

## 🔍 Where the Randomness Came From

| Source | Effect | Fix |
|---|---|---|
| `train_test_split` | Different shuffle, different train/test rows each run | `random_state=SEED` |
| `RandomForestClassifier` | Random bootstrap samples and feature subsets per tree | `random_state=SEED` |

Accuracy and F1 on a 40-row test set can match by chance between unseeded runs. `feature_importances_` almost never does, which is why the probe compares them too.

## 🔧 The Fix

```python
import random
import numpy as np

SEED = 42
random.seed(SEED)
np.random.seed(SEED)

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, stratify=y, random_state=SEED
)

model = RandomForestClassifier(n_estimators=100, max_depth=5, random_state=SEED)
```

The global `random.seed` and `np.random.seed` calls are not required here because both sklearn calls take an explicit seed. They are good practice for scripts that gain other random code later.

## ⚠️ Environment Quirk (skops)

The first probe run failed before any metrics were written:

```text
UntrustedTypesFoundException: Untrusted types found in the file: ['sklearn.tree._tree.Tree']
```

`mlflow 3.16.1` with `skops 0.16.0` refuses to save tree-based models unless `Tree` is trusted. Since `train.py` is the file under repair here, it can be passed explicitly:

```python
mlflow.sklearn.log_model(
    model,
    name="model",
    skops_trusted_types=["sklearn.tree._tree.Tree"],
)
```

Only add types that skops names in the error. Day 31 hit the same error, but there `train.py` was off limits.

## 🚀 Run and Verify

```bash
cd /root/code/fraud-detection
./check_determinism.sh; echo "exit=$?"
md5sum reports/metrics_run_*.json
```

The probe runs the trainer three times, writes `metrics_run_1.json` to `metrics_run_3.json`, and diffs each adjacent pair. Pass means exit `0` and identical hashes.

Check the runs in MLflow:

```python
df = mlflow.search_runs(experiment_names=["fraud-detection-repro"])
print(df[["tags.mlflow.runName", "status", "metrics.accuracy", "metrics.f1_score"]])
```

`repro-run-1` and `repro-run-2` must show identical metrics.

## ⚠️ Common Issues

- **Seeding only one place:** seeding the split but not the forest (or the reverse) still gives different results.
- **Different seed values in different calls:** use one `SEED` constant.
- **Passing the seed too late:** `random_state` goes in the constructor, not set afterwards.
- **Failed runs left behind:** a crashed first attempt leaves a FAILED run with the same name. Delete it before the real probe.
- **Stale report files:** remove old `reports/metrics_run_*.json` before retesting.
- **Probe fails with a crash, not a diff:** read stderr first. A missing metrics file means the script never reached the write step.
- **`n_jobs` and parallelism:** not needed for this task and a possible source of surprises, so leave it out.

## 📝 Key Takeaway

**Reproducibility means finding every source of randomness (data splits, bootstrap sampling, feature subsets, weight init) and seeding each one explicitly. Compare more than the headline metrics, since feature importances expose randomness that accuracy can hide.**