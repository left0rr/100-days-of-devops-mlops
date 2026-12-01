# DevOps Day 25 — Branch, Commit, Merge and Push

## 🎯 Task

In `/usr/src/kodekloudrepos/ecommerce` on the Storage Server:

- Create branch `xfusion` from `master`.
- Copy `/tmp/index.html` into the repo, then add and commit it on `xfusion`.
- Merge `xfusion` into `master`.
- Push both `master` and `xfusion` to origin (`/opt/ecommerce.git`).

## 🧠 Concepts

- Feature branch workflow
- `git checkout -b <new> <base>`
- `git merge` and fast-forward merges
- `git push origin <branch>`
- Local clone vs bare origin
- `safe.directory` ownership check

## 🔧 Commands (what actually worked)

The clone was root-owned, so natasha got `Permission denied`. Every write operation needed `sudo`:

```bash
ssh natasha@ststor01
cd /usr/src/kodekloudrepos/ecommerce

sudo git checkout -b xfusion master
sudo cp /tmp/index.html .
sudo git add index.html
sudo git commit -m "added index.html"

sudo git checkout master
sudo git merge xfusion

sudo git push origin master
sudo git push origin xfusion
```

### Verify

```bash
sudo git log --oneline --graph --all
sudo git ls-remote origin
```

## ⚠️ Common Issues

- **`Permission denied` on `.git/refs/...lock` or `index.lock`:** the repo is owned by root. Check with `ls -ld .git`. Use `sudo` for each Git write, or `chown` if the task allows it.
- **`cp: cannot create regular file './index.html'`:** same cause, the working tree is root-owned.
- **`dubious ownership` on push:** Git also checks the origin (`/opt/ecommerce.git`). `sudo git push` avoids it, or add that path as a `safe.directory`.
- **Commit author is root:** expected when committing with sudo.
- **Typo in branch name on push:** `error: src refspec fusion does not match any` means the branch name is wrong. Check `git branch`.
- **Only one branch pushed:** push `master` and `xfusion` separately.
- **Fast-forward merge:** `master` had no new commits, so no merge commit is created.

## 📝 Key Takeaway

**Check who owns the repo before choosing between natasha and sudo. When the clone is root-owned, `sudo git` is the practical way to commit and push, and `git ls-remote origin` confirms both branches landed.**
