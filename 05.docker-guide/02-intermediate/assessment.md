# Assessment: Intermediate Docker

Try each task before opening its answer. These checks cover runtime configuration, builds, networking, storage, and Compose from [topic.md](topic.md).

<details>
<summary><strong>1. Every source edit in CI triggers a full dependency install. What Dockerfile ordering and context changes can improve build time?</strong></summary>

Copy dependency manifests and lock files first, install dependencies, and copy frequently changed source afterward. Keep the build context small with a reviewed `.dockerignore`. Dependency changes should still invalidate the install layer.
</details>

<details>
<summary><strong>2. A Docker build fails on `COPY config.yaml ./` in CI but succeeds locally. What should you inspect?</strong></summary>

Check the build context path, Dockerfile path, CI working directory, filename case, and `.dockerignore` patterns. `COPY` cannot access files outside the build context or files excluded from it.
</details>

<details>
<summary><strong>3. The app resolves `db` but cannot connect to the database. What is the next set of checks?</strong></summary>

Confirm the services share the intended network, the database listens on its container interface and expected port, and the database is healthy. Test connectivity from the app network and check logs and firewall paths. DNS resolution alone does not prove the service is accepting connections.
</details>

<details>
<summary><strong>4. Compose starts an API before the database is ready. How do you improve startup behavior?</strong></summary>

Add a meaningful database health check and use `depends_on` with `condition: service_healthy`. Add retry/backoff in the API as well because the database can become unavailable after startup.
</details>

<details>
<summary><strong>5. You must replace a database container without losing data. What should be verified before replacement?</strong></summary>

Record the data path, mount type and source, volume owner, image/version, configuration, and backup status. Verify the replacement image's data compatibility and the migration/restore path. A volume is persistent storage, but it is not itself a backup.
</details>

<details>
<summary><strong>6. A Compose change needs review without starting services. Which command helps, and what should you avoid exposing?</strong></summary>

```bash
docker compose config
```

Use the same files, profiles, and environment inputs as deployment. Keep credentials out of rendered output, CI logs, and tickets; prefer secret references over literal values.
</details>

<details>
<summary><strong>7. An image release must work on both AMD64 and ARM64 hosts. What should the pipeline publish and verify?</strong></summary>

Build and push a multi-platform manifest for `linux/amd64` and `linux/arm64` with an approved builder. Confirm base images and dependencies support each architecture, then test pulls and startup on both before promotion.
</details>

<details>
<summary><strong>8. A new image is unhealthy after deployment. What information helps you decide between rollback and fix-forward?</strong></summary>

Capture the image digest, config, health state, logs, events, resource usage, and dependency/volume state. Compare with the last known-good release, restore service through the normal deployment path if needed, and verify health and key request paths afterward.
</details>