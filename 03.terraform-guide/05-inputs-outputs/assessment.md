# Assessment: Variables, Locals, and Outputs

Try each question before opening its answer.

<details><summary><strong>1. When should you use a variable, a local, or an output?</strong></summary>

Variables accept module input; locals name expressions calculated inside the module; outputs expose selected values to callers or operators.
</details>

<details><summary><strong>2. What benefit does a type constraint provide?</strong></summary>

It documents the expected shape and helps Terraform catch invalid input values early.
</details>

<details><summary><strong>3. What does a validation block do?</strong></summary>

It checks a condition on an input and returns a clear error message when the value is outside the allowed set.
</details>

<details><summary><strong>4. Give two ways to supply non-secret environment-specific values.</strong></summary>

Use a selected `.tfvars` file with `-var-file`, or environment variables using the `TF_VAR_` prefix.
</details>

<details><summary><strong>5. Does `sensitive = true` encrypt a value or remove it from state?</strong></summary>

No. It affects display behavior; protect the state and plan separately.
</details>

<details><summary><strong>6. How can a pipeline read outputs as JSON?</strong></summary>

Run `terraform output -json`, and handle its output as potentially sensitive data.
</details>
