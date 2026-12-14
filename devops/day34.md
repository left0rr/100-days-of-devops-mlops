# DevOps Day 34 — Server-side post-update Hook for Release Tags

## 🎯 Task

In `/usr/src/kodekloudrepos/blog` on the Storage Server, merge `feature` into `master`. Before pushing, create an executable `post-update` hook in the bare repo `/opt/blog.git/hooks/` that tags `master` as `release-<YYYY-MM-DD>` whenever `master` is pushed. Push to test it, without changing repository or directory permissions.

## 🧠 Concepts

- Git hooks: client-side vs server-side
- `post-update` runs on the receiving (bare) repo after a push, with the updated refs as arguments
- Hooks must be executable and start with a shebang
- Release tags and `git tag -f`
- `date +%F` for `YYYY-MM-DD`
- A hook in the clone's `.git/hooks` never runs on a push

## 🔧 Commands

```bash
ssh natasha@ststor01
cd /usr/src/kodekloudrepos/blog

sudo git checkout master
sudo git pull origin master
sudo git merge feature

sudo tee /opt/blog.git/hooks/post-update > /dev/null <<'EOF'
#!/bin/bash
for ref in "$@"; do
  if [ "$ref" = "refs/heads/master" ]; then
    tag="release-$(date +%F)"
    git tag -f "$tag" refs/heads/master
    echo "post-update: tagged master as $tag"
  fi
done
EOF
sudo chmod +x /opt/blog.git/hooks/post-update

sudo git push origin master
```

`sudo` is used because the clone and the bare repo are root-owned in this lab.

### Verify

```bash
sudo git -C /opt/blog.git tag
sudo git -C /opt/blog.git rev-parse refs/heads/master release-$(date +%F)^{commit}
```

Expected: `release-<today>` exists and points to the same commit as `master`.

## 🪝 Hook Reference

| Hook | Where it runs | When |
|---|---|---|
| `pre-commit` | Client | Before a commit is created |
| `pre-push` | Client | Before a push is sent |
| `pre-receive` | Server | Before refs are updated, can reject the push |
| `post-receive` | Server | After refs are updated, receives old/new/ref on stdin |
| `post-update` | Server | After refs are updated, receives ref names as arguments |

## ⚠️ Common Issues

- **Hook placed in the clone:** `.git/hooks` of the clone never runs on a push. Use the bare repo's `hooks/`.
- **Not executable:** git ignores the hook silently. Check with `ls -l`.
- **Hook created after the push:** the tag is missing, push again. If `master` is up to date, Git skips the hook entirely.
- **Wrong hook name:** it must be exactly `post-update`.
- **Missing shebang:** the first line must be `#!/bin/bash`.
- **Tag already exists:** use `git tag -f` so a second push on the same day updates the tag.
- **Wrong date format:** `date +%F` gives `YYYY-MM-DD`.
- **Tag pointing at the wrong commit:** use `refs/heads/master`, not `HEAD`.
- **Altering permissions:** the task forbids it, so only `chmod +x` the hook file, and use `sudo` for writes.

## 📝 Key Takeaway

**Server-side hooks live in the bare repository and fire on pushes from anyone, which makes them the right place to enforce release automation such as tagging. A hook needs the right name, location, shebang and execute bit, or Git skips it without any error.**