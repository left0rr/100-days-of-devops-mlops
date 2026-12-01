# MLOps Day 25 — MLflow Model Registry

## 🎯 Task

Register two runs from the `fraud-detection` experiment as versions of a new model `fraud-detector`, add a model-level description mentioning `fraud`, and assign aliases:

- v1 (baseline run, f1 0.80): alias `challenger`
- v2 (improved run, f1 0.89): alias `champion`

## 🧠 Concepts

- MLflow Model Registry
- Registered models vs model versions
- Sequential version numbers
- Model aliases (replacing the deprecated stages)
- Model-level vs version-level description
- Champion/challenger pattern

## 🔧 Steps (UI)

1. Open the `baseline` run, then Artifacts, then **Register model**, then **Create New Model** named `fraud-detector`. This becomes v1.
2. Open the `improved` run, then **Register model**, then select the existing `fraud-detector`. This becomes v2.
3. Open Model registry, then `fraud-detector`, and add a description such as `Fraud detection model for xFusionCorp transactions`.
4. On v1, add alias `challenger`. On v2, add alias `champion`.

## 🐍 Equivalent in Python

```python
import mlflow

mlflow.set_tracking_uri("http://localhost:5000")
client = mlflow.MlflowClient()

# runs:/<run_id>/model creates a new version of the registered model
mlflow.register_model("runs:/<baseline_run_id>/model", "fraud-detector")
mlflow.register_model("runs:/<improved_run_id>/model", "fraud-detector")

client.update_registered_model("fraud-detector", description="Fraud detection model for xFusionCorp transactions")
client.set_registered_model_alias("fraud-detector", "challenger", 1)
client.set_registered_model_alias("fraud-detector", "champion", 2)
```

## ✅ Verify

```python
m = client.get_registered_model("fraud-detector")
print(m.description)
for v in client.search_model_versions("name='fraud-detector'"):
    print(v.version, v.run_id, v.aliases)
```

Expected: v1 has `challenger`, v2 has `champion`, and the run IDs match baseline and improved.

## 🏷️ Aliases vs Stages

| Mechanism | Status | Behavior |
|---|---|---|
| Stages (`Staging`, `Production`) | Deprecated | Fixed set of labels |
| Aliases (`champion`, `challenger`) | Current | Custom names, each pointing to one version |

Consumers can load a model by alias, for example `models:/fraud-detector@champion`, so promoting a new model only means moving the alias.

## ⚠️ Common Issues

- **Wrong registration order:** v1 must be baseline, v2 improved. Version numbers are sequential and cannot be reassigned.
- **Description on a version instead of the model:** the task wants the model-level description.
- **Duplicate or renamed model:** the second run must be registered to the existing `fraud-detector`, not a new model.
- **No Register button:** the run has no logged model artifact.
- **Alias on the wrong version:** an alias points to one version only, check v1 and v2 separately.

## 📝 Key Takeaway

**The Model Registry turns run artifacts into named, versioned models, and aliases like `champion` and `challenger` let ops track which version serves production without hardcoding version numbers.**