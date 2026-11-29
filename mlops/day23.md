# MLOps Day 23 — Triage MLflow Runs

## 🎯 Task

Triage ten runs in the `fraud-detection` experiment using the MLflow UI:

- Among runs with `f1_score > 0.85`, tag the single highest as `review-status=shortlisted`.
- Tag every run with `f1_score < 0.75` as `review-status=rejected`.
- All other runs must have no `review-status` tag.

## 🧠 Concepts

- MLflow run search and filter syntax
- Compare view for side-by-side runs
- Run-level tags vs experiment-level tags
- Triage as a review workflow (shortlist, reject, leave untouched)

## 🔧 Steps (UI)

1. Open the `fraud-detection` experiment.
2. Filter candidates in the Search bar:

```text
metrics.f1_score > 0.85
```

3. Select the candidates and open **Compare** to see params and metrics side by side.
4. On the best run's page, add the tag `review-status = shortlisted`.
5. Filter the under-performers:

```text
metrics.f1_score < 0.75
```

6. Add the tag `review-status = rejected` to each of those runs.
7. Clear the filter and confirm the remaining runs carry no `review-status` tag.

## 🔎 Search Syntax

```text
metrics.f1_score > 0.85
metrics.f1_score < 0.75
params.n_estimators = '100'
tags.review-status = 'rejected'
metrics.f1_score > 0.85 and metrics.accuracy > 0.8
```

Metrics are compared as numbers. Params and tags are strings, so values need quotes.

## ✅ Verify

```python
import mlflow

mlflow.set_tracking_uri("http://localhost:5000")
df = mlflow.search_runs(experiment_names=["fraud-detection"])
cols = ["run_id", "metrics.f1_score", "tags.review-status"]
print(df[cols].sort_values("metrics.f1_score", ascending=False).to_string())
```

Expected: one `shortlisted` on the top run above 0.85, `rejected` on every run below 0.75, `NaN` everywhere else.

## ⚠️ Common Issues

- **Tagging the second-best candidate:** only the single highest run above 0.85 is shortlisted.
- **Boundary values:** `> 0.85` and `< 0.75` are strict, so exactly 0.85 or 0.75 gets no tag.
- **Leftover tags:** delete a wrong `review-status` tag instead of leaving it on a middle-band run.
- **Run tags vs experiment tags:** this task needs run-level tags, set on the run page.
- **Deleting instead of tagging:** "flag for removal" means the `rejected` tag, not deleting the run.
- **Filter still active:** clear the Search bar before judging the full list.

## 📝 Key Takeaway

**Search narrows, Compare decides, tags record the decision.** Run-level tags like `review-status` turn a review into queryable metadata, so shortlists and rejections survive without deleting any data.