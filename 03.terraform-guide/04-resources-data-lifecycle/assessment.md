# Assessment: Resources, Data Sources, and Lifecycle

Try each question before opening its answer.

<details><summary><strong>1. When should you use a data source instead of a resource?</strong></summary>

Use a data source to read an object managed elsewhere or outside this configuration. Use a resource when this state should manage its lifecycle.
</details>

<details><summary><strong>2. How does a resource reference establish order?</strong></summary>

It tells Terraform one resource needs an attribute from another, so Terraform creates the dependency first and reverses the order for destruction.
</details>

<details><summary><strong>3. When is `for_each` better than `count`?</strong></summary>

When instances have meaningful stable keys, rather than being interchangeable numbered instances.
</details>

<details><summary><strong>4. What risk comes from changing a `for_each` key?</strong></summary>

Terraform may see the old address removed and a new one added, causing replacement or disruption unless the address change is handled deliberately.
</details>

<details><summary><strong>5. What does `prevent_destroy` protect against, and what does it not do?</strong></summary>

It blocks a planned destroy while configured. It does not back up data or protect against manual/API deletion.
</details>

<details><summary><strong>6. Why keep `ignore_changes` narrow?</strong></summary>

Broad ignores can hide meaningful drift and prevent Terraform from correcting an unintended change.
</details>

<details><summary><strong>7. What does `-/+` in a plan indicate?</strong></summary>

The resource is planned for destruction and replacement. Review downtime, data loss, and dependencies before applying.
</details>
