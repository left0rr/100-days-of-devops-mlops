# DevOps Day 33 — Fix and Push Changes to a Gitea Repository

## 🎯 Task

As `max` on the Storage Server, get the changes in `/home/max/story-blog` pushed to origin:

- `story-index.txt` must list all 4 stories.
- Fix the typo `Mooose` to `Mouse` in "The Lion and the Mouse".

## 🧠 Concepts

- Pushing to an HTTP remote (Gitea) with credentials
- Reading `git status` and `git log --graph --all` before changing anything
- Ahead / behind / diverged branch states
- Fixing a typo across tracked files with `grep` and `sed`
- Committing a fix and pushing

## 🔍 Diagnose First

```bash
ssh max@ststor01
cd /home/max/story-blog
git status
git log --oneline --graph --all -10
cat story-index.txt
grep -rn "Mooose" .
```

What the output showed:

```text
Your branch is ahead of 'origin/master' by 1 commit.
* fd49bd9 (HEAD -> master) Added the fox and grapes story
*   0b84309 (origin/master, origin/HEAD) Merge branch 'story/frogs-and-ox'
...
./story-index.txt:1:1. The Lion and the Mooose
```

- The branch was only ahead, not diverged, so no merge or rebase was needed.
- `git push origin master` prompted for a username, so the push needed the Gitea credentials (`max` / his password).
- The index already had 4 titles, but title 1 contained the typo.

## 🔧 Fix

```bash
sed -i 's/Mooose/Mouse/g' story-index.txt
grep -rn "Mooose" .                      # must print nothing
cat story-index.txt                      # 4 titles, no typo

git add story-index.txt
git commit -m "Fix typo in Lion and the Mouse title"
git push origin master                   # enter max's Gitea credentials
```

If `grep` finds the typo in other files, fix those too before committing.

## ✅ Verify

```bash
git status
git log --oneline -3
git ls-remote origin
```

Expected: clean tree, and `refs/heads/master` on origin equal to the local `HEAD`. Also open the repo in the Gitea UI as `max` and take the screenshot the lab asks for.

## 🔀 Branch States

| `git status` says | Meaning | Push |
|---|---|---|
| ahead by N | Local has commits origin lacks | Works |
| behind by N | Origin has commits you lack | Pull first |
| diverged | Both have new commits | Pull (merge or rebase), resolve conflicts, then push |

## ⚠️ Common Issues

- **Username prompt on push:** HTTP remotes need credentials. Use the user the task names.
- **Push rejected (non-fast-forward):** origin moved. `git pull` (or `--rebase`), resolve conflicts, push. Never force-push over a teammate.
- **Conflict markers left in a file:** check with `grep -n "<<<<<<<\|>>>>>>>" file` before committing.
- **Typo in more than one file:** `grep -rn` shows every occurrence, not only the index.
- **Forgot `git add`:** a modified file stays out of the commit.
- **Wrong branch name:** use the branch `git status` shows (`master` here).
- **Missing screenshot:** UI-related labs ask for one in case the check fails.

## 📝 Key Takeaway

**Read the state before fixing: `git status` and `git log --graph --all` tell you whether a push is blocked by missing credentials, by diverged history, or by file content. Here the history was fine, so the work was a typo fix and an authenticated push.**