# Assessment: Advanced Helm

Use these questions to gauge production readiness. Try to give a short, ordered support plan before expanding the answers.

<details>
<summary><strong>1. A Helm upgrade reports success, but users still get errors. What do you check?</strong></summary>

Check `helm status` and `helm history`, then inspect the live Pods, Services, endpoints, Events, and application logs. Confirm the release values and stored manifest match the intended chart. Check application-level health and dependencies; Helm readiness checks do not prove the user path works.
</details>

<details>
<summary><strong>2. What does automatic rollback on a failed upgrade not undo?</strong></summary>

It does not necessarily reverse database migrations, external API calls, persistent data changes, or side effects created by hooks. Verify compatibility and recovery plans for those systems separately.
</details>

<details>
<summary><strong>3. Why should a pipeline deploy the same chart package in each environment?</strong></summary>

Promoting the validated package preserves artifact identity. Only environment configuration changes, making it easier to compare behavior and trace a release to a known chart version or digest.
</details>

<details>
<summary><strong>4. What should you review before rolling back a stateful application?</strong></summary>

Confirm the target revision, application and database compatibility, persistent data behavior, hooks, and external integrations. A chart rollback does not restore a database backup or reverse schema changes.
</details>

<details>
<summary><strong>5. What makes CRD changes especially sensitive?</strong></summary>

CRDs add or change cluster-wide API types that may be used by resources outside a single Helm release. Review upgrade compatibility, ownership, conversion behavior where applicable, and deletion consequences before rollout.
</details>

<details>
<summary><strong>6. A Helm-managed change keeps reverting. What is a likely cause and response?</strong></summary>

A GitOps reconciler may be restoring the declared desired state. Make the change in the authoritative repository or use the documented emergency process, then confirm reconciliation and application health.
</details>

<details>
<summary><strong>7. What is the difference between the stored Helm manifest and live Kubernetes state?</strong></summary>

`helm get manifest` shows the manifest stored for the release revision. Live objects returned by `kubectl get` may differ because of admission mutation, controller changes, manual edits, or failed reconciliation. Compare both during drift investigation.
</details>

<details>
<summary><strong>8. What should you record for a production Helm deployment?</strong></summary>

Record Helm version, cluster context, namespace, chart version or digest, values revision, image tags or digests, release revision, deployment result, and relevant health checks. Do not record plaintext secrets in deployment logs.
</details>
