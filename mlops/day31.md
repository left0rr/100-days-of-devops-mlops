# MLOps Day 31 — Fix a Broken Config-Driven Training Setup

## 🎯 Task

Fix `/root/code/fraud-detection/configs/train_config.yaml` so the config-driven trainer (`src/models/train.py`, not editable) runs successfully, logs one run with the estimator's hyperparameters to the `fraud-detection` experiment, and saves `/root/code/fraud-detection/models/model.pkl`.

## 🧠 Concepts

- Config-driven training (no hardcoded values in code)
- YAML config as the contract between the team and the trainer
- Estimator registry (`type` name resolved to a sklearn class)
- Hyperparameters forwarded as `**kwargs` to the constructor
- MLflow params, metrics and model logging
- Reading error messages in order: each failure hides the next one

## 🔧 Commands

Run from the project directory, not from `/root/code`:

```bash
cd /root/code/fraud-detection
python src/models/train.py
```

Final config shape:

```yaml
model:
  type: RandomForestClassifier
  n_estimators: 100
  max_depth: 5
  random_state: 42
data:
  train_path: /root/code/fraud-detection/data/train.csv
  target_column: is_fraud
output:
  model_path: /root/code/fraud-detection/models/model.pkl
mlflow:
  tracking_uri: http://localhost:5000
  experiment_name: fraud-detection
```

## 🧬 How the Trainer Reads the Config

```text
model.type            -> picks the class from ESTIMATOR_REGISTRY
model.<everything else> -> passed to the constructor as kwargs and logged as run params
data.train_path / target_column -> dataset and label
output.model_path     -> joblib.dump target
mlflow.*              -> tracking URI and experiment
```

Everything under `model:` except `type` goes straight into the constructor, so the keys must be valid parameters of that exact class, with exact case. `c` fails where `C` works, and `n_estimators` crashes `LogisticRegression`.

## ✅ Verify

```bash
ls -l /root/code/fraud-detection/models/model.pkl
python3 -c "
import mlflow
mlflow.set_tracking_uri('http://localhost:5000')
df = mlflow.search_runs(experiment_names=['fraud-detection'])
print(df[['status']]); print(df.filter(like='params.').T)
"
```

Expected: `model.pkl` present, run params listing `model_type` and the hyperparameters.


## ⚠️ Common Issues

- **Case-sensitive kwargs:** `C` vs `c`, `max_iter` vs `maxiter`.
- **Target column typo:** compare with the "Available columns" list in the error.

## 📝 Key Takeaway

**In a config-driven pipeline the YAML is the only thing you can change, so every error is a mismatch between the config and what the code reads. Fix them one at a time from the error message, and separate config bugs from environment issues like library version mismatches.**