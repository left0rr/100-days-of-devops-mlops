# DevOps Day 28 — Cherry-pick a Commit and Push

## 🎯 Task

In `/usr/src/kodekloudrepos/ecommerce` on the Storage Server, take the single commit `Update info.txt` from the `feature` branch, apply it to `master`, and push `master` to origin. The rest of `feature` must stay out of `master`.

## 🧠 Concepts

- `git cherry-pick` vs `git merge`
- Commit hashes change when a commit is copied
- Finding a commit with `git log <branch> --oneline`
- Resolving cherry-pick conflicts
- `safe.directory` ownership check

## 🔧 Commands

```bash
ssh natasha@ststor01
cd /usr/src/kodekloudrepos/ecommerce

sudo git log feature --oneline
sudo git checkout master
sudo git cherry-pick <hash>
sudo git push origin master
```

`sudo` is used because the clone is root-owned in this lab (check with `ls -ld .git`).

### Verify

```bash
sudo git log --oneline -3
sudo git status
sudo git ls-remote origin
```

Expected: `Update info.txt` is the top commit on `master`, and origin's `master` has the same hash as local.

## 🍒 Cherry-pick vs Merge

| Command | What it brings to `master` |
|---|---|
| `git merge feature` | Every commit from `feature` |
| `git cherry-pick <hash>` | Only the chosen commit, copied with a new hash |

Use cherry-pick when a branch is still in progress and only one finished change should be released.

## ⚠️ Common Issues

- **Used `git merge`:** it pulls in unfinished work. Use `cherry-pick`.
- **Wrong commit:** confirm the message is exactly `Update info.txt` with `git show <hash>`.
- **Wrong branch:** run `git checkout master` before cherry-picking.
- **Conflict:** fix the file, `git add` it, then `git cherry-pick --continue`. Abort with `git cherry-pick --abort`.
- **Different hash on `master`:** expected, cherry-pick creates a copy of the commit.
- **Forgot to push:** the task requires `git push origin master`.
- **`dubious ownership` / `Permission denied`:** the repo is root-owned, use `sudo git`.

## 📝 Key Takeaway

**`git cherry-pick` copies one commit onto the current branch, so finished work can ship without dragging along the rest of an in-progress branch. Finish by pushing and checking with `git ls-remote origin`.**