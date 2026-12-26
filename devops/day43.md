# DevOps Day 43 — Run an Nginx Container with a Published Port

## 🎯 Task

On App Server 3 (`stapp03`), pull `nginx:stable`, create a container named `ecommerce` from it, map host port `5002` to container port `80`, and keep it running.

## 🧠 Concepts

- `docker pull` and image tags
- `docker run -d --name <name> -p HOST:CONTAINER <image>`
- Port publishing: the container's port 80 reachable on the host's 5002
- Options before the image, the container command after it
- Running vs exited containers

## 🔧 Commands

```bash
ssh banner@stapp03

docker pull nginx:stable
docker run -d --name ecommerce -p 5002:80 nginx:stable
```

### Verify

```bash
docker ps --filter name=ecommerce
docker port ecommerce
curl -sI http://localhost:5002 | head -3
```

Expected: `Up`, `80/tcp -> 0.0.0.0:5002`, and `HTTP/1.1 200 OK`.

## 🧩 Command Anatomy

```text
docker run  -d  --name ecommerce  -p 5002:80  nginx:stable
            │   │                 │           └─ image:tag
            │   │                 └─ host port : container port
            │   └─ container name
            └─ detached (background)
```

## ⚠️ Common Issues

- **Ports reversed:** `-p 5002:80` is host:container. `80:5002` exposes the wrong port.
- **Options after the image:** they go to nginx, which exits immediately.
- **Wrong tag:** the task requires `stable`, not `latest`.
- **`container name "/ecommerce" is already in use`:** `docker rm -f ecommerce`, then run again.
- **`port is already allocated`:** another process or container uses 5002.
- **Container not in `docker ps`:** it exited, check `docker ps -a` and `docker logs`.

## 📝 Key Takeaway

**`-p HOST:CONTAINER` publishes a container port on the host, and everything before the image name is a Docker option while everything after it is the container's command. Confirm with `docker port` and a real `curl`, not only `docker ps`.**