# DevOps Day 39 — Create an Image from a Container

## 🎯 Task

On App Server 2 (`stapp02`), create an image `cluster:devops` from the running container `ubuntu_latest`.

## 🧠 Concepts

- `docker commit` (container to image)
- Image name and tag (`repository:tag`)
- Container layer vs image layers
- Volumes are not part of a commit
- Commit vs Dockerfile build

## 🔧 Commands

```bash
ssh steve@stapp02

docker ps
docker commit ubuntu_latest cluster:devops
```

Use `sudo` if the user can't reach the Docker socket.

### Verify

```bash
docker images cluster
docker run --rm cluster:devops ls /
```

Expected: `cluster` with tag `devops`, created just now.

## 🔄 How It Works

```text
base image layers (read-only)
        +
container layer (the developer's changes)
        |
   docker commit
        v
new image: base layers + one new layer with the changes
```

## ⚠️ Common Issues

- **Swapped arguments:** `docker commit CONTAINER IMAGE`, the container goes first.
- **Wrong container name:** check `docker ps` (or `docker ps -a`).
- **Uppercase in the image name:** repository names must be lowercase.
- **Volume data missing:** committed images contain only the container filesystem, not mounted volumes.
- **Permission denied on the socket:** use `sudo docker commit ...`.
- **Expecting a reproducible build:** a commit has no recipe, use a Dockerfile for that.

## 📝 Key Takeaway

**`docker commit` turns a container's current state into a new image, which makes it a quick way to back up changes made inside a container. For anything you need to rebuild or share, write the same steps in a Dockerfile.**