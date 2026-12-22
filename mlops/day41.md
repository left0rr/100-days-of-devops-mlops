# MLOps Day 41 — Scaffold a Feast Feature Repository and Build a Training Set

## 🎯 Task

Initialise a Feast repository under `/root/code/`, apply the registry, complete `build_training_set.py` so it builds a point-in-time training set with `get_historical_features`, and confirm the project in the Feast UI.

## 🧠 Concepts

- Feast feature store: offline store (training) vs online store (serving)
- `feast init`, `feast apply`, `feast ui`
- Entities, feature views, feature services, the registry (`registry.db`)
- Point-in-time join: each training row gets the feature value as of its `event_timestamp`, so no future values leak in
- `entity_df` of `(driver_id, event_timestamp)` rows

## 🔧 Commands

```bash
cd /root/code
feast init feature_repo

cd /root/code/feature_repo/feature_repo
cat feature_store.yaml
feast apply
ls -l data/registry.db
```

`feast apply` must run from the folder that contains `feature_store.yaml`.

The TODO in `build_training_set.py`:

```python
training_df = store.get_historical_features(
    entity_df=entity_df,
    features=[
        "driver_hourly_stats:conv_rate",
        "driver_hourly_stats:acc_rate",
        "driver_hourly_stats:avg_daily_trips",
    ],
).to_df()
```

Run it, then start the UI after the apply:

```bash
cd /root/code
python3 build_training_set.py

cd /root/code/feature_repo/feature_repo
nohup feast ui --host 0.0.0.0 > /tmp/feast-ui.log 2>&1 &
```

## ✅ Verify

```bash
python3 -c "
import pandas as pd
df = pd.read_parquet('/root/code/training_set.parquet')
print(df.shape); print(list(df.columns)); print(df.isna().sum().to_dict())
"
tail -3 /tmp/feast-ui.log
```

Expected: 10 rows, columns `driver_id`, `event_timestamp`, `conv_rate`, `acc_rate`, `avg_daily_trips`, no NaNs, and the UI listening on port 8888 with the project listed.

## ⚠️ Common Issues

- **Placeholder left in place:** `training_df = entity_df` writes a file with only the two key columns and no error. Check the column list, not just that the script ran.
- **`feast apply` in the wrong folder:** "No feature_store.yaml found" means you are not in the inner `feature_repo/feature_repo`.
- **UI before apply:** the UI loads the registry at startup, so restart it if it was started too early.
- **Missing `.to_df()`:** `get_historical_features` returns a retrieval job, not a dataframe.
- **Feature reference format:** `view_name:feature_name`, and names must match the definitions exactly.
- **All NaN in the join:** entity timestamps outside the feature data or its TTL.
- **Warnings during apply:** the entity `value_type` deprecation and the on-demand feature view warning are harmless.

## 📝 Key Takeaway

**The offline store builds training data with a point-in-time join, so every row sees only feature values that existed at its timestamp. A script that writes a file without error can still be missing the work: check the columns of the output.**