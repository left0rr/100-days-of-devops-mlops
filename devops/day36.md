# DevOps Day 36 — Run an Nginx Container

## 🎯 Task

On App Server 1 (`stapp01`), create a container named `nginx_1` from the `nginx:alpine` image and keep it in the `running` state.

## 🧠 Concepts

- `docker run` and its argument order
- Container names (`--name`) vs random names
- Detached mode (`-d`)
- Image tags (`nginx:alpine`)
- Running vs exited containers (`docker ps` vs `docker ps -a`)
- Exit codes

## 🔧 Commands

```bash
ssh tony@stapp01

docker run -d --name nginx_1 nginx:alpine
```

### Verify

```bash
docker ps
docker inspect -f '{{.State.Status}}' nginx_1
```

Expected: `nginx_1` with image `nginx:alpine` and status `Up ...`, and `running`.

## 🧩 Command Anatomy

```text
docker run  -d  --name nginx_1  nginx:alpine  [command and args]
            │   │               │             └─ passed to the container
            │   │               └─ image:tag
            │   └─ container name
            └─ detached (background)
```

Everything after the image belongs to the container's command, not to Docker.

## ⚠️ Common Issues

- **Random name like `lucid_pascal`:** no `--name` was recognised. Remove the stray container with `docker rm <name>`.
- **Container missing from `docker ps`:** it exited. Use `docker ps -a` and `docker logs <name>`.
- **Wrong tag:** the task requires `alpine`, not `latest`.

## 📝 Key Takeaway

**`docker run` reads options up to the image name and treats everything after it as the container's own command. A container that exits right away is not a Docker failure, so check `docker ps -a` and the exit code before blaming the image.**