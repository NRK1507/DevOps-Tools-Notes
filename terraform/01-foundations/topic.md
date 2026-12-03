# Terraform Foundations

Terraform is an infrastructure-as-code tool. You describe the resources you want in configuration files; Terraform compares that configuration with its state and real provider APIs, then proposes changes.

## Core terms

| Term | Meaning |
| --- | --- |
| Configuration | `.tf` files that describe desired infrastructure |
| Provider | Plugin that talks to an API such as Azure, AWS, Kubernetes, or GitHub |
| Resource | An object Terraform creates or manages |
| Data source | A read-only lookup of an object managed elsewhere |
| State | Terraform’s record connecting configuration addresses to real objects |
| Root module | The working directory where you run Terraform |
| Plan | A proposed set of actions; it does not change infrastructure |

## First commands

Run these from the root module directory:

| Command | What it does | Example / use |
| --- | --- | --- |
| `terraform version` | Shows CLI version and platform | Check a CI runner or workstation |
| `terraform -help` | Lists command help | Quick command discovery |
| `terraform <command> -help` | Shows flags for a command | `terraform plan -help` |
| `terraform -chdir=env/dev plan` | Runs a command in another directory | Useful in scripts and monorepos |

**Important:** Terraform CLI version and provider version are separate. Pin both intentionally: the CLI through a version manager or CI image, and providers through `required_providers` plus the committed `.terraform.lock.hcl`.

## Safe learning setup

Start with a local-only example or a development cloud subscription. Cloud resources can cost money. Before a real apply, check the account, subscription/project, region, and plan. Never experiment in production.

```bash
terraform version
terraform -chdir=env/dev init
terraform -chdir=env/dev validate
terraform -chdir=env/dev plan
```

## Typical lifecycle

1. Write or review configuration.
2. Initialize providers and modules with `terraform init`.
3. Format and validate with `terraform fmt` and `terraform validate`.
4. Preview the change with `terraform plan`.
5. Review the full plan and apply it through the approved workflow.
6. Check outputs, monitoring, and the next plan for unexpected drift.

`terraform apply` can create, update, or destroy objects depending on the plan. An apply is not a single all-or-nothing transaction: some changes may succeed before a later operation fails.
