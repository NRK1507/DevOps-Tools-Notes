# Assessment: Basic Docker

Try each task before opening its answer. These checks cover concepts and core commands from [topic.md](topic.md).

<details>
<summary><strong>1. Before changing a container on a remote host, what commands verify the Docker target?</strong></summary>

```bash
docker context show
docker context ls
docker info
```

Check the endpoint and host identity before running commands that change Docker objects.
</details>

<details>
<summary><strong>2. Start Nginx as a background container named `web`, publishing port 80 inside the container on host loopback port 8080. Then show how to verify it.</strong></summary>

```bash
docker run -d --name web -p 127.0.0.1:8080:80 nginx:1.27
docker ps --filter name=web
docker port web
```

The loopback binding restricts access to the Docker host. A mapping without a host IP commonly publishes on all host interfaces.
</details>

<details>
<summary><strong>3. A container is not in `docker ps`. How do you determine whether it exited and inspect its recent output?</strong></summary>

```bash
docker ps -a
docker logs --tail 100 <container>
docker inspect <container>
```

Review its exit state and error before deciding whether to start it again or create a replacement.
</details>

<details>
<summary><strong>4. What is the difference between `docker start` and `docker run` when you need to change a container's port mapping?</strong></summary>

`docker start` starts an existing container with its existing configuration. `docker run` creates a new container; use it with the desired port mapping after safely stopping and removing or renaming the old container. Confirm data is stored in mounts before removing anything.
</details>

<details>
<summary><strong>5. A running container needs inspection. How do you run a shell in it, and how do you follow logs without attaching to its main process?</strong></summary>

```bash
docker exec -it <container> sh
docker logs -f --tail 100 <container>
```

Use `bash` only if it is installed. Minimal images may have no shell; logs and inspect can still provide useful evidence.
</details>

<details>
<summary><strong>6. How do you stop a service gracefully, and what does the `--time` value control?</strong></summary>

```bash
docker stop --time 20 <container>
```

Docker sends a termination signal and waits up to the grace period for the main process to exit before force-killing it. Prefer this to an immediate kill so the application can close connections and flush data.
</details>

<details>
<summary><strong>7. What is the risk of using `latest` as the only image version in an operational runbook?</strong></summary>

`latest` is a mutable tag and does not identify an immutable release. Record a commit/release tag and preferably the registry digest so operators can identify exactly what was deployed and roll back to a known artifact.
</details>