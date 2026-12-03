# Production Operations and Recovery

Production support starts with read-only inspection. Confirm root directory, workspace, cloud account/subscription, backend, and recent run before changing state or applying a plan.

## Diagnose safely

```bash
terraform version
terraform workspace show
terraform providers
terraform state list
terraform plan -refresh-only
```

A refresh-only plan shows differences Terraform observes remotely and proposes state updates. Review it; do not use it to hide unexplained drift. Decide whether configuration should adopt the change or the remote object should be restored.

## Import and refactor

An `import` block declares an import in configuration; plan and apply it through normal review. The CLI `terraform import ADDRESS ID` is also available, but it updates state and does not generate full resource configuration for you. Write and review matching configuration before normal management.

```hcl
import {
  to = azurerm_resource_group.app
  id = "/subscriptions/SUBSCRIPTION_ID/resourceGroups/rg-app-prod"
}
```

For address-only refactors, use a `moved` block:

```hcl
moved {
  from = azurerm_resource_group.old
  to   = azurerm_resource_group.app
}
```

`terraform state mv` and `terraform state rm` are lower-level recovery tools. Back up state, coordinate with the team, and plan immediately afterward. `state rm` stops Terraform tracking an object; it does not delete the remote object.

## Common incidents

- **Unexpected destroy/replacement:** Stop. Confirm identity/state, inspect address and attributes, check provider changes and drift, then correct configuration or use a reviewed `moved`/import operation.
- **Lock error:** Find the active CI/local run first. Do not force-unlock a lock owned by a running process.
- **Apply failed partway:** Some operations may have succeeded. Inspect remote resources, state, and a new plan before retrying.
- **Upgrade issue:** Review constraints and lock file; test in a non-production environment before promotion.
- **Quota/API error:** Check provider diagnostics, account limits, region availability, permissions, and API health before changing resource definitions.

**Important:** Avoid routine `-target`, manual state editing, and deleting a state file. These shortcuts can leave infrastructure unmanaged or state inconsistent.
