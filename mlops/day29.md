# MLOps Day 29 — MLflow with PostgreSQL and SeaweedFS Artifact Store

## 🎯 Task

The shared MLflow server writes run metadata to PostgreSQL but artifacts never reach the `mlflow-artifacts` bucket in SeaweedFS. Fix `/root/code/start-mlflow.sh`, restart the server, and rerun the smoke test so one round trip stores metadata in Postgres and the model in SeaweedFS.

## 🧠 Concepts

- Backend store (metadata, PostgreSQL) vs artifact store (files, S3-compatible)
- Proxied artifact serving (`--artifacts-destination`)
- `MLFLOW_S3_ENDPOINT_URL` for non-AWS S3 backends
- boto3 credentials via `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`
- Server-side vs client-side configuration

## 🔍 Diagnosis

```bash
cat /root/code/start-mlflow.sh
python3 /root/code/log_test_run.py
tail -50 /tmp/mlflow.log
```

Symptoms: the run shows up in the UI, but `log_model` fails with `too many 500 error responses` on `/api/2.0/mlflow-artifacts/artifacts/...`, and the bucket stays empty.

Root cause: the script set the S3 credentials but not the endpoint, so boto3 on the server talked to AWS instead of SeaweedFS.

## 🔧 Fix

```bash
export MLFLOW_S3_ENDPOINT_URL=http://localhost:8333
export AWS_ACCESS_KEY_ID=weedadmin
export AWS_SECRET_ACCESS_KEY=weedadmin123

exec mlflow server \
  --backend-store-uri postgresql://mlflow:mlflow123@localhost:5432/mlflow \
  --artifacts-destination s3://mlflow-artifacts \
  --host 0.0.0.0 --port 5000 \
  --allowed-hosts '*' --cors-allowed-origins '*'
```

Restart and retest:

```bash
/root/code/restart-mlflow.sh
python3 /root/code/log_test_run.py
```

## ✅ Verify

```bash
docker exec mlflow-db psql -U mlflow -d mlflow -c "select run_uuid, status from runs;"
```

SeaweedFS Filer: `/buckets/mlflow-artifacts/` contains `MLmodel` and the model file.

## 🗺️ Flow

```text
client -> MLflow server :5000 -> PostgreSQL :5432   (metadata)
                             -> SeaweedFS S3 :8333  (artifacts)
```

With `--artifacts-destination`, the server proxies uploads, so only the server needs the S3 endpoint and credentials.

## ⚠️ Common Issues

- **Credentials set, endpoint missing:** boto3 defaults to AWS, requests fail, client sees 500.
- **Server not restarted:** script edits only apply after `restart-mlflow.sh`.
- **Wrong port:** `8333` is the S3 API, `8888` is the Filer UI.
- **Fix applied on the client:** with proxied artifacts the server does the upload.
- **Run visible but bucket empty:** metadata and artifacts are separate paths, check both.
- **Real error hidden from client:** read `/tmp/mlflow.log` for the boto exception.

## 📝 Key Takeaway

**MLflow has two independent stores: metadata and artifacts. A run appearing in the UI only proves the backend store works, so always check the artifact store too. Non-AWS S3 needs the endpoint URL set explicitly.**