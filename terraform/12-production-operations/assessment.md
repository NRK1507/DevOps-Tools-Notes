# Assessment: Production Operations and Recovery

Try each question before opening its answer.

<details><summary><strong>1. What should you confirm before investigating a production plan?</strong></summary>

Verify CLI/context, root directory, cloud identity/account, backend/state, workspace, variable source, and recent runs.
</details>

<details><summary><strong>2. What does a refresh-only plan do?</strong></summary>

It previews how Terraform would update state to reflect observed remote changes. It helps inspect drift but does not decide whether the change was authorized.
</details>

<details><summary><strong>3. Does import generate full resource configuration?</strong></summary>

No. It associates an existing object with a Terraform address in state. You still need matching, reviewed configuration.
</details>

<details><summary><strong>4. What does `terraform state rm` do to the remote resource?</strong></summary>

It removes Terraform's tracking entry. The remote object remains and may become unmanaged.
</details>

<details><summary><strong>5. How do `import` and `moved` blocks differ?</strong></summary>

Import associates an existing remote object with Terraform. A moved block records that an already-managed object has a new Terraform address.
</details>

<details><summary><strong>6. Apply failed after two resources changed successfully. What should you inspect before retrying?</strong></summary>

Inspect provider errors, actual cloud resources, state, and a fresh plan. Some earlier operations may have succeeded; do not assume rollback.
</details>

<details><summary><strong>7. When should you avoid `terraform force-unlock`?</strong></summary>

When a Terraform run may still be active or the lock has not been verified as stale. Unlocking an active run risks concurrent state writes.
</details>
