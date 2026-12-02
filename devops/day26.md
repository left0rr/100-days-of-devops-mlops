# DevOps Day 26 — Add a Git Remote and Push

## 🎯 Task

In `/usr/src/kodekloudrepos/media` on the Storage Server:

- Add a new remote `dev_media` pointing to `/opt/xfusioncorp_media.git`.
- Copy `/tmp/index.html` into the repo, then add and commit it on `master`.
- Push `master` to the `dev_media` remote.

## 🧠 Concepts

- Git remotes (`origin` is just a default name)
- `git remote add`, `git remote -v`
- One repo can push to several remotes
- `git push <remote> <branch>`
- Local-path remotes
- `safe.directory` ownership check

## 🔧 Commands

```bash
ssh natasha@ststor01
cd /usr/src/kodekloudrepos/media

sudo git remote add dev_media /opt/xfusioncorp_media.git
sudo git checkout master

sudo cp /tmp/index.html .
sudo git add index.html
sudo git commit -m "Add index.html"

sudo git push dev_media master
```

`sudo` is used because the clone is root-owned in this lab (check with `ls -ld .git`).

### Verify

```bash
sudo git remote -v
sudo git log --oneline -3
sudo git ls-remote dev_media
```

Expected:

```text
dev_media  /opt/xfusioncorp_media.git (fetch)
dev_media  /opt/xfusioncorp_media.git (push)
<hash>  refs/heads/master
```

## 🔗 Remote Management Reference

| Command | Purpose |
|---|---|
| `git remote -v` | List remotes and their URLs |
| `git remote add <name> <url>` | Add a new remote |
| `git remote set-url <name> <url>` | Change a remote's URL |
| `git remote remove <name>` | Delete a remote |
| `git push <remote> <branch>` | Push a branch to a specific remote |
| `git ls-remote <remote>` | Show refs on the remote |

## ⚠️ Common Issues

- **Wrong remote name or path:** must be `dev_media` and `/opt/xfusioncorp_media.git`. Fix with `git remote set-url`.
- **Pushing to `origin` by habit:** that updates `/opt/media.git`, not the new remote.
- **Wrong branch:** confirm you are on `master` before committing.
- **File not added:** `cp` leaves `index.html` untracked until `git add`.
- **`dubious ownership`:** can fire for both the clone and the remote repo. Use `sudo git` or add each path as a `safe.directory`.
- **`Permission denied` on `.git`:** the clone is root-owned, so write operations need `sudo`.
- **Rejected push:** the remote already has different history. Inspect with `git ls-remote` instead of forcing.

## 📝 Key Takeaway

**A remote is just a named URL. Add it with `git remote add`, then push to it by name. Always confirm with `git ls-remote <remote>` that the branch landed where the task says.**