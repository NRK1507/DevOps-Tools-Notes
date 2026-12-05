# Advanced Docker Guide

Apply security controls and handle production operations, cleanup, and incident troubleshooting.

## 10. Security and Hardening

### Runtime controls

- Run the application as a non-root user (`USER` in the Dockerfile or `--user` at runtime).
- Use maintained, trusted base images and scan images through the approved security process.
- Pin release inputs according to policy; record image digests for deployments.
- Drop capabilities not needed by the application; avoid `--privileged` unless there is a reviewed host-level need.
- Set memory, CPU, and PID limits based on observed needs.
- Prefer read-only root filesystems where the app supports them; mount explicit writable locations such as `/tmp` or data paths.
- Keep host mounts narrow. Mounting `/var/run/docker.sock` grants powerful control over the host daemon.
- Restrict access to the Docker daemon and registry credentials. Membership in the Linux `docker` group is effectively root-equivalent.
- Use rootless Docker or user namespace remapping when supported by the workload and platform policy.

Example of additional runtime restrictions (test the application first):

```bash
docker run -d --name api \
  --user 10001:10001 \
  --read-only --tmpfs /tmp \
  --cap-drop=ALL \
  --security-opt=no-new-privileges \
  --memory=512m --cpus=1.0 --pids-limit=200 \
  myapi:1.0
```

Some applications need specific capabilities, writable paths, or a different user. Add only the minimum required and document why. A restrictive flag set is not a substitute for testing, patching, access control, and monitoring.

### Secrets

Do not bake credentials into an image, Dockerfile, build argument, or committed Compose file. Environment variables are often visible to users with daemon access and may appear in diagnostics. Inject runtime secrets through your orchestrator or approved secret manager. Rotate any credential that was committed or published; deleting it from the latest file does not remove copies from image layers or history.

## 11. Production Operations and Troubleshooting

### A repeatable incident sequence

1. Confirm host, Docker context, daemon status, and the expected deployment/image digest.
2. Check container state, exit code, health, restart count, recent events, and resource use.
3. Read recent logs and compare them with the deployment and incident timeline.
4. Inspect configuration: command, environment source, mounts, port mapping, network, and limits.
5. Check the dependency path: DNS/service name, port, firewall, credentials, and dependency readiness.
6. Compare against the last known-good image/configuration. Roll back through the normal deployment process when appropriate.
7. Preserve evidence and data. Remove or prune only after reviewing what would be deleted.

Useful commands:

```bash
docker ps -a
docker inspect api
docker logs --since 15m --tail 200 api
docker stats --no-stream
docker events --since 30m
docker system df
docker network inspect app-net
docker volume inspect db-data
```

For restart loops, inspect logs and `.State.ExitCode`, `.State.OOMKilled`, and `.State.Error`; confirm the entrypoint and command; check required files, environment, permissions, health check, and dependency availability. An interactive shell may be unavailable in a minimal image.

### Storage pressure and cleanup

```bash
docker system df                 # Summarize Docker disk use
docker container prune           # Remove stopped containers after prompt
docker image prune               # Remove dangling images after prompt
docker builder prune             # Remove unused build cache after prompt
```

Prune commands delete resources. `docker system prune -a --volumes` is especially broad and may remove stopped-container data, unused images, build cache, and unused volumes. Do not use it as a routine first response to disk pressure. Inspect usage, identify ownership, preserve required data, and follow the host's cleanup policy.

**Important:** Do not kill PID 1 inside a container as a general stop method, and do not restart the Docker daemon as a first-line fix. Both can disrupt unrelated workloads. Prefer the specific container's lifecycle commands and diagnose the root cause.

### Common interview and operations distinctions

| Question | Practical answer |
| --- | --- |
| Image vs container? | An image is an immutable template; a container is a configured runtime instance with its own writable layer and lifecycle. |
| `COPY` vs `ADD`? | Use `COPY` for ordinary local files and stage-to-stage copies. `ADD` has special features such as local tar extraction and remote sources. |
| `CMD` vs `ENTRYPOINT`? | `ENTRYPOINT` sets the executable; `CMD` supplies default command/arguments and is commonly overridden. Use exec-form JSON to handle signals correctly. |
| Volume vs bind mount? | A volume is managed by Docker; a bind mount maps a host path. Both can persist data, but volumes are usually more portable for service data. |
| `EXPOSE` vs `-p`? | `EXPOSE` documents a container port. `-p` publishes a host-to-container port mapping. |
| `docker stop` vs `docker kill`? | `stop` allows graceful shutdown before a timeout; `kill` sends a signal immediately by default. |
| `docker compose down` vs `down -v`? | `down` removes project containers and network. `down -v` also removes the project's declared/attached volumes and can delete data. |

## Official References

- [Docker CLI reference](https://docs.docker.com/reference/cli/docker/)
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Build best practices](https://docs.docker.com/build/building/best-practices/)
- [Build cache optimization](https://docs.docker.com/build/cache/optimize/)
- [Build secrets](https://docs.docker.com/build/building/secrets/)
- [Docker networking](https://docs.docker.com/engine/network/)
- [Volumes](https://docs.docker.com/engine/storage/volumes/)
- [Compose getting started](https://docs.docker.com/compose/gettingstarted/)
- [Docker Engine security](https://docs.docker.com/engine/security/)
