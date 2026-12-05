# Assessment: State, Backends, and Locking

Try each question before opening its answer.

<details><summary><strong>1. What does state map, and why can it contain secrets?</strong></summary>

It maps Terraform addresses to real objects and stores attributes needed for management. Providers may return sensitive attributes that Terraform records in state.
</details>

<details><summary><strong>2. Name four controls for a team’s remote backend.</strong></summary>

Encryption, least-privilege access, locking where supported, and versioning/backups are common controls.
</details>

<details><summary><strong>3. Which commands list tracked addresses and display one object?</strong></summary>

Use `terraform state list` and `terraform state show ADDRESS`.
</details>

<details><summary><strong>4. Why should raw state not appear in CI logs?</strong></summary>

It can contain secrets and detailed infrastructure data. Logs are often retained and visible to a wider audience.
</details>

<details><summary><strong>5. When is `terraform force-unlock` appropriate?</strong></summary>

Only after confirming the lock is stale, no run is active, and you have verified the lock ID. It is a last resort.
</details>

<details><summary><strong>6. Does locking prevent separate state files managing the same resource?</strong></summary>

No. Locking coordinates writers to one state, not ownership across separate state files.
</details>
