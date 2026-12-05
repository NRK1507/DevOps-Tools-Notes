# Variables, Locals, and Outputs

Variables are module inputs. Locals name calculated expressions. Outputs expose selected values to a parent module or operator. Keep interfaces small, typed, and documented.

## Input variables

```hcl
variable "environment" {
  description = "Deployment environment name."
  type        = string
  nullable    = false

  validation {
    condition     = contains(["dev", "test", "prod"], var.environment)
    error_message = "environment must be dev, test, or prod."
  }
}

variable "tags" {
  description = "Tags applied to supported resources."
  type        = map(string)
  default     = {}
}
```

Provide non-secret values through `*.tfvars` files (`terraform plan -var-file=dev.tfvars`) or `TF_VAR_environment`. Keep secrets out of source control and command history; prefer the CI/platform identity or a secrets manager.

## Locals and outputs

```hcl
locals {
  name = "app-${var.environment}"
}

output "resource_group_name" {
  description = "Name of the application resource group."
  value       = azurerm_resource_group.app.name
}
```

| Command | Use |
| --- | --- |
| `terraform output` | Show root outputs from state |
| `terraform output resource_group_name` | Show one output |
| `terraform output -json` | Machine-readable output for automation |

Marking an output `sensitive = true` hides it in some CLI displays; it does not remove it from state or make it safe to publish. Avoid outputting credentials unless necessary.

Terraform defines precedence among defaults, environment variables, variable files, and CLI `-var` options. Avoid layering many sources in production: make the selected environment and values obvious in pipeline logs without printing secrets.
