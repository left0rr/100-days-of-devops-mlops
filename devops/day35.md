# DevOps Day 35 — Install Docker and Docker Compose

## 🎯 Task

On App Server 2 (`stapp02`, CentOS Stream 9), install `docker-ce` and the Docker Compose plugin so that `docker compose version` works, and start the `docker` service.

## 🧠 Concepts

- Docker Engine (`docker-ce`), CLI, and `containerd`
- Third-party yum repositories (`yum-config-manager`)
- Compose v2 as a CLI plugin (`docker compose`) vs the old standalone `docker-compose`
- `systemctl enable --now`
- Why `sudo` is needed without `docker` group membership

## 🔧 Commands

```bash
ssh steve@stapp02

sudo yum install -y yum-utils
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo

sudo yum install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin

sudo systemctl enable --now docker
```

### Verify

```bash
docker --version
sudo docker compose version
sudo systemctl is-active docker
sudo systemctl is-enabled docker
```

Expected: versions printed, `active`, `enabled`.

## 📦 Packages

| Package | Provides |
|---|---|
| `docker-ce` | The Docker Engine daemon |
| `docker-ce-cli` | The `docker` command |
| `containerd.io` | The container runtime Docker builds on |
| `docker-compose-plugin` | `docker compose` (v2) |

## ⚠️ Common Issues

- **`No match for argument: docker-ce`:** the Docker repo wasn't added.
- **Conflicts with `podman`, `runc`, `buildah`:** retry with `--allowerasing` after reading what gets removed.
- **`docker compose` not found:** the plugin package is missing, `docker-compose` (hyphen) is a different tool.
- **Daemon not running after install:** installing doesn't start it, use `systemctl enable --now docker`.
- **Permission denied on the socket:** use `sudo`, or add the user to the `docker` group only if the task allows it.
- **Wrong server:** the task covers `stapp02` only.

## 📝 Key Takeaway

**Docker isn't in the default CentOS repos, so add Docker's repository first. Compose now ships as a plugin of the Docker CLI, and installing a service doesn't start it until you run `systemctl enable --now`.**