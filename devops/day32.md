# DevOps Day 32 — Rebase a Feature Branch onto Master

## 🎯 Task

In the clone of `/opt/blog.git` under `/usr/src/kodekloudrepos`, rebase `feature` onto `master` without losing any `feature` commits and without a merge commit, then push.

## 🧠 Concepts

- `git rebase` vs `git merge`
- Linear history
- Commits are rewritten (new hashes) during a rebase
- Force push after a rewrite, `--force-with-lease`
- Conflict handling during a rebase
- `safe.directory` ownership check

## 🔧 Commands

```bash
ssh natasha@ststor01
cd /usr/src/kodekloudrepos/blog

sudo git checkout master
sudo git pull origin master
sudo git checkout feature
sudo git rebase master
sudo git push origin feature --force-with-lease
```

`sudo` is used because the clone is root-owned in this lab (check with `ls -ld .git`).

### Verify

```bash
sudo git log --oneline --graph --all -10
sudo git status
sudo git ls-remote origin
```

Expected: a linear history with `feature` commits on top of `master`, and origin's `feature` matching local.

## 🔄 Merge vs Rebase

```text
before:   master:  A - B - C
          feature: A - B - D - E

merge:    feature: A - B - D - E - M      (M = merge commit, D/E keep hashes)
rebase:   feature: A - B - C - D' - E'    (no merge commit, D'/E' are new hashes)
```

| Command | History | Merge commit |
|---|---|---|
| `git merge master` | Branches, keeps original hashes | Yes |
| `git rebase master` | Linear, commits replayed with new hashes | No |

## ⚠️ Common Issues

- **Used `git merge`:** it adds a merge commit, which the task forbids.
- **Wrong direction:** be on `feature` and run `git rebase master`.
- **Conflicts:** fix the files, `git add`, then `git rebase --continue`. Back out with `git rebase --abort`.
- **Push rejected (non-fast-forward):** expected after a rebase, use `--force-with-lease`.
- **Check nothing was lost:** `git log master..feature --oneline` should list all your feature commits.
- **Stale master:** pull `master` first so you rebase onto the newest commits.
- **`dubious ownership` / `Permission denied`:** the repo is root-owned, use `sudo git`.
- **Shared branches:** rebasing rewrites history, so tell anyone else using `feature` to reset to the new version.

## 📝 Key Takeaway

**Rebase moves a branch's commits onto a new base, giving a linear history without a merge commit. Because the commits get new hashes, the push needs a force, so use `--force-with-lease` and verify with `git ls-remote origin`.**