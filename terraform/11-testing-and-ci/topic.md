# Testing and CI/CD

A reliable pipeline separates code checks, plan review, and apply authorization. Keep the Terraform CLI, provider selections, backend, identity model, and variable sources consistent across stages.

## Practical pipeline

1. Check formatting: `terraform fmt -check -recursive`.
2. Initialize: `terraform init -input=false` using the approved backend and lock file.
3. Validate: `terraform validate`.
4. Run static security and policy checks.
5. Generate a plan with the correct environment identity and variables.
6. Publish it securely for review; require approval for production.
7. Apply the reviewed saved plan in the protected environment.

Never expose state, credentials, plan JSON, or unredacted logs as public artifacts. Do not give untrusted pull-request code production secrets or apply permissions.

## Terraform tests

Test files use `.tftest.hcl`. `terraform test` can run plan-based checks and can also create real infrastructure depending on the run blocks and setup. Use mocks or isolated test accounts where possible, and define cleanup for real resources.

```bash
terraform test
terraform test -filter=tests/network.tftest.hcl
```

| Tool / command | Use |
| --- | --- |
| `terraform validate` | Syntax and internal consistency |
| `terraform test` | Test module behavior with test files |
| `terraform plan` | Evaluate proposed changes in target context |
| `terraform show -json` | Feed plan details to policy/scanners; protect output |
| `terraform graph` | Emit a dependency graph; less common |

A clean validation result does not prove a plan is safe, affordable, or authorized.
