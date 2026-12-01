# DevOps Tools Q&A

Answers are hidden by default - click a question to reveal the answer.

---

# Security & Governance


## Basic Level

<details>
<summary>1. What are common ways to manage secrets in pipelines?</summary>

→ Define the pipeline as code, protect secrets, validate changes before deployment, and use approvals and health checks for production. Example: run tests and image scanning on each pull request.

</details>


## Intermediate Level

<details>
<summary>1. 🔹 In your pipeline, how would you maintain security?</summary>

→ I secure pipelines by using Azure Key Vault for secrets, least-privilege identities, vulnerability scanning, artifact integrity checks, protected branches, and gated approvals for sensitive environments Pipeline retrieves secrets at runtime: - task: AzureKeyVault@2 inputs: KeyVaultName: my-keyvault SecretsFilter: '*'

</details>

<details>
<summary>2. 🔹 What governance policies do you use in pipelines?</summary>

→ I combine automated policy checks, secure identity/secrets, mandatory approvals for sensitive environments, security scans, and centralized logging—using Azure-native tools—so pipelines are fast but compliant and auditable. Policy-as-code / Compliance checks Why: Prevents non-compliant resources from being deployed. Azure example: Assign an Azure Policy (or initiative) to block public IPs or enforce tagging before deployment. CLI hint: az policy assignment create --name "enforce-tags" --scope /subscriptions/&lt;id&gt; --policy &lt;policyDefinitionId&gt; Least-privilege &amp; scoped identities

</details>

<details>
<summary>3. 🔹 How do you manage secrets?</summary>

→ I store secrets centrally in Azure Key Vault, grant access via least-privilege identities (Managed Identity / scoped Service Principal / Workload Identity for AKS), fetch secrets at runtime (pipelines/Apps/Terraform), enforce access controls &amp; logging, and rotate/monitor secrets regularly.”

</details>

<details>
<summary>4. ✅ What’s your method to optimize pipeline runtime while maintaining code quality and security scans?</summary>

→ Measure stage durations first, then cache dependencies, parallelize independent tests, and avoid rebuilding the same artifact. Keep required security checks. Example: run unit and lint jobs in parallel and reuse the built image.

</details>

<details>
<summary>5. ✅ How do you ensure compliance checks (like CIS benchmarks) are part of CI/CD gates?</summary>

→ ✅ Explain how you handle multi-cloud deployments using GitHub Actions workflows.

</details>

<details>
<summary>6. Why are security groups and NACLs both needed?</summary>

→ Security groups are stateful rules attached to interfaces; NACLs are stateless rules applied at subnet boundaries. Use security groups for workload access and NACLs for broad subnet guardrails. Example: allow HTTPS to the ALB security group.

</details>

<details>
<summary>7. What’s the shared responsibility model in cloud security?</summary>

→ 🐳 Containers, Images &amp; Orchestration

</details>

<details>
<summary>8. Q: Secrets or credentials are flagged in Sonar scans. What’s your response?</summary>

→ A: I’d remove the secrets immediately, rotate them, and add secure secret management to prevent future exposure.

</details>

<details>
<summary>9. 7️⃣ How would you secure secrets in a CI/CD pipeline?</summary>

→ Define the pipeline as code, protect secrets, validate changes before deployment, and use approvals and health checks for production. Example: run tests and image scanning on each pull request.

</details>

<details>
<summary>10. 6. Where and how do you store secrets securely?</summary>

→ Store secrets in a managed vault, grant access to a workload identity with least privilege, and rotate and audit access. Scan code and images before release. Example: a pipeline retrieves a Key Vault secret at run time and masks it in logs.

</details>

<details>
<summary>11. → PSP? AppArmor? OPA? Or… just crossing fingers?</summary>

→ Use Pod Security Admission for baseline pod controls, AppArmor or seccomp to restrict system calls, and OPA Gatekeeper or Kyverno for custom policy. PodSecurityPolicy is removed from current Kubernetes versions. Example: reject pods that request privileged mode.

</details>

<details>
<summary>12. 15. Are Security Groups stateful or stateless? Explain.?</summary>

→ Security groups are stateful rules attached to interfaces; NACLs are stateless rules applied at subnet boundaries. Use security groups for workload access and NACLs for broad subnet guardrails. Example: allow HTTPS to the ALB security group.

</details>

<details>
<summary>13. 12. When do you pick Argo CD (GitOps) over a push-based pipeline, and how do you manage secrets in Git?</summary>

→ Define the pipeline as code, protect secrets, validate changes before deployment, and use approvals and health checks for production. Example: run tests and image scanning on each pull request.

</details>

