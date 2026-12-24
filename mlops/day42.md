# MLOps Day 42 — Define a Feast Feature View (Entity + Field Schema)

## 🎯 Task

In `/root/code/fraud-detection/feature_repo/features.py`, set the `customer` entity's join key to `customer_id` and declare the `customer_transaction_features` view's served schema (`amount` Float32, `hour` Int64, `num_tx_past_day` Int64) to match `data/transactions.parquet`, then re-apply the registry.

## 🧠 Concepts

- Entity: the thing features describe, identified by a join key
- Feature view: a named group of features read from a source
- `Field(name, dtype)`: schema must match the source columns and types
- Labels (`is_fraud`) are not served features
- `feast apply` writes the definitions to the registry
- The UI reads the registry at startup

## 🐛 What Was Wrong

| Item | Draft | Fix |
|---|---|---|
| Entity join key | `["id"]` (not in the source) | `["customer_id"]` |
| `amount` dtype | `String` | `Float32` |
| `hour`, `num_tx_past_day` | missing | `Field(..., dtype=Int64)` |

## 🔧 The Fix

```python
customer = Entity(
    name="customer",
    join_keys=["customer_id"],
    value_type=ValueType.INT64,
    description="Customer identifier keyed by the transactions source.",
)

schema=[
    Field(name="amount", dtype=Float32),
    Field(name="hour", dtype=Int64),
    Field(name="num_tx_past_day", dtype=Int64),
],
```

Check the source types first:

```bash
python3 -c "import pandas as pd; print(pd.read_parquet('data/transactions.parquet').dtypes)"
```

## ✅ Verify

```bash
cd /root/code/fraud-detection/feature_repo
feast apply
feast entities describe customer
feast feature-views describe customer_transaction_features
```

Expected: join key `customer_id`, three features with the source-matching types, and no `is_fraud`. Then refresh the Feast UI (restart `feast ui` if it still shows the draft).

## ⚠️ Common Issues

- **Join key not in the source:** a placeholder name fails at retrieval time, not at apply time.
- **Type mismatch:** `String` for `amount` is the planted bug, and `Float64` or `Int32` would also be wrong.
- **Serving the label:** `is_fraud` must stay out of the schema.
- **Entity `value_type` vs the column type:** keep `ValueType.INT64` only if `customer_id` is an integer column.
- **Applying from the wrong folder:** run it where `feature_store.yaml` is.
- **Registry still shows the draft:** re-run `feast apply` after every edit.
- **UI shows old values:** it loads the registry at startup, restart it.
- **Editing the data or the config:** both must remain intact.

## 📝 Key Takeaway

**A feature view is a contract between the data source and the model: names and types must match the source exactly, labels stay out, and the registry only changes when you re-apply.**