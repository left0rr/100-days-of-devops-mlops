# MLOps Day 39 — Make a PyTorch Trainer Device-Aware with Checkpointing

## 🎯 Task

Fix `/root/code/fraud-detection/src/models/train_pytorch.py` so it runs on whatever accelerator the host exposes (CUDA or CPU), logs the device it actually used to MLflow, and writes resumable per-epoch checkpoints.

## 🧠 Concepts

- Device-agnostic PyTorch code (`torch.device`, `.to(device)`)
- `torch.cuda.is_available()` for runtime detection
- Model and tensors must live on the same device
- Checkpoints: model state, optimizer state, epoch and loss
- `state_dict` vs a full checkpoint dict
- Logging the real device instead of a hardcoded value

## 🐛 Bugs Found

| Bug | Symptom | Fix |
|---|---|---|
| `model.cuda()` | `AssertionError: Torch not compiled with CUDA enabled` | `model = FraudNet().to(device)` |
| `X_t.cuda()`, `y_t.cuda()` | Would fail on the next line | `X_t.to(device)`, `y_t.to(device)` |
| `log_param("device", "cuda")` | Run reports `cuda` on a CPU-only host | `log_param("device", device.type)` |
| No checkpointing | Interrupted training cannot resume | Save every 10th epoch (TODO) |

## 🔧 The Fix

```python
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

model = FraudNet().to(device)

with mlflow.start_run(run_name="fraud-mlp"):
    mlflow.log_param("device", device.type)

    xb = X_t.to(device)
    yb = y_t.to(device)

    for epoch in range(EPOCHS):
        ...
        if epoch % 10 == 0:
            torch.save(
                {
                    "epoch": epoch,
                    "model_state_dict": model.state_dict(),
                    "optimizer_state_dict": optimizer.state_dict(),
                    "loss": final_loss,
                },
                os.path.join(CHECKPOINT_DIR, f"ckpt_epoch_{epoch}.pt"),
            )
```

Run it:

```bash
cd /root/code/fraud-detection
python src/models/train_pytorch.py
```

## ✅ Verify

```bash
ls -l models/fraud_model.pt checkpoints/
grep -n "\.cuda()" src/models/train_pytorch.py
python3 -c "
import mlflow, torch
mlflow.set_tracking_uri('http://localhost:5000')
df = mlflow.search_runs(experiment_names=['pytorch-training'])
print(len(df), 'run(s)'); print(df[['status','params.device','metrics.final_loss']])
print(list(torch.load('checkpoints/ckpt_epoch_10.pt').keys()))
"
```

Result:

```text
1 run(s): FINISHED, params.device=cpu, final_loss=0.611017
['epoch', 'model_state_dict', 'optimizer_state_dict', 'loss']
checkpoints: ckpt_epoch_0.pt, ckpt_epoch_10.pt, ckpt_epoch_20.pt
```

## 🔄 Resuming From a Checkpoint

```python
ckpt = torch.load(path, map_location=device)
model.load_state_dict(ckpt["model_state_dict"])
optimizer.load_state_dict(ckpt["optimizer_state_dict"])
start_epoch = ckpt["epoch"] + 1
```

`map_location=device` lets a checkpoint saved on a GPU load on a CPU-only machine.

## ⚠️ Common Issues

- **Fixing the model but not the tensors:** a leftover `X_t.cuda()` just moves the crash one line down.
- **Mismatched devices:** a model on one device and inputs on another raises a runtime error.
- **Hardcoded device string:** it logs a wrong value without crashing, so the run looks fine and lies.
- **Weights-only checkpoints:** resuming also needs the optimizer state (momentum, step counts).
- **Wrong file names:** the checker looks for `ckpt_epoch_*.pt` in `checkpoints/`.
- **Leftover runs:** a first wrong run (`device=cuda`) stays in the experiment. Delete it so exactly one run remains.
- **Loss spike at epoch 1 (561.98):** the features are unscaled, so the first SGD steps overshoot. Out of scope here, but standardize inputs in a real project.

## 📝 Key Takeaway

**Write PyTorch code against a `device` variable instead of assuming CUDA, and log that variable instead of a literal. Checkpoints should hold everything needed to resume, which means model state, optimizer state, epoch and loss.**