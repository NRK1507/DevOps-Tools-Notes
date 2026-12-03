# Assessment: Configuration and HCL

Try each question before opening its answer.

<details><summary><strong>1. What does the label `app` mean in `resource "azurerm_resource_group" "app"`?</strong></summary>

It is the local Terraform label, used to refer to this resource in configuration, for example `azurerm_resource_group.app.name`.
</details>

<details><summary><strong>2. How do Terraform files in one directory relate?</strong></summary>

All `.tf` files in that module directory form one configuration. File names are for organization; Terraform builds a dependency graph from references.
</details>

<details><summary><strong>3. What is the difference between `terraform fmt` and `terraform validate`?</strong></summary>

`fmt` standardizes layout. `validate` checks syntax and internal consistency after initialization.
</details>

<details><summary><strong>4. When should you use `depends_on`?</strong></summary>

Only when Terraform cannot infer a real dependency from resource references.
</details>

<details><summary><strong>5. Why can changing a resource label require a `moved` block?</strong></summary>

Terraform addresses include the label. A moved block tells Terraform the existing object has a new address so it is not treated as delete-and-create.
</details>

<details><summary><strong>6. Does validate confirm Azure credentials and quota?</strong></summary>

No. It does not validate provider API access or remote infrastructure. A plan checks configuration in the context of a run.
</details>
