# Basic Docker Guide

Learn the Docker model, core CLI workflow, images, registries, and container lifecycle.

## 1. Concepts and Setup

### Containers in simple terms

An image is a read-only package containing an application and the files it needs. A container is an instance created from that image. It has a writable runtime layer, but the image itself stays unchanged. If a container is removed, data written only to that temporary layer is removed too.

Think of an image as a recipe/package and a container as one running copy. The same image can start multiple containers with different names, ports, or configuration.

Containers share the host's operating-system kernel. They start quickly and usually use fewer resources than full virtual machines, which each run a guest OS. Containers provide process and resource isolation, but they are not a separate kernel or a security boundary equivalent to a VM.

### Main components

| Component | What it does |
| --- | --- |
| Docker CLI / client | Sends commands to a Docker Engine API endpoint |
| Docker daemon (`dockerd`) | Builds images and manages containers, networks, and volumes |
| Docker host | Machine or VM where the daemon and containers run |
| Image registry | Stores and distributes images; Docker Hub is one public registry |
| Dockerfile | Instructions used by a builder to create an image |
| Docker Compose | Describes and operates a group of related containers |

The client and daemon may be on different machines. A Docker context selects the endpoint the CLI contacts, so an accidental context switch can direct a command at the wrong host.

### Install and verify

Use Docker's official installation instructions for the target OS and organization. Do not install multiple Docker packages or follow a command list written for another distribution without checking the current instructions. On Linux, adding a user to the `docker` group grants powerful, effectively root-level access to the host.

```bash
docker --version       # CLI version
docker version         # Client and server versions
docker info            # Daemon, storage driver, runtime, and host details
docker context ls      # Available daemon endpoints
docker context show    # Current endpoint selection
```

**Important:** Before making changes on a remote host, inspect `docker context show` and `docker info`. If you use a remote context, verify its endpoint and environment first.

## 2. CLI, Images, and Registries

### Command shape and image names

```text
docker <object> <action> [options] [arguments]
```

Examples: `docker container ls`, `docker image ls`, `docker volume ls`.

An image reference is commonly `registry/namespace/name:tag`. If the registry is omitted, Docker normally uses Docker Hub. If the tag is omitted, Docker assumes `latest`; that is a default, not a guarantee that the image is newest or safe. Prefer an explicit, controlled tag for production releases.

### Frequently used image commands

| Command | Syntax / example | Use |
| --- | --- | --- |
| `docker image ls` | `docker image ls` | List local images |
| `docker image pull` | `docker image pull nginx:1.27` | Download an image without starting it |
| `docker image inspect` | `docker image inspect nginx:1.27` | Read image configuration, labels, digest, and layers metadata |
| `docker image history` | `docker image history myapp:1.0` | Inspect build history and layer sizes |
| `docker image tag` | `docker image tag myapp:1.0 registry.example.com/team/myapp:1.0` | Add another name to the same local image |
| `docker image rm` | `docker image rm nginx:1.27` | Remove an unused local image reference |

Useful output filters:

```bash
docker image ls --digests
docker image ls --filter "dangling=true"
docker image ls --format '{{.Repository}}:{{.Tag}} {{.ID}} {{.Size}}'
```

### Registry authentication and delivery

```bash
docker login registry.example.com
docker image tag myapp:1.0 registry.example.com/team/myapp:1.0
docker image push registry.example.com/team/myapp:1.0
docker image pull registry.example.com/team/myapp:1.0
```

Use the credential helper or approved CI secret store for authentication. For non-interactive login, pass a token through standard input (`--password-stdin`); avoid putting credentials directly in shell history, command arguments, Dockerfiles, or source control.

**Important:** Publish immutable release identifiers such as a version plus the source commit. Tags can be moved by registry publishers. For high-assurance deployments, record and deploy an image digest (`repository@sha256:...`) and promote the same built artifact through environments.

## 3. Container Lifecycle and Debugging

### Start and inspect containers

```bash
docker run --name web-test -d -p 8080:80 nginx:1.27
docker container ls                 # Running containers
docker container ls -a              # Running and stopped containers
docker container ls -q              # IDs only
docker container inspect web-test   # Full runtime configuration
```

`docker run` creates and starts a new container. A container has a unique ID and an optional human-readable name. Common options:

| Option | Meaning | Example |
| --- | --- | --- |
| `--name` | Assign a stable container name | `--name api` |
| `-d` / `--detach` | Run in the background | `-d` |
| `-it` | Interactive terminal (`-i` keeps input open; `-t` allocates a terminal) | `-it ubuntu:24.04 sh` |
| `--rm` | Remove the container after it exits | `--rm alpine:3.20 echo done` |
| `-p` | Publish a host port to a container port | `-p 127.0.0.1:8080:80` |
| `-e` / `--env-file` | Pass runtime environment values | `--env-file .env` |
| `--mount` | Attach a volume, bind path, or other mount | See storage section |
| `--network` | Attach to a network | `--network app-net` |
| `--restart` | Configure daemon restart behavior | `--restart unless-stopped` |

`EXPOSE` in a Dockerfile is image metadata/documentation. It does not publish a host port. Use `-p` or Compose `ports:` to make a port reachable from the host.

### Logs, shell access, and process inspection

```bash
docker logs --tail 100 --timestamps api
docker logs --since 10m -f api
docker exec -it api sh
docker exec api printenv
docker top api
docker stats --no-stream
docker inspect --format '{{json .State}}' api
```

| Command | What it tells you |
| --- | --- |
| `docker logs` | Standard output and standard error captured for the container |
| `docker exec` | Runs an additional process in a running container; it does not restart the main process |
| `docker top` | Processes visible in the container |
| `docker stats` | Live CPU, memory, network, and block I/O usage |
| `docker inspect` | Structured configuration and state, including mounts, ports, and exit details |

Use `sh` if the image has no Bash. Minimal production images may intentionally contain no shell or debugging tools; use logs, inspect, an approved debug container, or host-level observability instead of modifying the production image interactively.

### Stop, restart, remove

```bash
docker stop --time 20 api
docker start api
docker restart api
docker rm api                       # Only stopped containers
docker rm -f disposable-test        # Force stop and remove; use carefully
```

`docker stop` asks the main process to exit gracefully (typically `SIGTERM`) and then sends `SIGKILL` after the grace period. `docker kill` sends a signal immediately by default. Prefer graceful stop while diagnosing or supporting a production service.

`docker start` starts an existing stopped container with its existing configuration. To change image, environment, ports, or mounts, create a new container from the desired configuration (ideally through Compose or the deployment platform).

**Important:** Do not remove a container to “fix” it until you know whether it contains needed state or is managed by a workload controller. Persist required data outside the container layer.

### Less-used commands for reference

| Command | Syntax / example | Use |
| --- | --- | --- |
| `docker cp` | `docker cp api:/var/log/app.log ./app.log` | Copy a file between a container and the host for a controlled investigation; avoid copying secrets into shared locations |
| `docker diff` | `docker diff api` | Show files changed in the container writable layer; useful for checking unexpected runtime changes |
| `docker pause` / `unpause` | `docker pause api`; `docker unpause api` | Freeze and resume container processes; rarely a normal deployment control |
| `docker commit` | `docker commit api api:debug-snapshot` | Snapshot a container writable layer for temporary investigation; use a reviewed Dockerfile for reproducible releases |
| `docker attach` | `docker attach api` | Attach terminal input/output to the main process; use `docker logs -f` when you only need to read output |
