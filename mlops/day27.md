# MLOps Day 27 — Pyfunc Wrapper with Preprocessing

## 🎯 Task

Complete `/root/code/predict_with_preprocessing.py`: scale inputs inside a custom pyfunc wrapper, load the `fraud-detector` champion model from the registry, run a batch prediction over `inputs.csv`, and write `predictions.csv` with a `prediction` column.

## 🧠 Concepts

- `mlflow.pyfunc.PythonModel` (custom wrapper)
- Preprocessing bundled with the model
- Loading from the registry by alias (`models:/<name>@<alias>`)
- Z-score scaling with per-column mean and std
- Batch prediction

## 🔧 Commands

```python
# TODO 1: inside ScaledPredictor.predict()
X_scaled = (X - self.mean) / self.std
return self.model.predict(X_scaled)

# TODO 2
inner_model = mlflow.pyfunc.load_model(MODEL_URI)

# TODO 3
inputs["prediction"] = predictor.predict(None, inputs.values)
inputs.to_csv(OUTPUT_CSV, index=False)
```

Run the script:

```bash
cd /root/code
python predict_with_preprocessing.py
```

## ✅ Verify

```bash
head -3 predictions.csv
wc -l predictions.csv
```

Expected: header with `prediction`, 11 lines total (header + 10 rows).

## 🔄 Flow

```text
inputs.csv -> mean/std -> ScaledPredictor.predict
                              |
                   (X - mean) / std
                              |
                  champion model (registry alias)
                              |
                     predictions.csv
```

## ⚠️ Common Issues

- **Missing `return` in `predict`:** the method returns `None` and the column is empty.
- **Wrong attribute names:** use `self.model`, `self.mean`, `self.std`.
- **Index written to CSV:** use `index=False`.
- **Adding the column before predicting:** the model would get an extra feature.
- **Schema enforcement error:** if the model has a column-based signature, pass a DataFrame with the original column names instead of a bare array.
- **Changing constants or signatures:** the task forbids it.

## 📝 Key Takeaway

**A pyfunc wrapper packages preprocessing with the model so callers send raw data. Loading by registry alias lets you promote a new champion without touching the serving code.**