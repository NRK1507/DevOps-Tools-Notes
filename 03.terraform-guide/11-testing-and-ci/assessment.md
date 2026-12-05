# Assessment: Testing and CI/CD

Try each question before opening its answer.

<details><summary><strong>1. List the main steps from format check through production apply.</strong></summary>

Format check, init, validate, security/policy checks, plan, secure review and approval, then apply the reviewed plan.
</details>

<details><summary><strong>2. Why should apply run from a protected pipeline stage?</strong></summary>

It controls who can use deployment credentials, ensures the plan is reviewed, and preserves an audit trail.
</details>

<details><summary><strong>3. Can `terraform test` create billable infrastructure?</strong></summary>

Yes, depending on test run blocks and setup. Use mocks or isolated accounts and clean up resources.
</details>

<details><summary><strong>4. What does `terraform validate` fail to check?</strong></summary>

It does not confirm API access, credentials, quotas, remote state availability, or whether the plan is safe.
</details>

<details><summary><strong>5. Why protect `terraform show -json` output?</strong></summary>

It can include sensitive values and detailed infrastructure data.
</details>

<details><summary><strong>6. Name two controls that keep untrusted pull requests from production credentials.</strong></summary>

Do not expose production secrets to PR jobs; restrict apply permissions to protected branches/environments and use least-privilege tokens.
</details>
