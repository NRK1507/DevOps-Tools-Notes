# Assessment: Security and Access Control

<details>
<summary><strong>1. How do Role and RoleBinding differ from ClusterRole and ClusterRoleBinding?</strong></summary>

A Role defines namespaced permissions and a RoleBinding grants them in one namespace. A ClusterRole can express cluster-wide or reusable permissions; a ClusterRoleBinding grants a ClusterRole across the cluster.
</details>

<details>
<summary><strong>2. How would you check whether a workload ServiceAccount can read Secrets?</strong></summary>

Use `kubectl auth can-i get secrets -n <namespace> --as=system:serviceaccount:<namespace>:<serviceaccount>`. Verify the identity and scope are correct.
</details>

<details>
<summary><strong>3. Are base64 Secret values encrypted?</strong></summary>

No. Base64 is encoding. Use RBAC, API audit, encryption at rest, secure delivery, and rotation; avoid storing cleartext secrets in source control.
</details>

<details>
<summary><strong>4. Name four workload hardening settings or practices.</strong></summary>

Run as non-root, drop unnecessary capabilities, prevent privilege escalation, use a read-only root filesystem where possible, disable unneeded token mounting, and use trusted immutable images.
</details>

<details>
<summary><strong>5. Do namespace boundaries stop all traffic between Pods?</strong></summary>

No. Network isolation requires NetworkPolicy and a plugin that enforces it, in addition to identity and other controls.
</details>
