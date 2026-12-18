# DevOps Day 38 — Pull and Re-tag a Docker Image

## 🎯 Task

On App Server 1 (`stapp01`), pull `busybox:musl` and re-tag it as `busybox:blog`.

## 🧠 Concepts

- `docker pull` and image tags
- `docker tag SOURCE TARGET`
- A tag is a name that points at an image ID, not a copy of the image
- `docker images` to compare IDs

## 🔧 Commands

```bash
ssh tony@stapp01

docker pull busybox:musl
docker tag busybox:musl busybox:blog
```

### Verify

```bash
docker images busybox
```

Expected: two rows, `musl` and `blog`, with the same IMAGE ID.

## 🏷️ How Tags Work

```text
busybox:musl  ──┐
                ├──> image ID 1a2b3c... (one image, stored once)
busybox:blog  ──┘
```

Re-tagging adds a name. It copies no data and uses no extra disk.

## ⚠️ Common Issues

- **Swapped arguments:** the source image goes first, the new tag second.
- **Pulled without the tag:** `docker pull busybox` gets `latest`, not `musl`.
- **Different IMAGE IDs:** the tag was applied to the wrong image.
- **`docker commit` / `docker build`:** these create new images, a re-tag does not.
- **Removing the source tag:** the task needs both names to exist.

## 📝 Key Takeaway

**`docker tag` gives an existing image an additional name without copying it, so verify that both tags show the same IMAGE ID.**