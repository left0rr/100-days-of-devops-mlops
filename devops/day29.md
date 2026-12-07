# DevOps Day 29 — Pull Request Review Workflow in Gitea

## 🎯 Task

Max pushed `story/fox-and-grapes` to Gitea. Get it into `master` through a reviewed pull request:

- Open a PR titled `Added fox-and-grapes story` from `story/fox-and-grapes` into `master` as `max`.
- Add `tom` as a reviewer.
- Log in as `tom`, review, and merge the PR.

## 🧠 Concepts

- Pull requests (PRs) as a review gate
- Protecting `master` from direct pushes
- Source branch vs destination branch
- Reviewer vs assignee
- Separation of duties: author does not approve own work
- Feature branch workflow

## 🔧 Steps

### Inspect the clone (as max)

```bash
ssh max@ststor01
cd ~/<repo-dir>
git log
git branch -a
```

Confirm Sarah's story and the commit history, including author and message.

### Create the PR (Gitea UI, as max)

1. Open the Gitea UI from the top bar and log in as `max`.
2. Open the repo, then **Pull Requests** then **New Pull Request**.
3. Base: `master` (destination), compare: `story/fox-and-grapes` (source).
4. Title: `Added fox-and-grapes story`, then create.

### Request review (as max)

1. Open the new PR.
2. **Reviewers** on the right, add `tom`.

### Review and merge (as tom)

1. Log out of max, log in as `tom`.
2. Open the PR, review **Files changed**, approve.
3. Merge the PR.

## ✅ Verify

```bash
git fetch origin
git log origin/master --oneline -5
```

Expected: the story commit is now on `master`. In the UI the PR shows as merged by `tom`.

## 🔀 Flow

```text
story/fox-and-grapes --PR--> master
   (max pushes)       (tom reviews + merges)
```

## ⚠️ Common Issues

- **Source and destination swapped:** pull from `story/fox-and-grapes` into `master`.
- **Wrong PR title:** must match `Added fox-and-grapes story` exactly.
- **Merged as max:** tom must review and merge.
- **Assignee instead of reviewer:** use the **Reviewers** field.
- **Merge blocked:** submit an approving review before clicking merge.
- **Wrong session:** log out of max before logging in as tom.
- **Missing screenshots:** UI tasks need them for review.

## 📝 Key Takeaway

**A pull request turns a merge into a reviewed decision: work lives on a branch, a second person approves it, and only then does it reach `master`.** Protecting `master` this way keeps it always reviewed and releasable.