# Assessment: Application Configuration and Health

<details>
<summary><strong>1. How should you choose between a ConfigMap and a Secret?</strong></summary>

Use a ConfigMap for non-sensitive settings and a Secret for sensitive values. Secrets still need least-privilege RBAC and encryption at rest; base64 is encoding, not encryption.
</details>

<details>
<summary><strong>2. What is the difference between readiness and liveness?</strong></summary>

Readiness controls whether a Pod receives Service traffic. Liveness indicates that the container should be restarted if it is unhealthy. A readiness failure does not itself restart the container.
</details>

<details>
<summary><strong>3. When is a startup probe useful?</strong></summary>

For applications that can take a long time to initialize. It gives them time to start before liveness checks begin, avoiding premature restarts.
</details>

<details>
<summary><strong>4. A database is temporarily unreachable and all API Pods keep restarting. What probe design issue might exist?</strong></summary>

The liveness endpoint may depend on the database. Liveness should generally detect a stuck process, not every downstream dependency failure. Use readiness to stop routing traffic when dependencies prevent serving requests.
</details>

<details>
<summary><strong>5. Why avoid entering a password with `--from-literal` in a shared terminal?</strong></summary>

The value can be stored in shell history or exposed in process metadata. Use a protected secret-management workflow and avoid printing the resulting Secret.
</details>
