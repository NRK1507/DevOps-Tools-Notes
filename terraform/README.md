# Terraform for DevOps & Platform Engineers

A practical learning path for building, reviewing, securing, and supporting Terraform used by teams. It starts with the command workflow and grows toward reusable modules, secure state, CI/CD, and production recovery. Examples use Azure where a cloud resource is useful, but most CLI concepts apply across providers.

## Learning Path

| # | Topic | Reference | Assessment | Focus |
| --- | --- | --- | --- | --- |
| 01 | Foundations | [Topic](01-foundations/topic.md) | [Assessment](01-foundations/assessment.md) | Terraform workflow and core terms |
| 02 | Configuration and HCL | [Topic](02-configuration-language/topic.md) | [Assessment](02-configuration-language/assessment.md) | HCL, expressions, formatting, validation |
| 03 | Providers and Locking | [Topic](03-providers-and-lockfile/topic.md) | [Assessment](03-providers-and-lockfile/assessment.md) | Provider versions, initialization, lock files |
| 04 | Resources and Lifecycle | [Topic](04-resources-data-lifecycle/topic.md) | [Assessment](04-resources-data-lifecycle/assessment.md) | Dependencies, instances, lifecycle, safe changes |
| 05 | Inputs and Outputs | [Topic](05-inputs-outputs/topic.md) | [Assessment](05-inputs-outputs/assessment.md) | Variables, locals, validation, outputs |
| 06 | CLI Workflow | [Topic](06-cli-workflow/topic.md) | [Assessment](06-cli-workflow/assessment.md) | Plan, apply, destroy, reviewed automation |
| 07 | State and Backends | [Topic](07-state-and-backends/topic.md) | [Assessment](07-state-and-backends/assessment.md) | Remote state, locking, inspection, recovery |
| 08 | Modules | [Topic](08-modules/topic.md) | [Assessment](08-modules/assessment.md) | Reusable module interfaces and versions |
| 09 | Environments | [Topic](09-environments-and-workspaces/topic.md) | [Assessment](09-environments-and-workspaces/assessment.md) | Environment separation and workspaces |
| 10 | Security | [Topic](10-security/topic.md) | [Assessment](10-security/assessment.md) | Identity, secrets, state, CI controls |
| 11 | Testing and CI/CD | [Topic](11-testing-and-ci/topic.md) | [Assessment](11-testing-and-ci/assessment.md) | Validation, tests, policy, pipeline gates |
| 12 | Production Operations | [Topic](12-production-operations/topic.md) | [Assessment](12-production-operations/assessment.md) | Drift, import, refactors, incident recovery |

## How to Use This Guide

- Work through the folders in order; complete each assessment before moving on.
- **Important** notes call out commands and decisions that matter in production support and interviews.
- Use a disposable environment or development subscription. Plans and tests can still make real API calls or create billable infrastructure.
- Read the full plan, confirm account/subscription, state, workspace, and variables before any apply.
- Treat state, saved plans, plan JSON, debug logs, and crash logs as sensitive.
- Follow your organization’s identity, review, approval, and change-management rules.

## Learning Outcomes

You should be able to explain Terraform’s plan/apply model, create reusable configuration, control provider dependencies, protect state and credentials, review and automate infrastructure changes, and investigate drift, import, and state incidents safely.

## Official References

- [Terraform CLI commands](https://developer.hashicorp.com/terraform/cli/commands)
- [Provider requirements](https://developer.hashicorp.com/terraform/language/providers/requirements)
- [State and backends](https://developer.hashicorp.com/terraform/language/state/backends)
- [Managing sensitive data](https://developer.hashicorp.com/terraform/language/manage-sensitive-data)
- [Terraform test command](https://developer.hashicorp.com/terraform/cli/commands/test)
