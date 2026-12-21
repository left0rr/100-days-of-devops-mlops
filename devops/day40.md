# DevOps Day 40 — Install and Configure Apache Inside a Container

## 🎯 Task

On App Server 2, in the running container `kkloud`: install `apache2` with apt, make Apache listen on port `8083` on all addresses, and leave Apache running and the container up.

## 🧠 Concepts

- `docker exec` to run commands in a running container
- Non-interactive `apt-get install -y`
- Apache on Debian/Ubuntu: `ports.conf` and the default virtual host
- `Listen 8083` (all interfaces) vs `Listen 127.0.0.1:8083`
- Containers usually have no systemd: `service` / `apache2ctl`
- Verifying from the host through the container IP

## 🔧 Commands

The server and user come from the Details panel. After a lab reload the mapping changed, and this run was on `stapp01` as `tony`.

```bash
ssh tony@stapp01

docker exec kkloud apt-get update
docker exec kkloud apt-get install -y apache2

docker exec kkloud sed -i 's/^Listen 80$/Listen 8083/' /etc/apache2/ports.conf
docker exec kkloud sed -i 's/<VirtualHost \*:80>/<VirtualHost *:8083>/' /etc/apache2/sites-available/000-default.conf

docker exec kkloud apache2ctl configtest
docker exec kkloud service apache2 start
```

### Verify

```bash
docker exec kkloud grep -n "8083" /etc/apache2/ports.conf /etc/apache2/sites-available/000-default.conf
docker exec kkloud service apache2 status
IP=$(docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' kkloud)
curl -sI http://$IP:8083 | head -3
docker ps --filter name=kkloud
```

Result:

```text
/etc/apache2/ports.conf:5:Listen 8083
/etc/apache2/sites-available/000-default.conf:1:<VirtualHost *:8083>
Syntax OK
 * apache2 is running
HTTP/1.1 200 OK
kkloud   Up
```

## ⚠️ Common Issues

- **`invoke-rc.d: policy-rc.d denied execution of start`:** normal in containers. The package installs but does not start, so start Apache yourself.
- **`debconf: unable to initialize frontend`:** harmless, no terminal is attached.
- **`Unable to locate package apache2`:** run `apt-get update` first.
- **Only `ports.conf` changed:** change the `<VirtualHost *:80>` line in `000-default.conf` as well.
- **`Listen 127.0.0.1:8083`:** binds one address only, the task wants all.
- **`systemctl` fails:** "System has not been booted with systemd". Use `service apache2 start` or `apache2ctl start`.
- **`AH00558` FQDN warning:** harmless, `configtest` still says `Syntax OK`.
- **Apache stopped after a container restart:** it is not started automatically, rerun `service apache2 start`.
- **Container stopped:** keep it running, do not stop or remove it.

## 📝 Key Takeaway

**Commands run with `docker exec` can't answer prompts, so every install needs `-y`. Apache's port has to change in two places (`ports.conf` and the virtual host), and without systemd you start it with `service` or `apache2ctl`, then verify from outside the container.**