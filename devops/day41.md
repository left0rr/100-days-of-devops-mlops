# DevOps Day 41 — Build a Custom Apache Image with a Dockerfile

## 🎯 Task

On App Server 3, create `/opt/docker/Dockerfile` (capital `D`) that builds from `ubuntu:24.04`, installs `apache2`, and configures it to listen on port `3000`, without changing any other Apache setting.

## 🧠 Concepts

- Dockerfile instructions: `FROM`, `RUN`, `EXPOSE`, `CMD`
- Image layers and why `apt-get update` and install share one `RUN`
- Non-interactive installs (`-y`, `DEBIAN_FRONTEND=noninteractive`)
- Apache port config on Debian/Ubuntu: `ports.conf` and the default virtual host
- A container lives as long as its main process, so Apache runs in the foreground

## 🔧 Dockerfile

```dockerfile
FROM ubuntu:24.04

RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y apache2 \
    && rm -rf /var/lib/apt/lists/*

RUN sed -i 's/^Listen 80$/Listen 3000/' /etc/apache2/ports.conf \
    && sed -i 's/<VirtualHost \*:80>/<VirtualHost *:3000>/' /etc/apache2/sites-available/000-default.conf

EXPOSE 3000

CMD ["apache2ctl", "-D", "FOREGROUND"]
```

## ✅ Verify

```bash
cd /opt/docker
docker build -t apache-test .
docker run -d --name apache-test -p 3000:3000 apache-test
curl -sI http://localhost:3000 | head -3
docker rm -f apache-test
```

Expected: `HTTP/1.1 200 OK`.

## ⚠️ Common Issues

- **File name:** `Dockerfile` with a capital `D`, in `/opt/docker/`.
- **Port changed in one file only:** change both `ports.conf` and the virtual host.
- **Container exits at once:** Apache must run in the foreground (`apache2ctl -D FOREGROUND`).
- **Build hangs or fails on a prompt:** use `-y` and `DEBIAN_FRONTEND=noninteractive`.
- **Stale package lists:** keep `apt-get update` and `apt-get install` in the same `RUN`.
- **Extra Apache changes:** the task forbids them, so leave the document root and other settings alone.
- **`AH00558` FQDN warning:** harmless.
- **`EXPOSE` is documentation:** publishing a port needs `-p` at run time.

## 📝 Key Takeaway

**A Dockerfile is a repeatable recipe for an image. Pin the base image, install and configure in as few layers as makes sense, and finish with a foreground command so the container stays alive. Always build and run it once to prove it works.**