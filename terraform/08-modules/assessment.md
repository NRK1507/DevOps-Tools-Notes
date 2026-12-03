# Assessment: Reusable Modules

Try each question before opening its answer.

<details><summary><strong>1. What is the difference between a root module and a child module?</strong></summary>

The root module is the working directory where Terraform runs. A child module is called by another module to encapsulate a reusable set of resources and interfaces.
</details>

<details><summary><strong>2. How do local and registry module sources differ?</strong></summary>

A local source points to a directory in the repository. A registry source identifies a published module and can use a version constraint.
</details>

<details><summary><strong>3. Why pin a registry module version in production?</strong></summary>

To avoid an unreviewed module change altering infrastructure behavior between runs.
</details>

<details><summary><strong>4. Does `.terraform.lock.hcl` lock registry module versions?</strong></summary>

No. Specify module versions in module blocks.
</details>

<details><summary><strong>5. What makes a good module input interface?</strong></summary>

Small, documented, typed inputs with useful validation and no hidden environment assumptions.
</details>

<details><summary><strong>6. Which command should you rerun after adding a module source?</strong></summary>

Run `terraform init` to install the module.
</details>
