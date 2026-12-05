# Resources, Data Sources, and Lifecycle

A resource is managed by Terraform. A data source reads an object without taking ownership of it. Do not declare the same real object as managed in multiple states; this can cause conflicting changes.

## References and ordering

```hcl
resource "azurerm_resource_group" "app" {
  name     = "rg-app-dev"
  location = var.location
}

resource "azurerm_storage_account" "app" {
  name                     = var.storage_name
  resource_group_name      = azurerm_resource_group.app.name
  location                 = azurerm_resource_group.app.location
  account_tier             = "Standard"
  account_replication_type = "LRS"
}
```

The reference creates an implicit dependency. Terraform creates the group first and destroys it after its dependent account.

## Multiple instances

Use `count` for interchangeable numbered instances. Use `for_each` when instances have stable, meaningful keys; keys become part of resource addresses.

```hcl
resource "azurerm_resource_group" "team" {
  for_each = var.teams
  name     = "rg-${each.key}-${var.environment}"
  location = var.location
  tags     = each.value
}
```

Avoid changing a `for_each` key casually: Terraform may plan to remove the old instance and add a new one.

## Lifecycle rules

- `prevent_destroy = true` blocks planned destruction while the rule remains in configuration. It is not a backup.
- `create_before_destroy = true` may reduce replacement downtime when APIs and names allow parallel creation.
- `ignore_changes = [tags]` suppresses diffs for selected attributes. Use narrowly and document the external owner; broad use can hide drift.

Terraform infers dependencies from references. Use `depends_on` only when a real dependency is not visible in those references.

**Important:** Read plan actions carefully. `-/+` indicates replacement. Confirm data retention, downtime, dependencies, and rollback steps before applying.
