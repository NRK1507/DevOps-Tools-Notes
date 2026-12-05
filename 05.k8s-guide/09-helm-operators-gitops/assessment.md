# Assessment: Helm, Operators, and GitOps

<details>
<summary><strong>1. How do chart, values, and release relate in Helm?</strong></summary>

A chart is the package of templates and defaults. Values customize those templates. A release is an installed, revisioned instance of a chart in a namespace.
</details>

<details>
<summary><strong>2. What should you review before installing a third-party chart?</strong></summary>

Chart source and version, rendered manifests, image sources/tags, RBAC, privileged access, hooks, persistent storage, defaults, upgrade notes, and required secrets.
</details>

<details>
<summary><strong>3. Does installing a CRD install an Operator?</strong></summary>

No. A CRD registers an API type. The Operator controller must also be installed and healthy to act on custom resources.
</details>

<details>
<summary><strong>4. A manual hotfix is reverted soon after it is applied. Why?</strong></summary>

A GitOps reconciler may be restoring the Git-declared state. Make and review the change in the source of truth, or use the documented emergency override and reconciliation process.
</details>

<details>
<summary><strong>5. What does Helm rollback not guarantee?</strong></summary>

It does not automatically reverse database migrations or external side effects, and it may not safely undo persistent resource changes. Inspect the release history and application-level compatibility.
</details>
