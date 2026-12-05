# Intermediate Docker Guide

Build and deliver images, configure runtime behavior, and operate Compose services, networks, and storage.

## 4. Runtime Configuration

### Ports and environment

```bash
docker run -d --name api \
  -p 127.0.0.1:8080:8080 \
  -e APP_MODE=production \
  myapp:1.0
```

Port mapping is `host_port:container_port`. Binding to `127.0.0.1` restricts access to the local host; omitting the host IP usually publishes on all host interfaces. Confirm firewall rules and exposure requirements before publishing a service.

Environment values can be set with repeated `-e KEY=value` flags or an environment file. Environment variables are configuration, not a secure secret vault: they can be exposed through process/container inspection and logs. Use an approved secret management mechanism for credentials.

### Restart policy

| Policy | Behavior |
| --- | --- |
| `no` | Do not automatically restart (default) |
| `on-failure[:N]` | Restart after a non-zero exit, optionally with a retry limit |
| `always` | Restart whenever the container stops; manual stop takes effect until the daemon restarts or the container is explicitly started |
| `unless-stopped` | Similar to `always`, but preserves an intentional manual stop across daemon restarts |

Example: `docker run -d --restart unless-stopped --name metrics-agent myagent:2.3`.

A restart policy helps with process exits; it is not a health monitor, dependency manager, or substitute for alerting and orchestration.

### Health checks

A process can exist while its application is not ready to serve traffic. A health check runs a command inside the container and reports `starting`, `healthy`, or `unhealthy`.

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --start-period=20s --retries=3 \
  CMD wget -q --spider http://127.0.0.1:8080/health || exit 1
```

The command must exist in the image. Choose an endpoint that reflects readiness without creating side effects. Check the result with `docker ps` or `docker inspect`. Docker marks health; it does not automatically repair an unhealthy container by itself.

### Resource limits

```bash
docker run -d --name worker \
  --memory=512m --cpus=1.5 --pids-limit=200 \
  worker:2.3
```

Limits reduce the chance that one container consumes the host. Set them from measured application needs and monitor throttling, out-of-memory events, and restarts. Memory limits that are too low can cause OOM kills; CPU limits can increase latency under load.

## 5. Dockerfiles and Image Builds

### Common instructions

| Instruction | Purpose |
| --- | --- |
| `FROM` | Select a base image or earlier build stage |
| `WORKDIR` | Set the working directory for later instructions |
| `COPY` | Copy files from the build context or another stage |
| `RUN` | Execute a command while building an image |
| `ENV` | Set a default environment variable for build/runtime |
| `ARG` | Set a build-time parameter; do not use it for secrets |
| `USER` | Select the user for later build steps and the default runtime user |
| `EXPOSE` | Document the container port; it does not publish the port |
| `CMD` | Provide the default command or arguments |
| `ENTRYPOINT` | Set the executable the container runs |
| `ADD` | Copy files with additional features such as local tar extraction; use `COPY` for ordinary copies |

### A small production-minded Dockerfile

This example assumes the app has `package.json`, a committed lock file, and starts with `node server.js`. Adjust paths, runtime version, health endpoint, and user ID for the actual application.

```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-bookworm-slim

ENV NODE_ENV=production
WORKDIR /app

# Keep dependency installation cacheable when only application source changes.
COPY package*.json ./
RUN npm ci --omit=dev && npm cache clean --force

COPY --chown=node:node . .
USER node

EXPOSE 3000
CMD ["node", "server.js"]
```

Create `.dockerignore` beside the Dockerfile so local files do not leak into the image or slow the build:

```text
.git
node_modules
.env
.env.*
coverage
*.log
Dockerfile*
compose*.yaml
```

Review ignore patterns for your build; excluding a required source/config file will make the build fail or produce an incomplete image.

### Build, tag, and inspect

```bash
docker build -t myapp:1.0 .
docker build --pull -t myapp:1.0 .
docker build --no-cache -t myapp:debug .
docker image inspect myapp:1.0
docker image history myapp:1.0
```

The final `.` is the build context: the set of files the builder can access. Run the command from the intended project directory or use `-f path/to/Dockerfile path/to/context`.

`--pull` checks for a newer base image for the named tag. `--no-cache` reruns build steps without using the build cache. They solve different problems and can be combined when appropriate. Keep dependency installation and source copying in an order that lets unchanged dependencies use cache.

### Layers and multi-stage builds

Each build instruction can add a layer. When an earlier layer changes, later layers may need to rebuild. Multi-stage builds use multiple `FROM` stages so compilers, test tools, and intermediate files can be left out of the final runtime image.

```dockerfile
FROM golang:1.24 AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o /out/service ./cmd/service

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /out/service /service
USER nonroot:nonroot
ENTRYPOINT ["/service"]
```

Use maintained base images compatible with your app, pin versions according to your release policy, minimize packages, and rebuild regularly for security updates. Smaller images reduce transfer and storage, but verify compatibility and patch support rather than choosing an image solely by size.

### Build secrets

Do not put credentials in `ARG`, `ENV`, copied config files, or the Dockerfile. Build arguments and environment values can remain in image metadata, build history, logs, or cache.

With BuildKit, mount a secret only for the build step that needs it:

```dockerfile
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc \
    npm ci
```

```bash
docker build --secret id=npmrc,src="$HOME/.npmrc" -t myapp:1.0 .
```

Use the organization-approved BuildKit/buildx version and CI secret store. This example assumes the build step runs as root; adjust the mount target if it does not.

## 6. Image Delivery

### CI workflow

A practical pipeline usually:

1. Checks out the exact source commit and runs tests.
2. Builds once, using a controlled base image and a small build context.
3. Scans according to the organization's image policy.
4. Tags the image with a commit or release identifier.
5. Authenticates to the registry with short-lived or scoped credentials.
6. Pushes and records the digest.
7. Deploys the same digest to the next environment and verifies health.

```bash
IMAGE=registry.example.com/team/api
TAG="$GIT_COMMIT_SHA"

