# DevOps Day 37 — Copy a File into a Running Container

## 🎯 Task

On App Server 3 (`stapp03`), copy the encrypted file `/tmp/nautilus.txt.gpg` from the Docker host into the running container `ubuntu_latest` at `/opt/`, without modifying the file.

## 🧠 Concepts

- `docker cp` between host and container
- Container name vs ID
- Checksums (`sha256sum`) to prove a file is unchanged
- Running a command in a container with `docker exec`
- Encrypted files stay untouched (binary, do not open or edit)

## 🔧 Commands

```bash
ssh banner@stapp03

docker ps
sha256sum /tmp/nautilus.txt.gpg

docker cp /tmp/nautilus.txt.gpg ubuntu_latest:/opt/
```

### Verify

```bash
docker exec ubuntu_latest ls -l /opt/nautilus.txt.gpg
docker exec ubuntu_latest sha256sum /opt/nautilus.txt.gpg
```

Expected: the file exists in `/opt/` and both checksums are identical.

## 🔄 docker cp Direction

```text
host -> container:   docker cp /host/path  CONTAINER:/container/path
container -> host:   docker cp CONTAINER:/container/path  /host/path
```

The `CONTAINER:` prefix marks the container side. `docker cp` runs on the host and works on running and stopped containers.

## ⚠️ Common Issues

- **Missing colon:** `docker cp file ubuntu_latest/opt/` is read as a local path. Write `ubuntu_latest:/opt/`.
- **Wrong container name:** check `docker ps` (or `docker ps -a` for stopped ones).
- **Run inside the container:** `docker cp` is a host command.
- **File changed:** don't decrypt, edit, rename or re-save it. Compare checksums.
- **Permission denied on the Docker socket:** use `sudo docker cp` if the user isn't in the `docker` group.
- **Wrong server:** the file and the container are on `stapp03`.

## 📝 Key Takeaway

**`docker cp` moves files between the host and a container byte for byte, so it's the right tool when a file must arrive unchanged. Prove it with a checksum on both sides.**