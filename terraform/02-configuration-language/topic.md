# Configuration and HCL

Terraform configuration uses HCL. Terraform loads all `.tf` files in a directory together; filenames help people organize code, not determine execution order.

## Common blocks

```hcl
terraform {
  required_version = ">= 1.5.0, < 2.0.0"
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}

provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "app" {
  name     = "rg-app-dev"
  location = "eastus"
}
```

`azurerm_resource_group` is the type; `app` is its local label. Reference its name as `azurerm_resource_group.app.name`.

## Expressions and organization

| Feature | Purpose | Example |
| --- | --- | --- |
| Variable | Input from caller | `var.environment` |
| Local | Name a calculated value | `local.common_tags` |
| Resource reference | Connect resources and infer order | `azurerm_resource_group.app.name` |
| `for_each` | Create instances from keyed data | `for_each = var.subnets` |
| Conditional | Choose a value | `var.public ? 1 : 0` |
| Function | Transform a value | `lower(var.environment)` |

Terraform infers dependencies from references. Use `depends_on` only when there is a real dependency Terraform cannot infer.

## Format and validate

| Command | Syntax | Use |
| --- | --- | --- |
| `terraform fmt` | `terraform fmt -recursive` | Format configuration in this directory and child modules |
| `terraform validate` | `terraform validate` | Check syntax and internal consistency after init |
| `terraform validate -json` | `terraform validate -json` | Machine-readable CI output |

`validate` does not contact cloud APIs or prove credentials, quotas, or remote objects are valid. Use `plan` for a run-specific check.

**Important:** Keep configuration readable and use stable resource keys. Renaming a resource label changes its Terraform address; use a `moved` block when refactoring a managed object.
