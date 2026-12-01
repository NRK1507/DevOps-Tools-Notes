# DevOps Tools Q&A

Answers are hidden by default - click a question to reveal the answer.

---

# Helm


## Basic Level

<details>
<summary>1. What is the difference between Helm Chart, Release, and Repository?</summary>



</details>

<details>
<summary>2. What is Helm chart testing and how is it done?</summary>

→ Docker

</details>


## Intermediate Level

<details>
<summary>1. How do you manage multiple environment deployments using Helm?</summary>

→ Define the pipeline as code, protect secrets, validate changes before deployment, and use approvals and health checks for production. Example: run tests and image scanning on each pull request.

</details>

<details>
<summary>2. How do you debug a failed Helm release?</summary>

→ Run helm status and helm history, then inspect kubectl describe, events, and pod logs. Render locally with helm template to check the manifests. Example: helm status shop -n prod shows whether the release failed during hooks or resource rollout.

</details>

<details>
<summary>3. 3. “Helm rollback worked. App still broken. Logs silent. What now?”?</summary>

→ A Helm rollback restores Kubernetes manifests, but it cannot undo database changes or external side effects. Check Service endpoints, probes, ConfigMaps, secrets, schema compatibility, and dependency health. Example: the old app may fail against a database column added by the new release.

</details>

<details>
<summary>4. Helm deployment fails due to insufficient cluster resources — what’s your approach?</summary>

→ Kubernetes controllers compare actual state with the declared spec and create or replace resources to match it. Inspect status, events, and logs to troubleshoot. Example: a Deployment creates a replacement pod when one fails.

</details>

<details>
<summary>5. How do you share Helm charts internally?</summary>

→ Package and version the chart, then publish it to an OCI registry or private chart repository with access controls. Pin the chart version in deployments. Example: helm push shop-1.4.0.tgz oci://registry.example.com/charts.

</details>

<details>
<summary>6. 10. what do you mean by Helm chart?</summary>

→ A Helm chart is a package of Kubernetes templates, default values, and metadata. Helm renders the templates with chosen values and installs them as a release. Example: one chart can deploy the same app with different replica counts in dev and prod.

</details>

<details>
<summary>7. 11. you need to deploy the Helm chart to do staging and a prod environment. How do you manage the differences?</summary>

→ Use the same versioned chart with separate values files for each environment, and keep secrets in a secret manager. Example: helm upgrade shop ./chart -f values-staging.yaml, then use values-prod.yaml after staging passes.

</details>

<details>
<summary>8. 12. if I do the Helm upgrade, if it fails, it automatically needs to roll back. So at that time, what you will do?</summary>

→ Use helm upgrade --install --atomic --wait with a suitable timeout; Helm then rolls back a failed upgrade. Check database compatibility separately because Helm cannot reverse data changes. Example: helm upgrade shop ./chart --atomic --wait -n prod.

</details>

<details>
<summary>9. 14. What is Helm chart signing? Which tools do you use to sign Helm charts?</summary>

→ 🐳 𝗗𝗼𝗰𝗸𝗲𝗿 15. Explain Docker image build stages and the difference between ENTRYPOINT and CMD.

</details>

