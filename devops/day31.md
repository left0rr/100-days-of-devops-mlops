# DevOps Day 31 — Restore a Git Stash and Push

## 🎯 Task

In `/usr/src/kodekloudrepos/apps` on the Storage Server, restore the stash `stash@{1}`, then commit and push the changes to origin.

## 🧠 Concepts

- `git stash` and the stash stack
- `stash@{n}` identifiers (0 is the newest)
- `git stash pop` vs `git stash apply`
- Inspecting a stash with `git stash show -p`
- Commit and push after restoring
- `safe.directory` ownership check

## 🔧 Commands

```bash
ssh natasha@ststor01
cd /usr/src/kodekloudrepos/apps

sudo git stash list
sudo git stash show -p stash@{1}
sudo git stash pop stash@{1}

sudo git add .
sudo git commit -m "Restore stashed changes"
sudo git push origin master
```

`sudo` is used because the clone is root-owned in this lab (check with `ls -ld .git`).

### Verify

```bash
sudo git log --oneline -3
sudo git status
sudo git stash list
sudo git ls-remote origin
```

Expected: new commit on top, clean tree, origin matches local, and the restored stash is gone from the list.

## 📦 Stash Reference

| Command | Purpose |
|---|---|
| `git stash` | Save working changes and clean the tree |
| `git stash list` | List stashes, newest is `stash@{0}` |
| `git stash show -p stash@{n}` | Show the diff of one stash |
| `git stash apply stash@{n}` | Restore, keep the stash entry |
| `git stash pop stash@{n}` | Restore and delete the stash entry |
| `git stash drop stash@{n}` | Delete a stash |

## ⚠️ Common Issues

- **Wrong stash:** plain `git stash pop` restores `stash@{0}`, the task wants `stash@{1}`.
- **Popping twice:** indexes shift after a pop, a second pop restores a different stash.
- **Conflicts on pop:** the stash is kept, resolve the files, `git add`, then commit.
- **Braces in the shell:** quote it as `'stash@{1}'` if needed.
- **Forgot to push:** the remote must contain the commit.
- **`dubious ownership` / `Permission denied`:** the repo is root-owned, use `sudo git`.
- **`Please tell me who you are`:** set `user.name` and `user.email` in the repo with `git config`.

## 📝 Key Takeaway

**A stash is a numbered stack of saved work. Address the exact entry with `stash@{n}`, restore it, then commit and push so the recovered work reaches the remote.**