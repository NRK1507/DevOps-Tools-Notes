# Reusable Modules

A module is a collection of Terraform files used as one unit. The root module is the directory where a run starts; child modules package repeatable patterns. Use modules to create clear interfaces and consistent defaults, not merely to hide every resource.

## Call a local module

```hcl
module "network" {
  source        = "./modules/network"
  name          = "net-${var.environment}"
  location      = var.location
  address_space = ["10.20.0.0/16"]
}
```

For a registry module, specify its registry source and an intentional `version` constraint. Pin versions in production root modules and upgrade deliberately. The provider lock file does not lock registry module versions.

## Module interface

- Declare inputs with descriptions, types, and validation where useful.
- Return only values callers need through outputs.
- Declare provider requirements in each module; provider configuration is normally supplied by the root.
- Keep examples and tests for supported use cases.
- Avoid hidden assumptions about subscription, region, naming, or network ranges.

| Command | Use |
| --- | --- |
| `terraform init` | Installs newly referenced modules and providers |
| `terraform get` | Installs/updates modules; less common than `init` |
| `terraform modules` | Lists modules in this working directory |

Changing a module source or version requires initialization again. Use `terraform init -upgrade` only when you intend to update allowed selections and have reviewed the consequences.
