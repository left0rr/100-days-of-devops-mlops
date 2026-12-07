# DevOps Day 30 — Reset Git History and Force Push

## 🎯 Task

In `/usr/src/kodekloudrepos/blog` on the Storage Server, reset the branch so only two commits remain, `initial commit` and `add data.txt file`, and push the result.

## 🧠 Concepts

- `git reset --hard` vs `--soft` vs `--mixed`
- Rewriting history vs `git revert`
- Non-fast-forward push rejection
- `--force` and `--force-with-lease`
- `git reflog` as a safety net
- `safe.directory` ownership check

## 🔧 Commands

```bash
ssh natasha@ststor01
cd /usr/src/kodekloudrepos/blog

sudo git log --oneline
sudo git reset --hard <hash of "add data.txt file">
sudo git push origin master --force
```

`sudo` is used because the clone is root-owned in this lab (check with `ls -ld .git`).

### Verify

```bash
sudo git log --oneline
sudo git status
sudo git ls-remote origin
```

Expected:

```text
<hash> add data.txt file
<hash> initial commit
```

## 🔄 Reset Modes

| Mode | Moves branch | Index | Working tree |
|---|---|---|---|
| `--soft` | Yes | Kept | Kept |
| `--mixed` (default) | Yes | Reset | Kept |
| `--hard` | Yes | Reset | Reset, changes discarded |

## 🔄 Revert vs Reset

| Command | History | Use when |
|---|---|---|
| `git revert` | Preserved, adds a new commit | Commit already shared (day 27) |
| `git reset --hard` | Rewritten, commits dropped | History must be cleaned, then force push |

## ⚠️ Common Issues

- **Used `git revert`:** it adds commits, the task wants only two in history.
- **`--soft` or `--mixed`:** leaves changes behind, the work tree isn't clean.
- **Wrong hash:** confirm the message with `git show <hash>`.
- **Push rejected (non-fast-forward):** expected after a reset, use `--force` or `--force-with-lease`.
- **Forgot to push:** the remote still has the old commits.
- **`dubious ownership` / `Permission denied`:** the repo is root-owned, use `sudo git`.
- **Dropped commits aren't gone yet:** `git reflog` still lists them locally until garbage collection.

## 📝 Key Takeaway

**`git reset --hard <commit>` rewrites a branch back to a chosen commit, and a force push makes the remote match. Use it to clean history on test repos, and prefer `revert` for anything shared.**