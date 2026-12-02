# MLOps Day 26 — MLflow Model Signature

## 🎯 Task

Complete `/root/code/log_with_signature.py` so the logged model carries an enforced input schema (`amount`, `num_txn`) in the `fraud-signature` experiment.

## 🧠 Concepts

- MLflow model signature (input and output schema)
- `infer_signature(inputs, outputs)`
- Input example
- Schema enforcement at predict time
- Signature as a contract between training and serving

## 🔧 Commands

```python
from mlflow.models import infer_signature

with mlflow.start_run():
    signature = infer_signature(X, preds)

    mlflow.sklearn.log_model(
        model,
        name="model",
        signature=signature,
        input_example=X,
    )
```

Run the script:

```bash
cd /root/code
/root/code/ml-env/bin/python log_with_signature.py
```

Expected output:

```text
model logged to the fraud-signature experiment
```

## ✅ Verify enforcement

```python
m = mlflow.pyfunc.load_model(f"runs:/{run_id}/model")
print(m.metadata.signature)

m.predict(pd.DataFrame({"amount": [100.0], "num_txn": [3]}))  # works
m.predict(pd.DataFrame({"amount": [100.0]}))                  # raises MlflowException
```

Expected: the full frame predicts, the frame missing `num_txn` is rejected.

## 📋 Signature Contents

| Part | Source | Example |
|---|---|---|
| Inputs | Columns of `X` | `amount: double`, `num_txn: long` |
| Outputs | `preds` | tensor or column of ints |
| Input example | `input_example=X` | Stored as `input_example.json` |

## ⚠️ Common Issues

- **`infer_signature` result not assigned:** leaving `signature = None` logs the model with no schema.
- **Empty `signature=` argument:** syntax error, pass the variable.
- **Swapped arguments:** order is `(inputs, outputs)`.
- **Missing `input_example`:** the task needs both signature and example.
- **`name` vs `artifact_path`:** `name` is for MLflow 3.x, 2.x uses `artifact_path`.
- **Dtype mismatch:** values must be convertible to the inferred types.

## 📝 Key Takeaway

**A model signature is the input/output contract stored with the model. Infer it from real training data, log it with the model, and malformed requests get rejected at the boundary instead of failing silently.**