# Providers and Dependency Locking

Providers are plugins that implement resource and data-source operations. Declare each provider requirement. Commit `.terraform.lock.hcl` so teammates and CI use the selected provider versions and checksums.

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}
```

| Command | What it does | Practical use |
| --- | --- | --- |
| `terraform init` | Installs providers/modules and initializes backend | First run or changed configuration |
| `terraform init -upgrade` | Selects newer versions allowed by constraints | Planned dependency update; review lock changes |
| `terraform providers` | Shows provider requirements by module | Diagnose incompatible module requirements |
| `terraform providers lock` | Updates lock-file checksums for platforms | Prepare lock entries for CI platforms |

Commit `.terraform.lock.hcl`; do not commit `.terraform/`, which contains downloaded working data. Control the CLI version separately through a version manager or CI image.

Root modules should use an intentional tested version range to prevent surprise upgrades. Reusable child modules usually declare the minimum version they need, leaving selection to the root module.

`~> 4.0` permits versions below `5.0`; `~> 4.2.1` permits patch releases below `4.3.0`. Read version constraints carefully. A lock file locks provider selections, not the Terraform CLI or registry module versions. Pin registry modules in their module blocks.
