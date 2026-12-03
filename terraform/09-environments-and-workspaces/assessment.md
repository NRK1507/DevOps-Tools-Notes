# Assessment: Environments and Workspaces

Try each question before opening its answer.

<details><summary><strong>1. Give two ways to organize Terraform environments.</strong></summary>

Use separate root directories or separate repositories/pipelines, often sharing child modules.
</details>

<details><summary><strong>2. Why separate production credentials and backend state?</strong></summary>

Isolation limits accidental cross-environment changes and helps enforce different access and approval policies.
</details>

<details><summary><strong>3. What does `terraform workspace show` report?</strong></summary>

It reports the currently selected workspace for the working directory/backend.
</details>

<details><summary><strong>4. Are workspaces a security boundary?</strong></summary>

No. They share configuration and backend access; workspace names do not isolate credentials.
</details>

<details><summary><strong>5. Name four things to verify before production apply.</strong></summary>

Identity/account, root directory, backend/state, workspace, variables, and reviewed plan are key checks.
</details>

<details><summary><strong>6. When might separate roots be clearer than workspaces?</strong></summary>

When environments have different policies, identities, backends, or resource shapes.
</details>
