# Assessment: Advanced Docker

Try each task before opening its answer. These checks focus on security and production operations from [topic.md](topic.md).

<details>
<summary><strong>1. A private package token is required during an image build. How should CI provide it?</strong></summary>

Use a BuildKit secret mount backed by the CI secret store and expose it only to the install step that needs it. Do not use `ARG` or `ENV`, copy the token into the context, or print it in logs. Rotate it if it has already been exposed.
</details>

<details>
<summary><strong>2. A container exits with code 137. What are plausible causes and what evidence distinguishes them?</strong></summary>

It commonly indicates `SIGKILL`; an OOM kill is one possibility, but a forced stop or external kill can also produce it. Check `.State.OOMKilled`, exit details, limits, `docker stats`, host memory pressure, logs, and host/kernel events around the time of exit.
</details>

<details>
<summary><strong>3. An untrusted CI job asks to mount `/var/run/docker.sock`. What risk does that create?</strong></summary>

Access to a rootful daemon socket can allow host mounts or elevated containers and may provide host-level control. Do not expose it to untrusted jobs; use an isolated ephemeral builder or a properly scoped remote build service.
</details>

<details>
<summary><strong>4. A service fails when run as non-root with a read-only root filesystem and all capabilities dropped. How do you make a narrow exception?</strong></summary>

Use logs and documented requirements to find the needed writable path, ownership, or capability. Add only the minimum writable mount or capability, record why it is needed, and retain unrelated restrictions. Test the change before production rollout.
</details>

<details>
<summary><strong>5. The host is low on disk and someone proposes `docker system prune -a --volumes`. What is the safe first response?</strong></summary>

Inspect `docker system df`, host filesystem usage, resource ownership, rollback images, build cache, and volume data. Follow the approved cleanup policy and use the narrowest action. The broad prune can delete stopped containers, unused images, build cache, and unused volumes.
</details>

<details>
<summary><strong>6. Design an image promotion and rollback path suitable for a production pipeline.</strong></summary>

Build and test from a specific source commit, scan under policy, push a release-tagged image, and record its digest. Promote the same artifact between environments. Retain the previous known-good digest and configuration, and roll back through the normal deployment mechanism with health verification.
</details>

<details>
<summary><strong>7. What should a production Docker runbook record, and which information should it omit?</strong></summary>

Record the expected host/context, image digest and source release, service owner, ports/network, mounts and restore steps, secret sources, health and resource policies, logs/metrics, dependencies, deployment/rollback steps, and cleanup boundaries. Do not include secret values.
</details>

<details>
<summary><strong>8. During a restart loop, what evidence should you preserve before changing or removing the container?</strong></summary>

Capture inspect output, exit status, OOM and health state, recent logs, events, restart count, image digest/config, mounts, and resource data. Check dependency and host state, then choose rollback or fix-forward. Preserve persistent data and follow the approved recovery path.
</details>