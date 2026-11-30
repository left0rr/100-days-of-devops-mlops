# DevOps Day 24 — Create a Git Branch

## 🎯 Task

On the Storage Server, create a new branch `xfusioncorp_demo` from `master` in `/usr/src/kodekloudrepos/demo`, without changing any code.

## 🧠 Concepts

- Git branches
- Creating a branch from a specific base
- `git checkout -b` / `git switch -c`
- `safe.directory` (Git ownership safety check)
- Local vs remote branches

## 🔧 Commands

```bash
ssh natasha@ststor01
cd /usr/src/kodekloudrepos/demo

git config --global --add safe.directory /usr/src/kodekloudrepos/demo
git status
git checkout -b xfusioncorp_demo master
```

- `safe.directory` is needed because the repo is owned by a different user. It edits only natasha's own Git config.
- Passing `master` as the start point guarantees the branch is based on it.

### Verify

```bash
git branch
git status
git log --oneline -3
```

Expected:

```text
* xfusioncorp_demo
  master
```

## ⚠️ Common Issues

- **`fatal: detected dubious ownership`:** Git blocks repos owned by another user. Fix with `git config --global --add safe.directory <path>`.
- **Wrong branch name:** it must be exactly `xfusioncorp_demo`.
- **Wrong base branch:** without an explicit start point, the branch starts from whatever is checked out.
- **Code changes:** the task forbids them, so do not edit, add, or commit files.
- **Using `sudo`:** can create root-owned files in the repo. Run as natasha.

## 📝 Key Takeaway

**A branch is a lightweight pointer to a commit. Name the base explicitly with `git checkout -b <new> <base>` so the new branch starts exactly where the task says.**