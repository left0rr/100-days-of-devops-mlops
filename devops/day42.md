# DevOps Day 42 — Create a Docker Macvlan Network

## 🎯 Task

On App Server 2 (`stapp02`), create a Docker network named `ecommerce` using the `macvlan` driver with subnet `192.168.0.0/24` and IP range `192.168.0.0/24`.

## 🧠 Concepts

- Docker network drivers: `bridge`, `host`, `none`, `overlay`, `macvlan`
- Macvlan: containers get their own MAC and an IP on the physical network
- `--subnet` vs `--ip-range`
- `docker network create`, `inspect`, `ls`

## 🔧 Commands

```bash
ssh steve@stapp02

docker network create -d macvlan \
  --subnet=192.168.0.0/24 \
  --ip-range=192.168.0.0/24 \
  ecommerce
```

### Verify

```bash
docker network ls --filter name=ecommerce
docker network inspect ecommerce --format '{{.Driver}} {{range .IPAM.Config}}{{.Subnet}} {{.IPRange}}{{end}}'
```

Expected: `macvlan 192.168.0.0/24 192.168.0.0/24`.

## 🔄 Bridge vs Macvlan

| Driver | How containers appear | Typical use |
|---|---|---|
| `bridge` | Behind NAT on a private Docker bridge, ports mapped to the host | Default, most apps |
| `macvlan` | Separate device on the LAN with its own MAC and IP | Legacy apps or tools that need a direct LAN address |

## ⚠️ Common Issues

- **Wrong server or name:** the network must exist on App Server 2 as `ecommerce`.
- **Flag spelling:** it is `--ip-range`, not `--iprange`.
- **`Pool overlaps with other one on this address space`:** another network already uses that subnet, inspect the existing ones.
- **Parent interface:** not requested here. In real setups choose it with `-o parent=<nic>`.
- **Host cannot reach macvlan containers directly:** a kernel limitation, needs a macvlan sub-interface on the host as a workaround.
- **Permission denied on the socket:** use `sudo docker`.

## 📝 Key Takeaway

**A Docker network's driver decides how containers attach to the outside world. Macvlan gives them a first-class presence on the LAN, so subnet planning matters: the range must fit the real network and not overlap anything that exists.**