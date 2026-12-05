# Environments and Workspaces

An environment boundary should make it hard to apply to the wrong account or state. Common approaches are separate root directories (`env/dev`, `env/prod`) or separate repositories/pipelines, with shared modules for common patterns. Keep production credentials, state, and approval controls isolated.

## Separate root directories

```text
env/
  dev/  (main.tf, backend.tf, dev.tfvars)
  prod/ (main.tf, backend.tf, prod.tfvars)
modules/
  network/
  app/
```

```bash
terraform -chdir=env/dev init
terraform -chdir=env/dev plan -var-file=dev.tfvars
```

Use explicit backend keys/containers per environment and least-privilege identities. Do not commit credentials in `.tfvars` files.

## Workspaces

```bash
terraform workspace list
terraform workspace show
terraform workspace new test
terraform workspace select test
```

Workspaces create multiple state instances for one configuration and backend. They can fit short-lived or similar deployments, but are not a security boundary: they share configuration and backend access. Separate roots/backends are often clearer for production environments with different policies, credentials, or resource shapes.

**Important:** Before plan/apply, verify the selected subscription/account, root directory, workspace, and variable file. Workspace names alone do not select cloud credentials or guarantee isolation.