docker build --pull -t "$IMAGE:$TAG" .
docker image push "$IMAGE:$TAG"
docker image inspect --format '{{index .RepoDigests 0}}' "$IMAGE:$TAG"
```

The shell variables are illustrative; configure them in the CI system. Promote a tested artifact rather than rebuilding separately in production. Avoid using `latest` as the only release identifier because it is mutable and ambiguous during rollback.

### Multi-platform note

For mixed CPU architectures, a builder can publish a multi-platform manifest, for example with `docker buildx build --platform linux/amd64,linux/arm64 --push -t registry.example.com/team/api:1.0 .`. Ensure the builder, base images, dependencies, and application support each target platform.

## 7. Container Networking

### Network types

| Driver / mode | Typical use | Notes |
| --- | --- | --- |
| User-defined `bridge` | Most single-host application stacks | Containers on the same network can resolve each other by container/service name; network provides isolation from unrelated networks |
| Default `bridge` | Simple local containers | Basic connectivity; user-defined bridge is usually easier for application stacks because of name-based discovery |
| `host` | Specialized performance or host-network use cases | Shares the host network namespace; port publishing is not used and network isolation is reduced |
| `none` | Workloads requiring no network | Loopback remains, but no normal external network connectivity |
| `overlay` | Multi-host Docker Swarm network | Requires Swarm setup; not the usual choice for a standalone Engine |

Create and inspect a user-defined bridge:

```bash
docker network create app-net
docker network ls
docker network inspect app-net
docker run -d --name api --network app-net myapi:1.0
docker run -d --name redis --network app-net redis:7
```

Containers on `app-net` can normally reach each other using names such as `redis:6379`. From another container on that network, `localhost` means that same container, not the Docker host or another container.

Connect or detach a running container:

```bash
docker network connect app-net existing-api
docker network disconnect app-net existing-api
```

Diagnose a path by checking network membership, service DNS/name, listening port inside the target, published host ports, host firewall/security group, and application bind address. A service listening only on `127.0.0.1` inside its container may not accept traffic arriving through the container interface.

**Important:** `-p 8080:80` publishes a host port. Container-to-container access on a shared network usually uses the container/service port directly and does not require publishing that port on the host.

## 8. Persistent Storage

### Container layer, volume, and bind mount

A volume is a Docker-managed data store, not a database. A database container may write its database files into a volume. A bind mount maps a specific host path into a container.

| Storage | Example | Good fit |
| --- | --- | --- |
| Container writable layer | No mount configured | Temporary data that can be recreated; lost when container is removed |
| Named volume | `--mount source=db-data,target=/var/lib/postgresql/data` | Persistent service data managed by Docker; commonly used for databases on one host |
| Bind mount | `--mount type=bind,source="$PWD",target=/app` | Development source files or an intentional host path; host-dependent |

Create and inspect volumes:

```bash
docker volume create db-data
docker volume ls
docker volume inspect db-data
docker run --rm -it \
  --mount source=db-data,target=/data \
  busybox:1.36 sh
# Inside the temporary container, try: echo saved > /data/check
```

The example container is removed when you exit, but the named volume remains. Database images use the same mount pattern with their documented data directory; follow the image's authentication and secret configuration instructions.

Bind mount for local development:

```bash
docker run --rm -it \
  --mount type=bind,source="$PWD",target=/workspace \
  -w /workspace node:22-bookworm-slim sh
```

Volumes persist beyond container removal, but they do not replace backups. A durable plan includes tested restore, access controls, retention, and storage monitoring. Do not run `docker volume prune` or remove a named volume without confirming the data and recovery path.

## 9. Docker Compose

Compose defines a multi-container application in YAML. It can create a project network and named volumes, and it makes the stack easier to review and operate consistently. Current Compose CLI syntax is `docker compose`; older notes and tutorials may use the legacy `docker-compose` command.

### Example `compose.yaml`

```yaml
services:
  app:
    build: .
    image: example/api:${APP_VERSION:-dev}
    ports:
      - "127.0.0.1:8080:8080"
    environment:
      DB_HOST: db
      DB_NAME: app
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

  db:
    image: postgres:16
    environment:
      POSTGRES_DB: app
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password
    volumes:
      - db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d app"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 20s

volumes:
  db-data:

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

This is a learning example. Keep `secrets/db_password.txt` out of version control and use the production secret mechanism required by your platform. Compose file-backed secrets are a local development mechanism; manage the source file's permissions and storage securely.

`depends_on` short form controls start order but does not wait for a dependency to become ready. With a health check and `condition: service_healthy`, Compose can wait for that dependency's health before creating the dependent service. Applications still need retry/backoff behavior for later database restarts or transient network failures.

### Compose commands

| Command | What it does |
| --- | --- |
| `docker compose config` | Parse, validate, and render the combined configuration |
| `docker compose ps` | Show services and containers in the project |
| `docker compose up -d --build` | Build if needed and start/update services in the background |
| `docker compose logs -f --tail=100 app` | Follow service logs |
| `docker compose exec app sh` | Open a shell in a running service container |
| `docker compose restart app` | Restart the selected service container |
| `docker compose down` | Stop and remove project containers and default network |
| `docker compose down -v` | Also remove named and anonymous volumes declared/attached by the project; destructive to stored data |

Set `COMPOSE_FILE` or use `-f` to choose a file. Use `-p` to choose a project name. Review `docker compose config` before a production change and verify environment values without printing secrets into logs.
