# DevOps Day 23 — Fork a Repository in Gitea

## 🎯 Task

Log in to the Gitea server as `jon` and fork `sarah/story-blog` under the `jon` user.

## 🧠 Concepts

- Git hosting servers (Gitea)
- Forks vs clones
- Upstream and fork relationship
- Repository ownership (user vs organization)
- Fork-based contribution workflow

## 🔧 Steps (UI)

1. Open the Gitea UI from the top bar.
2. Log in as `jon`.
3. Open `sarah/story-blog`.
4. Click **Fork**.
5. Keep owner `jon` and name `story-blog`, then confirm.

## ✅ Verify

- The new repo `jon/story-blog` opens.
- It shows "forked from sarah/story-blog" under the title.
- It appears in `jon`'s repository list.
- Screenshot taken for review.

## 🍴 Fork vs Clone

| Action | Where it happens | Result |
|---|---|---|
| Fork | On the Git server | Your own server-side copy, linked to the original |
| Clone | On your machine | Local working copy of one repo |

Typical flow: fork on the server, clone your fork locally, push changes to it, then open a pull request to the original.

## ⚠️ Common Issues

- **Wrong owner:** the fork must be under `jon`, not another user or org.
- **Changed repo name:** keep `story-blog`.
- **Wrong login:** confirm you are logged in as `jon` before forking.
- **Missing screenshot:** UI tasks need a screenshot for review.

## 📝 Key Takeaway

**A fork gives a developer their own server-side copy of a project, so they can work freely and propose changes back to the original through a pull request.**