# DevOps Day 27 — Revert a Git Commit

## 🎯 Task

In `/usr/src/kodekloudrepos/cluster` on the Storage Server, revert the latest commit (`HEAD`) so the repo returns to the `initial commit` state, using the commit message `revert cluster`.

## 🧠 Concepts

- `git revert` vs `git reset`
- Reverting creates a new commit that undoes an earlier one
- History is preserved, nothing is deleted
- `--no-commit` / `--no-edit`
- `git log --oneline`, `git diff`

## 🔧 Commands

```bash
ssh natasha@ststor01
cd /usr/src/kodekloudrepos/cluster

sudo git log --oneline -5
sudo git revert --no-commit HEAD
sudo git commit -m "revert cluster"
```

`sudo` is used because the clone is root-owned in this lab (check with `ls -ld .git`).

### Verify

```bash
sudo git log --oneline -4
sudo git status
sudo git diff HEAD~2 HEAD
```

Expected:

```text
<hash> revert cluster
<hash> <the bad commit>
<hash> initial commit
```

The `git diff` output is empty: the working tree matches the initial commit.

## 🔄 Revert vs Reset

| Command | What it does | History |
|---|---|---|
| `git revert HEAD` | Adds a new commit that undoes HEAD | Preserved, safe for shared branches |
| `git reset --hard HEAD~1` | Moves the branch back and drops the commit | Rewritten, risky once pushed |

Revert is the right tool when a bad commit is already shared, because other clones keep a consistent history.

## ⚠️ Common Issues

- **Used `git reset --hard`:** the task wants a new revert commit, not a rewritten history.
- **Wrong message:** it must be exactly `revert cluster` in lowercase, not the default `Revert "..."`.
- **Editor opens:** plain `git revert HEAD` opens vim with the default message. Use `--no-commit` then `git commit -m`, or `--no-edit` then `--amend -m`.
- **HEAD is a merge commit:** `git revert` needs `-m 1` to pick the parent to keep.
- **`dubious ownership` / `Permission denied`:** the repo is root-owned, use `sudo git`.
- **`Please tell me who you are`:** set `user.name` and `user.email` in the repo with `git config`.
- **Pushing:** not requested, so do not push.

## 📝 Key Takeaway

**`git revert` undoes a commit by adding a new one, keeping history intact. Use it instead of `reset` for anything already shared, and set the message explicitly when the task dictates it.**