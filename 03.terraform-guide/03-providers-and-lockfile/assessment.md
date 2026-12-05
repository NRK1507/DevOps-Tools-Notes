# Assessment: Providers and Dependency Locking

Try each question before opening its answer.

<details><summary><strong>1. What problem does `.terraform.lock.hcl` solve?</strong></summary>

It records selected provider versions and checksums so initialized configurations can use consistent provider packages.
</details>

<details><summary><strong>2. Should `.terraform/` be committed?</strong></summary>

No. It contains downloaded working data. Commit the lock file instead.
</details>

<details><summary><strong>3. What does `terraform init -upgrade` change?</strong></summary>

It can select newer provider/module versions allowed by constraints and update lock information. Use it deliberately, then review and test the changes.
</details>

<details><summary><strong>4. Does the provider lock file pin the Terraform CLI version?</strong></summary>

No. Manage the CLI version separately.
</details>

<details><summary><strong>5. CI lacks lock-file checksums for its platform. What command can help?</strong></summary>

`terraform providers lock` can prepare checksums for specified platforms; review and commit the resulting lock-file change.
</details>
