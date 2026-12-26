# MLOps Day 43 — Materialize Features and Read Them from the Online Store

## 🎯 Task

Fix `materialize.sh` so `./materialize.sh` populates the Feast online store, then author `fetch_features.py` to read features back with `store.get_online_features()` and write `online_features.json` with a non-null `amount` for a known customer.

## 🧠 Concepts

- Offline store (history) vs online store (latest value per entity)
- Materialization: copying feature values from offline to online
- `feast materialize-incremental <end_date>` and its watermark
- The feature view TTL decides the start of the first run
- `get_online_features(features=[...], entity_rows=[...])`
- Unknown entity keys return `null`

## 🐛 The Bug

```bash
END_DATE="1970-12-31T00:00:00"   # before every event in the source
```

The source events run from 2024-01-01 to 2024-01-09. With an end date in 1970 the window contains nothing, so zero rows are written and Feast reports no error.

## 🔧 The Fix

```bash
END_DATE="2024-12-31T00:00:00"

feast materialize-incremental "$END_DATE"
```

Check the data range and TTL first:

```bash
python3 -c "
import pandas as pd
df = pd.read_parquet('data/transactions.parquet')
print(df['event_timestamp'].min(), df['event_timestamp'].max())
"
grep -n "ttl" features.py
```

The TTL here is 3650 days, so the first run starts at about 2016-12-28, before any event.

`fetch_features.py`:

```python
result = store.get_online_features(
    features=[
        "customer_transaction_features:amount",
        "customer_transaction_features:hour",
        "customer_transaction_features:num_tx_past_day",
    ],
    entity_rows=[{"customer_id": i} for i in range(1, 6)],
).to_dict()
```

## ✅ Verify

```bash
./materialize.sh
ls -l data/online_store.db
python3 fetch_features.py
cat online_features.json
```

Result:

```text
online_store.db: 16384 bytes
customer_id:     [1, 2, 3, 4, 5]
amount:          [822.43, 802.94, 214.62, 222.44, 868.53]
hour:            [2, 19, 4, 1, 0]
num_tx_past_day: [1, 0, 2, 2, 5]
```

The source has 20 customers (ids 1 to 20), so ids 1 to 5 all exist and none came back null. The data runs from 2024-01-01 to 2024-01-09 and the TTL is 3650 days, so the first run starts around 2016-12-28 and an end date of 2024-12-31 covers every event.

Expected: `online_store.db` at 16 KB, and `online_features.json` with a non-null `amount` for customers that exist in the source.

## ⚠️ Common Issues

- **End date before the data:** zero rows written, no error. This was the bug.
- **End date so late that the TTL-based start skips the data:** zero rows again, so check the data range and the TTL.
- **Ids not in the source:** online lookups return `null` for unknown entities.
- **Wrong id type:** `customer_id` is an INT64 entity, so pass ints.
- **Feature reference format:** `view_name:feature_name`.
- **Wrong working directory:** `FeatureStore(repo_path=".")` needs the folder with `feature_store.yaml`.
- **Only the newest value is kept online:** several events per customer collapse to the latest one before the end date.
- **The UI does not show materialization:** inspect the online store from the terminal.

## 📝 Key Takeaway

**Materialization is the pipeline that moves the latest feature values from the offline history to the online store, and its time window decides what gets copied. A window that misses the data fails silently, so check the date range, and always read features back to prove the online store is populated.**