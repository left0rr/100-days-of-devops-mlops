# MLOps Day 37 — Fix a Four-Stage Training Pipeline's Inter-Stage Wiring

## 🎯 Task

Fix a four-stage pipeline (preprocess, featurize, train, evaluate) run by `run_pipeline.py` under one MLflow run:

- Each stage must read its immediate predecessor's output, not an earlier stage's.
- The orchestrator must log the config params and final metrics to a single run in the `training-pipeline` experiment.

## 🧠 Concepts

- Pipeline stages chained through config paths (`data:` section)
- Silent miswiring: the pipeline "succeeds" while outputs never flow downstream
- One MLflow run per pipeline execution (params in, metrics out)
- Indexing a config dict loaded from YAML
- Fail-fast stage execution with `subprocess`
- Verifying data flow with row counts, column names, and the model's `feature_names_in_`

## 🔗 Intended Data Flow

```text
raw/train.csv -> preprocess -> processed/train_clean.csv
              -> featurize  -> features/features.csv (adds amount_log)
              -> train      -> models/model.pkl + features/test_set.csv
              -> evaluate   -> reports/evaluation.json
```

## 🐛 Bugs Found

| Bug | Symptom | Fix |
|---|---|---|
| `train.py` read the wrong upstream file (raw, then processed after a half-fix) | Model lacks `amount_log`, test set lacks `amount_log` | `features_path = config["data"]["features_path"]` |
| Config params not logged | Run has no params | `mlflow.log_param(..., config["model"][...])` |
| Metrics not logged | Run has no metrics | Read `report_path` JSON, `log_metric` each value |

The first fix attempt changed `raw_path` to `processed_path`, which still skipped featurize. The variable was named `features_path`, so the line looked right while reading the wrong file.

## 🔧 The Fix

Orchestrator (`run_pipeline.py`):

```python
# TODO 1
mlflow.log_param("model_type", config["model"]["type"])
mlflow.log_param("n_estimators", config["model"]["n_estimators"])
mlflow.log_param("max_depth", config["model"]["max_depth"])

# TODO 2 (after the stage loop)
with open(config["output"]["report_path"]) as f:
    report = json.load(f)
for name, value in report.items():
    mlflow.log_metric(name, float(value))
mlflow.log_artifact(config["output"]["model_path"])
```

## ✅ Verify

```bash
python run_pipeline.py
wc -l data/processed/train_clean.csv data/features/features.csv data/raw/train.csv
head -1 data/features/test_set.csv
python3 -c "
import joblib
print(list(joblib.load('models/model.pkl').feature_names_in_))
"
```

Result:

```text
amount,hour,num_tx_past_day,amount_log,is_fraud
['amount', 'hour', 'num_tx_past_day', 'amount_log']
193 lines in processed and features CSVs, 201 raw
metrics: accuracy 0.637931, f1 0.461538, roc_auc 0.595139
```

Preprocess dropped 8 rows (`amount < 50` and duplicates), and featurize only adds a column, so processed and features have the same row count.

## ⚠️ Common Issues

- **Wrong variable, right-looking name:** `features_path = config["data"]["processed_path"]` reads processed data. Check the value, not the name.
- **Row counts can't catch every miswiring:** processed and features have equal rows, so check columns too. `feature_names_in_` on the model is the definitive test.
- **Undefined metric variables:** `f1_score`, `accuracy` and `roc_auc` don't exist in the orchestrator. Read them from the report JSON.
- **Success message hides miswiring:** a stage reading the wrong path still exits 0.
- **Config edits:** the config is correct and stays intact, the fix lives in the stage script and the orchestrator.

## 📝 Key Takeaway

**A pipeline that exits 0 isn't proof that data flowed through it. Verify what each stage actually consumed, down to the columns the model saw, and track the whole run in one MLflow run so params and metrics stay together.**