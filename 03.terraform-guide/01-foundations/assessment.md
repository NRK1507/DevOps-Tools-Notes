# Assessment: Terraform Foundations

Try each question before opening its answer. Questions move from core concepts to production scenarios.

<details>
<summary><strong>1. What is the difference between a provider, resource, and data source?</strong></summary>

A provider communicates with an API. A resource is an object Terraform manages. A data source reads an object without managing its lifecycle.
</details>

<details>
<summary><strong>2. Does <code>terraform plan</code> create infrastructure? What does it show?</strong></summary>

No. It compares configuration, state, and observed remote objects, then proposes actions for review.
</details>

<details>
<summary><strong>3. What is state used for?</strong></summary>

State maps Terraform configuration addresses to real objects and stores attributes Terraform needs for future operations. It may contain sensitive values.
</details>

<details>
<summary><strong>4. Why control CLI and provider versions separately?</strong></summary>

They are different software components. Pinning both helps local development and CI behave consistently.
</details>

<details>
<summary><strong>5. A plan proposes deleting a production database. What should you do?</strong></summary>

Do not apply yet. Confirm account, state, workspace, and configuration; inspect why deletion is planned; check backups, dependencies, impact, and the change approval process.
</details>

<details>
<summary><strong>6. If an apply fails, does Terraform roll back every successful earlier change?</strong></summary>

No. An apply is not globally atomic. Inspect remote resources, state, and a new plan before retrying.
</details>
