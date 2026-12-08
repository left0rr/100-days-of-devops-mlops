# MLOps Day 30 — Promote, Serve and Monitor a Model

## 🎯 Task

Promote the best `fraud-detection-v2` run to a registered model `fraud-detector-v2` with a `champion` alias, serve it on port 5001, and add `/root/code/monitor.sh` that probes `/health` and exits 0 when healthy.

## 🧠 Concepts

- Model Registry promotion with aliases
- Selecting the best run by metric (`search_runs` with `order_by`)
- `mlflow models serve` and `models:/<name>@<alias>` URIs
- `--env-manager=local`
- Health checks and exit codes for monitoring

## 🔧 Commands

```python
runs = c.search_runs([exp.experiment_id], order_by=["metrics.f1_score DESC"])
best = runs[0]
mv = mlflow.register_model(f"runs:/{best.info.run_id}/model", "fraud-detector-v2")
c.set_registered_model_alias("fraud-detector-v2", "champion", mv.version)
```

Serve:

```bash
export MLFLOW_TRACKING_URI=http://localhost:5000
nohup setsid mlflow models serve -m "models:/fraud-detector-v2@champion" \
  -p 5001 -h 0.0.0.0 --env-manager=local > /tmp/serve.log 2>&1 &
```

Monitor script:

```bash
#!/bin/bash
code=$(curl -s -o /dev/null -w "%{http_code}" --max-time 5 http://localhost:5001/health)
[ "$code" = "200" ] && { echo "healthy ($code)"; exit 0; } || { echo "unhealthy ($code)"; exit 1; }
```

## ✅ Verify

```bash
ss -lntp | grep 5001
curl -i http://localhost:5001/health
/root/code/monitor.sh; echo "exit=$?"
```

Expected: port 5001 listening, `200 OK`, `healthy (200)`, `exit=0`.

## 🔄 Lifecycle

```text
experiment runs -> best f1_score -> registry version -> @champion alias
                                                          |
                                           mlflow models serve :5001
                                                          |
                                                 monitor.sh /health
```

## ⚠️ Common Issues

- **Wrong model name:** `fraud-detector-v2`, not `fraud-detector`.
- **No `MLFLOW_TRACKING_URI` in the serving shell:** the `models:/` URI cannot resolve.
- **Server killed with the terminal:** use `nohup setsid`.
- **Port 5001 in use:** check `ss -lntp` and `/tmp/serve.log`.
- **Monitor written before the server is up:** confirm the port is listening first.
- **Script not executable:** `chmod +x`.
- **Wrong exit code:** check the HTTP status, since plain `curl` exits 0 even on a 500.
- **Assuming the best run by name:** sort by `f1_score`.

## 📝 Key Takeaway

**Promotion is a registry alias, serving is a process resolving that alias, and monitoring is a script whose exit code tells automation whether the endpoint is alive. Resolving by alias means a future promotion only moves `champion`.**