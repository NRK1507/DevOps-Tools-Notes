# Assessment: Terraform Security

Try each question before opening its answer.

<details><summary><strong>1. Why is workload identity usually safer than a long-lived client secret?</strong></summary>

It avoids storing a reusable secret and can issue short-lived credentials tied to a trusted workload.
</details>

<details><summary><strong>2. Does marking a variable sensitive keep it out of state?</strong></summary>

No. It mainly changes display behavior. State and plan artifacts still need protection.
</details>

<details><summary><strong>3. Which Terraform file should be committed, and which working files should not?</strong></summary>

Commit `.terraform.lock.hcl`. Do not commit `.terraform/`, state, plans, or secret-bearing tfvars files.
</details>

<details><summary><strong>4. Name three controls for a production Terraform pipeline.</strong></summary>

Least-privilege identity, reviewed plan/approval, protected branches, security policy checks, and audit logging are examples.
</details>

<details><summary><strong>5. Why is state access similar to credential access?</strong></summary>

State can contain secrets and detailed resource attributes that could enable further access or expose sensitive infrastructure.
</details>

<details><summary><strong>6. What risk can `TF_LOG` introduce?</strong></summary>

Debug logs can expose credentials or sensitive request/response data and may be retained in CI logs.
</details>
