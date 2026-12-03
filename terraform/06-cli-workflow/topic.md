# Plan, Apply, and Destroy Workflow

Use a repeatable sequence so each infrastructure change is reviewable. `plan` previews actions; `apply` performs them. A plan can become stale if configuration, state, or remote infrastructure changes.

## Daily workflow

```bash
terraform init
terraform fmt -check -recursive
terraform validate
terraform plan -var-file="dev.tfvars" -out="tfplan"
terraform show "tfplan"
terraform apply "tfplan"
```

| Command | What it does |
| --- | --- |
| `terraform init` | Initializes backend and installs dependencies |
| `terraform fmt -check -recursive` | CI check; fails when files need formatting |
| `terraform validate` | Checks configuration structure after init |
| `terraform plan` | Previews proposed changes |
| `terraform plan -out=tfplan` | Saves a plan for reviewed automation |
| `terraform show tfplan` | Inspects a saved plan |
| `terraform apply tfplan` | Applies that saved plan if still valid |
| `terraform show -json tfplan` | Exports plan details for policy tools; protect output |

Saved plan files can contain sensitive values. Keep them access-controlled and short-lived. A saved plan is not permanent approval; Terraform rejects it if stale.

## Operational modes

- `terraform plan -refresh-only` previews state updates based on observed remote changes; review before `terraform apply -refresh-only`.
- `terraform plan -destroy` previews destruction. Confirm the target and authorization.
- `terraform destroy` is destructive. Prefer a reviewed destroy plan for controlled teardown.
- `-target` limits operations and can leave the full configuration partly reconciled. Reserve it for exceptional recovery and follow with a full plan.
- `-auto-approve` skips the interactive prompt. Use only in protected automation with review, identity controls, and audit records.

**Important:** Confirm account/subscription, state, workspace, and variables before any write operation. Never run an unattended production apply without approval and policy gates.
