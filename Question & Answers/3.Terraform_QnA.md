# Terraform Q&A

Questions are segregated by level. Answers are hidden by default — click the question to reveal the answer.

---

## Basic Level



<details>
<summary>1. What are the main Terraform commands?</summary>

→ **Init**: it will initialize the working directory for other Terraform commands. (.terraform hidden file will be created)

→ **Fmt**: It will format the configuration properly

→ **Validate**: it will check whether the configuration is valid or not

→ **Plan**: shows changes required by the current configuration

→ **Apply**: create or update the infrastructure

→ **Destroy**: destroyed previously created infrastructure

→ **Output**: Output variable file will show some important info so other members in the team can know the states easily

→ **Show**: show the current state of the saved plan

</details>

<details>
<summary>2. Terraform lockstate — how to lock/unlock them?</summary>

→ Azure Storage blobs are automatically locked before any operation that writes state. This prevents concurrent state operations and corruption.

→ Terraform automatically locks the state file when you run commands that modify infrastructure (like `terraform apply`, `terraform plan`).

→ Manual locking: `terraform lock` and `terraform unlock [LOCK_ID]`.

→ Reference: https://learn.microsoft.com/en-us/azure/developer/terraform/store-state-in-azure-storage

</details>

<details>
<summary>3. What is a dynamic block in Terraform?</summary>

→ A dynamic block creates repeatable nested blocks within a resource.

→ It is similar to the `for` expression.

→ Useful when you need to create multiple instances of a block but don't know the exact number or properties in advance.

→ It loops over a collection and creates blocks conditionally.

</details>

<details>
<summary>4. How do you create 10 Azure VMs in Terraform?</summary>

→ Use `count = 10` and name the VMs dynamically using `${count.index}`.

→ Apply the same pattern for subnet and other modules as per requirement.

</details>

<details>
<summary>5. How to create an AKS cluster using Terraform?</summary>

→ Terraform has separate documentation for AKS cluster creation.

→ Reference: https://developer.hashicorp.com/terraform/tutorials/kubernetes/aks

</details>

<details>
<summary>6. How can we export data from one module to another?</summary>

→ In Terraform, Outputs are used to define values accessible by other modules.

→ Define an output in the source module using the `output` block.

→ Reference it in the calling module using `module.MODULE_NAME.OUTPUT_NAME`.

**Example:**

modules/vnet/outputs.tf:
<pre>
output "vnet_id" {
  value = azurerm_virtual_network.main.id
}
</pre>

main.tf:
<pre>
module "vnet" {
  source = "./modules/vnet"
}
</pre>

</details>

<details>
<summary>7. How will you make an object of one module available for the other module at a high level?</summary>

→ An output variable is defined in resource configuration.

→ Declare the output variable of module_A.

→ Create a file `variable.tf` for module_B.

→ Establish the input variable inside this file having the same name as the key defined in module_B.

→ Replicate the process for making variables available to other modules.

</details>

<details>
<summary>8. If I have created EC2 and VPC using Terraform and the tfstate file got deleted, can you recover it? (File is only on the local machine, not on S3 or DynamoDB)?</summary>

→ You can import the resources that are created by Terraform using the `terraform import` command, and then they will come into the state file.

<pre>
terraform import &lt;resource_type.resource_name&gt; &lt;real_resource_id&gt;
</pre>

</details>

<details>
<summary>9. I want to put all the Terraform files in Git, from there all the infrastructure has to be managed. How do you achieve this?</summary>

→ Create a dedicated Git repository (e.g., `infrastructure`) to hold all Terraform configuration files.

→ Organize files and directories for modularity and environment-specific configurations.

→ Do not commit secrets or private keys directly. Use environment variables or secret management tools (like HashiCorp Vault or cloud provider secret services).

</details>

<details>
<summary>10. Explain how you run Terraform in the pipeline?</summary>

→ Store Terraform code in a Git repository.

→ Use a CI/CD tool (Azure DevOps or GitHub Actions) to trigger the pipeline on code changes.

→ The pipeline authenticates to the cloud provider using a service principal or managed identity.

→ Run `terraform init` to initialize providers and backend.

→ Run `terraform plan` to generate an execution plan for review.

→ Run `terraform apply -auto-approve` to apply changes after approval.

→ Store the state file in a remote backend (e.g., Azure Storage) with state locking enabled.

</details>

<details>
<summary>11. Have you heard of HashiCorp Vault?</summary>

→ HashiCorp Vault is a secrets management tool used to securely store, access, and distribute secrets like passwords, API keys, and certificates.

→ It provides encryption as a service, dynamic secrets, and lease management.

→ Terraform can integrate with Vault to fetch secrets dynamically instead of hardcoding them in code or state files.

</details>

<details>
<summary>12. What kind of changes will you make to the Terraform code to use it in different regions and environments?</summary>

→ Use variables for region, environment name, resource names, and tags so the same code can be reused.

→ Use separate `.tfvars` files for each environment (e.g., `dev.tfvars`, `prod.tfvars`).

→ Use Terraform workspaces or separate state files per environment to isolate state.

→ Use conditional logic or modules to handle environment-specific differences (e.g., different VM sizes for dev vs prod).

</details>

---

## Intermediate Level



<details>
<summary>1. How to get manually created AKS instances into Terraform?</summary>

→ Using the `terraform import` command we can bring manually created AKS instances into Terraform.

→ Important: Before running `terraform import`, we must manually write a resource configuration block for the resource.

→ **Step 1**: Get the resource group name & ID from Azure.

→ **Step 2**: Create `import.tf` file and mention the target resource and ID.

<pre>
import {
  id = "full_resource_id"
  to = azurerm_kubernetes_cluster.example
}
</pre>

→ **Step 3**: Run `terraform plan` and `terraform apply`.

→ **Step 4**: After applying, comment out the import block.

</details>

<details>
<summary>2. How do you manage secrets in Terraform without hardcoding them?</summary>

→ Secrets in Terraform are managed using Azure Key Vault, fetching them dynamically at runtime instead of hardcoding them in code or state files.

**Example:**
<pre>
data "azurerm_key_vault" "example" {
  name                = "my-keyvault"
  resource_group_name = "my-resource-group"
}

data "azurerm_key_vault_secret" "db_password" {
  name         = "db-password"
  key_vault_id = data.azurerm_key_vault.example.id
}

resource "azurerm_sql_server" "example" {
  name                         = "my-sql-server"
  resource_group_name          = "my-resource-group"
  location                     = "eastus"
  version                      = "12.0"
  administrator_login           = "adminuser"
  administrator_login_password  = data.azurerm_key_vault_secret.db_password.value
}
</pre>

</details>

<details>
<summary>3. What's the difference between count and for_each? Give a real-world use case.?</summary>

→ **`count`** is used when you want to create multiple identical resources.

<pre>
resource "azurerm_storage_account" "example" {
  count                    = 3
  name                     = "storage${count.index}"
  resource_group_name      = "rg-demo"
  location                 = "eastus"
  account_tier             = "Standard"
  account_replication_type = "LRS"
}
</pre>

→ **`for_each`** is used when you want to create multiple resources that are similar but need unique configurations or keys.

<pre>
variable "storage_accounts" {
  type = map(string)
  default = {
    sa1 = "eastus"
    sa2 = "westeurope"
  }
}

resource "azurerm_storage_account" "example" {
  for_each                 = var.storage_accounts
  name                     = each.key
  location                 = each.value
  resource_group_name      = "rg-demo"
  account_tier             = "Standard"
  account_replication_type = "LRS"
}
</pre>

→ Use `count` for identical resources and `for_each` when each resource needs unique attributes or identifiers.

</details>

<details>
<summary>4. How do you handle drift detection in Terraform?</summary>

→ Drift detection is done using the `terraform plan` command, which compares the real infrastructure in Azure with the state file.

→ If Terraform detects differences (like someone manually changing a resource in Azure), it shows those drifts in the plan output.

→ You can then decide whether to fix it by re-applying the configuration (`terraform apply`) or updating the code and state to match the current setup.

</details>

<details>
<summary>5. What is a Terraform remote backend, and why is it important?</summary>

→ A Terraform remote backend is where Terraform stores its state file remotely instead of locally.

→ It's important because it allows collaboration, consistency, and state locking to prevent multiple people or pipelines from changing the same infrastructure at once.

**Example (Azure):**
<pre>
terraform {
  backend "azurerm" {
    resource_group_name   = "terraform-storage-rg"
    storage_account_name  = "terraformstatexlrwdrzs"
    container_name        = "tfstatefiles"
    key                   = "terraform.tfstate"
  }
}
</pre>

</details>

<details>
<summary>6. Where do you store the Terraform state files?</summary>

→ In an Azure Storage Account using a remote backend (azurerm).

</details>

<details>
<summary>7. How do you manage multiple environments (dev, staging, prod) in Terraform?</summary>

→ It depends on the requirement. If the team is big and wants strict isolation, keep separate state files for each environment.

→ If the team is small, use workspaces to manage multiple environments.

→ Terraform workspaces provide isolation for different environments (e.g., dev, staging & prod).

**Workspace commands:**
<pre>
$ terraform workspace list
$ terraform workspace new workspace_name
$ terraform workspace select workspace_name
$ terraform apply -var-file='dev.tfvars' / -var-file='stag.tfvars'
</pre>

→ Note: `terraform.tfstate.d` folder gets created whenever a workspace is created, containing all the environment folders.

</details>

<details>
<summary>8. Difference between local-exec and remote-exec provisioners.?</summary>

→ **`local-exec`** runs commands locally on the Terraform host (e.g., Azure DevOps agent).

<pre>
resource "azurerm_resource_group" "example" {
  name     = "demo-rg"
  location = "eastus"

  provisioner "local-exec" {
    command = "echo Resource Group ${self.name} created successfully"
  }
}
</pre>

→ **`remote-exec`** runs commands remotely inside the created resource, such as an Azure VM.

<pre>
resource "azurerm_linux_virtual_machine" "vm" {
  name                  = "demo-vm"
  resource_group_name   = "demo-rg"
  location              = "eastus"
  size                  = "Standard_B1s"
  admin_username        = "azureuser"
  network_interface_ids = [azurerm_network_interface.example.id]

  admin_ssh_key {
    username   = "azureuser"
    public_key = file("~/.ssh/id_rsa.pub")
  }

  provisioner "remote-exec" {
    inline = [
      "sudo apt-get update -y",
      "sudo apt-get install nginx -y"
    ]
  }
}
</pre>

</details>

<details>
<summary>9. How do you safely roll back infrastructure changes after a failed deployment?</summary>

→ I handle rollbacks by reverting to a previous Git version and re-applying it using the remote state stored in Azure Storage, ensuring consistent and safe recovery.

→ **Step 1**: Check the Terraform state file in Azure Storage (remote backend).

→ **Step 2**: Roll back your code repository to the previous Git tag or commit (e.g., `git checkout release-v1.2`).

→ **Step 3**: Run `terraform init`, `terraform plan`, `terraform apply`.

→ This reapplies the last stable configuration, restoring the previous infrastructure setup.

</details>

<details>
<summary>10. Explain terraform refresh vs terraform plan.?</summary>

→ `terraform refresh` updates the state file to match real infrastructure.

→ `terraform plan` compares your code with the state to show what changes Terraform will make.

</details>

<details>
<summary>11. How do you write reusable Terraform modules?</summary>

→ I create reusable Terraform modules by encapsulating resources with variables and outputs.

→ The same module can be used across Azure environments just by changing inputs.

→ Version modules and store them in a module registry or Git repository.

</details>

<details>
<summary>12. What is a null resource in Terraform?</summary>

→ A null resource does not create or manage any infrastructure.

→ It is used as a placeholder or a trigger for other resources.

<pre>
resource "null_resource" "example" {
  provisioner "local-exec" {
    command = "echo 'This is a test script'"
  }

  triggers = {
    always_run = "${timestamp()}"
  }
}
</pre>

</details>

---

## Advanced / Production Troubleshooting

<details>
<summary>1. What is Terraform and how does it manage infrastructure state?</summary>

→ Terraform is an Infrastructure as Code (IaC) tool that uses declarative configuration to manage infrastructure.

→ It maintains a state file (`terraform.tfstate`) that maps real-world resources to your configuration.

→ The state file tracks metadata, dependencies, and the current status of managed resources.

→ Terraform compares the state file with the desired configuration to determine what changes are needed.

</details>

<details>
<summary>2. Terraform state file is accidentally deleted — how would you recover the infrastructure state?</summary>

→ Use `terraform import` to bring existing cloud resources back into a new state file.

→ If a backup exists (e.g., versioning enabled on Azure Storage), restore the state file from the previous version.

→ Re-run `terraform init` and `terraform apply` to reconcile the state with the real infrastructure.

</details>

<details>
<summary>3. Multiple team members are working on the same Terraform code and state — how do you prevent conflicts?</summary>

→ Use a remote backend with state locking (e.g., Azure Storage) so only one operation can modify state at a time.

→ Use a CI/CD pipeline with code reviews and pull request approvals.

→ Use separate workspaces or state files per environment/team to isolate changes.

→ Communicate planned changes and avoid running `terraform apply` simultaneously.

</details>

<details>
<summary>4. Terraform apply failed in the middle of execution — how do you recover from a partial deployment?</summary>

→ Run `terraform plan` to see what was applied and what remains.

→ Fix the issue in code or configuration.

→ Re-run `terraform apply` — Terraform is idempotent and will only apply remaining changes.

→ If a resource is stuck, use `terraform state rm` or `terraform state mv` to clean up state, then re-apply.

</details>

<details>
<summary>5. Terraform shows drift between infrastructure and state — how do you identify and fix it?</summary>

→ Run `terraform plan` to identify drift — it shows differences between real infrastructure and state.

→ Fix by re-applying the configuration (`terraform apply`) to bring infrastructure back to code.

→ If the manual change is intended, update the code or state to match.

</details>

<details>
<summary>6. Terraform plan shows unexpected resource changes — how do you troubleshoot it?</summary>

→ Review the diff in `terraform plan` output.

→ Check if provider versions changed, `count`/`for_each` changed, or tags/labels were modified.

→ Look for `lifecycle` blocks like `create_before_destroy`.

→ Compare against state using `terraform show`.

</details>

<details>
<summary>7. Remote backend (like S3) is not accessible — how do you debug backend issues?</summary>

→ Verify cloud credentials (Azure CLI, service principal, or managed identity).

→ Check network connectivity to the storage endpoint.

→ Validate container name, storage account name, and access keys in the backend block.

→ Ensure the backend configuration matches across all team members.

→ Run `terraform init -reconfigure` if backend settings changed.

</details>

<details>
<summary>8. Terraform state file is locked — how do you resolve state lock issues?</summary>

→ Wait for the lock to release if another Terraform operation is running.

→ If it's a stale lock, identify who holds it and coordinate before forcing a release.

→ Use `terraform unlock [LOCK_ID]` (Azure) or the appropriate force-unlock command for your backend.

</details>

<details>
<summary>9. Terraform resources are getting recreated unexpectedly — what could be the cause?</summary>

→ Changes in `count` or `for_each` can cause resource replacement.

→ `lifecycle { create_before_destroy = true }` triggers replacement.

→ Provider version upgrades can change resource behavior.

→ Changes to tags, computed values, or drift can make Terraform think the resource doesn't match config.

</details>

<details>
<summary>10. Sensitive values are visible in Terraform state — how do you secure them?</summary>

→ Mark variables as `sensitive = true` so they are not shown in CLI output.

→ Use a remote backend with encryption at rest (e.g., Azure Storage encryption).

→ Fetch secrets from Azure Key Vault or HashiCorp Vault at runtime.

→ Avoid printing sensitive outputs in CI/CD logs.

</details>

<details>
<summary>11. Terraform modules are not working as expected — how do you debug module issues?</summary>

→ Verify module source paths are correct and accessible.

→ Check variable names, types, and default values match between caller and module.

→ Confirm output references are correctly named.

→ Run `terraform init` to re-download modules.

→ Use `terraform console` to test expressions and variable values.

</details>

<details>
<summary>12. A resource dependency is not respected — how do you handle dependency issues?</summary>

→ Use `depends_on` to explicitly declare dependencies when Terraform cannot infer them implicitly.

→ Check output references between resources to ensure proper ordering in the dependency graph.

→ Review resource creation order in `terraform plan` output.

</details>

<details>
<summary>13. Terraform variables are not being picked correctly — how do you debug variable precedence?</summary>

→ Check variable precedence order: command-line flags > tfvars files > environment variables > variable definition files > defaults.

→ Use `terraform console` to evaluate variable values.

→ Run `terraform plan -var-file` to override with a specific tfvars file.

→ Verify there are no conflicting values in multiple sources.

</details>

<details>
<summary>14. Terraform apply takes too long — how do you optimize performance?</summary>

→ Break monolithic configs into smaller modules with separate state files.

→ Use `-target` to apply only specific resources.

→ Adjust the `-parallelism` flag to control concurrent operations.

→ Avoid unnecessary provisioners and long-running inline scripts.

→ Split environments into isolated state files to reduce state size.

</details>

<details>
<summary>15. Infrastructure created by Terraform is not accessible after deployment — how do you troubleshoot?</summary>

→ Check Network Security Groups (NSGs) and firewall rules.

→ Verify public IP assignment and load balancer configuration.

→ Confirm subnet routing and DNS settings.

→ Check Terraform outputs to ensure expected endpoints and IPs were created.

→ Test connectivity from within the virtual network.

</details>

<details>
<summary>16. Terraform workspace is not switching properly — how do you fix workspace-related issues?</summary>

→ Run `terraform workspace list` to confirm available workspaces.

→ Use `terraform workspace select <name>` to switch to the desired workspace.

→ Ensure state files exist under `terraform.tfstate.d/`.

→ Check that no local `terraform.tfstate` is conflicting with workspace state.

</details>

<details>
<summary>17. Terraform provider version conflict occurs — how do you resolve provider dependency issues?</summary>

→ Align provider versions in the `required_providers` block across all modules.

→ Pin provider versions to avoid unexpected breaking changes.

→ Run `terraform init -upgrade` to update the provider lock file.

→ Verify all modules use compatible provider constraints.

</details>

<details>
<summary>18. Terraform apply fails due to API rate limits — how do you handle throttling issues?</summary>

→ Reduce parallelism using `-parallelism=1` to slow down API calls.

→ Implement retries with exponential backoff in your CI/CD pipeline.

→ Split the apply into smaller batches using `-target`.

→ Contact the cloud provider to request higher API rate limits if needed.

</details>

<details>
<summary>19. Terraform cannot authenticate to cloud provider — how do you debug authentication failures?</summary>

→ Verify service principal credentials (client ID, client secret, tenant ID, subscription ID).

→ Check that the service principal has the required RBAC roles assigned.

→ Confirm client secrets are not expired.

→ Check environment variables (`ARM_CLIENT_ID`, `ARM_CLIENT_SECRET`, etc.) or pipeline secrets.

→ Review Azure Activity Logs for authentication denial errors.

</details>

<details>
<summary>20. Terraform plan works locally but fails in CI/CD pipeline — how do you troubleshoot?</summary>

→ Compare backend configuration, provider versions, and credentials between local and CI environments.

→ Ensure secrets are injected as pipeline variables.

→ Verify the service principal has required permissions in CI.

→ Confirm the working directory and module paths match your local setup.

→ Check pipeline logs for specific authentication or network errors.

</details>

<details>
<summary>21. Resources are manually modified outside Terraform — how do you detect and fix configuration drift?</summary>

→ Run `terraform plan` to detect drift — it shows differences between real infrastructure and state.

→ Fix by running `terraform apply` to enforce the desired state from code.

→ If manual changes are intended, update the Terraform code or use `terraform import` / `terraform state` to align state.

</details>

<details>
<summary>22. Terraform destroy fails due to dependencies — how do you resolve it safely?</summary>

→ Identify dependent resources using `terraform graph` or `terraform state list`.

→ Remove dependent resources manually or use `terraform state rm` to remove them from state before destroying.

→ Use `-target` to destroy resources in the correct dependency order.

</details>

<details>
<summary>23. Remote state corruption occurs — how do you recover state safely?</summary>

→ Restore from a backup of the state file if versioning is enabled on Azure Storage.

→ If no backup exists, create a fresh state file and use `terraform import` to bring existing resources back under management.

→ Validate the recovered state with `terraform plan` before applying changes.

</details>



<details>
<summary>24. Terraform outputs are not available after deployment — how do you debug?</summary>

→ Check if output blocks are defined in the root module.

→ Run `terraform output` to list available outputs.

→ Verify outputs are not marked `sensitive = true` (which hides values in some CI tools).

→ Confirm `terraform apply` completed successfully without errors.

</details>

<details>
<summary>25. Infrastructure deployment fails due to incorrect IAM permissions — how do you troubleshoot?</summary>

→ Check the service principal's RBAC role assignments on the resource group or subscription.

→ Verify required permissions (e.g., Contributor, User Access Administrator).

→ Review Azure Activity Logs for authorization denial errors.

→ Grant missing roles and re-run `terraform apply`.

</details>

<details>
<summary>26. Terraform cannot find required modules — how do you fix module source issues?</summary>

→ Verify the `source` path in module blocks is correct.

→ Run `terraform init` to re-install modules.

→ Check the `.terraform/modules` cache for downloaded modules.

→ Confirm module registry paths or Git URLs are accessible and valid.

</details>

<details>
<summary>27. Changes are applied to wrong environment — how do you prevent such mistakes?</summary>

→ Use separate state files and backends per environment.

→ Require explicit `-var-file` selection in pipelines.

→ Add manual approval gates in CI/CD before applying to production.

→ Use clear naming conventions and tags to visually distinguish environments.

</details>

<details>
<summary>28. Terraform rollback is required after a failed deployment — how do you handle rollback strategy?</summary>

→ Revert code to the last known good Git commit or tag.

→ Re-apply using the remote state to restore the previous configuration.

→ Alternatively, restore a previous state snapshot with `terraform state push`, then `terraform apply`.

</details>

<details>
<summary>29. How do you troubleshoot a complete infrastructure deployment failure using Terraform?</summary>

→ Check `terraform plan` output for errors or unexpected changes.

→ Review cloud provider activity logs and error messages.

→ Verify credentials, quotas, and API rate limits.

→ Check dependent resources and networking configuration.

→ Fix the code, then run `terraform init`, `terraform plan`, and `terraform apply`.

→ If needed, import existing resources or clean state with `terraform state rm`.

</details>

---

## Real-Time Interview Questions

<details>
<summary>1. How is your infrastructure currently managed, and what are the existing Terraform configurations?</summary>

→ Infrastructure is managed as code in a dedicated repo with a modular structure (`modules/`, `env/dev/`, `env/prod/`).

→ State is stored in Azure Storage with locking.

→ CI/CD pipeline runs `plan` on PR, `apply` on merge, with a manual gate for production.

</details>

<details>
<summary>2. What are the key components of your infrastructure that need to be defined in Terraform?</summary>

→ Resource groups, VNets, subnets, NSGs, and route tables.

→ AKS clusters, node pools, and associated identities.

→ ACR, Key Vaults, Storage accounts (with private endpoints), and Application Gateway.

→ Monitoring (Log Analytics, App Insights), DNS zones, and RBAC assignments.

</details>

<details>
<summary>3. How do you handle state management and locking with Terraform?</summary>

→ Use a remote backend (Azure Storage or S3).

→ State locking is provided by blob leases (Azure) or DynamoDB (AWS).

<pre>
terraform {
  backend "azurerm" {
    resource_group_name  = "tfstate-rg"
    storage_account_name = "tfstatestorage"
    container_name       = "tfstate"
    key                  = "prod.terraform.tfstate"
  }
}
</pre>

→ State files are versioned; recover from prior versions if needed.

</details>

---

*Maintained for interview preparation. Answers are hidden by default — click any question to reveal.*


## Basic Level

<details>
<summary>1. What is IaC and why Terraform?</summary>

→ Keep infrastructure in version control, use remote locked state, and review every plan before apply. Example: a pull request runs fmt, validate, and plan; an approved pipeline applies the saved plan.

</details>


## Intermediate Level

<details>
<summary>1. 🔹 What is Terraform drift?</summary>

→ 🔹 In a Dockerfile, explain CMD and ENTRYPOINT.

</details>

<details>
<summary>2. ✅ What’s your approach for scanning IaC templates for misconfigurations before deployment?</summary>

→ Put common jobs in a versioned reusable workflow or template with clear inputs and outputs. Pin trusted versions and allow team-specific parameters. Example: one shared build workflow accepts the runtime and test command.

</details>

<details>
<summary>3. What happens if Terraform state is deleted in S3?</summary>

→ Stop applies, restore the state from backend versioning or backup, then run terraform plan to compare it with live resources. If no backup exists, rebuild state with terraform import and verify each address before applying. Example: restore the prior S3 object version before any new apply.

</details>



<details>
<summary>4. 1️⃣6️⃣ How do you dynamically retrieve VPC details from AWS to create an EC2 instance using IaC? (Can you write the code?)?</summary>

→ A VPC is an isolated address space; subnets divide it across availability zones and route tables control paths. Keep application and database tiers private and allow only required traffic. Example: public ALB subnets forward to private app subnets.

</details>

<details>
<summary>5. 1️⃣7️⃣ How do you manage unmanaged AWS resources in Terraform?</summary>

→ Write a matching resource block, then import the live resource into that address and run plan until it proposes no replacement. Example: terraform import aws_vpc.main vpc-1234.

</details>

<details>
<summary>6. 1️⃣8️⃣ How do you pass arguments to a VPC while using the terraform import command?</summary>

→ Write a matching resource block, then import the live resource into that address and run plan until it proposes no replacement. Example: terraform import aws_vpc.main vpc-1234.

</details>

<details>
<summary>7. 1️⃣9️⃣ What are the prerequisites before importing a VPC in Terraform?</summary>

→ Write a matching resource block, then import the live resource into that address and run plan until it proposes no replacement. Example: terraform import aws_vpc.main vpc-1234.

</details>

<details>
<summary>8. 2️⃣0️⃣ If an S3 bucket was created via Terraform but someone manually added a policy, how do you reconcile it using IaC?</summary>

→ 🔹 Containerization &amp; Kubernetes

</details>

<details>
<summary>9. 1️⃣4️⃣ What is Terraform?</summary>

→ Keep infrastructure in version control, use remote locked state, and review every plan before apply. Example: a pull request runs fmt, validate, and plan; an approved pipeline applies the saved plan.

</details>

<details>
<summary>10. 1️⃣5️⃣ How do you retrieve configuration values in Terraform?</summary>

→ Use input variables for values that differ by environment, data sources for existing resources, and outputs for values other modules need. Keep secrets in a secret manager. Example: pass region through var.aws_region.

</details>

<details>
<summary>11. 1️⃣6️⃣ Terraform vs CloudFormation — which is faster and easier?</summary>

→ Keep infrastructure in version control, use remote locked state, and review every plan before apply. Example: a pull request runs fmt, validate, and plan; an approved pipeline applies the saved plan.

</details>





<details>
<summary>12. How do you manage Terraform provider versioning?</summary>

→ Pin provider versions in required_providers and use aliases for separate accounts or regions. Pass the needed alias into a module. Example: aws.west uses us-west-2 while aws.east uses us-east-1.

</details>

<details>
<summary>13. What to do when your Terraform state file becomes too large?</summary>

→ Use a remote backend with encryption, versioning, and locking so teams share one protected state. Keep separate state keys per environment. Example: store prod.tfstate and dev.tfstate as separate objects in a versioned S3 bucket.

</details>

<details>
<summary>14. Terraform plan shows destroy + recreate for a critical DB — how to prevent downtime?</summary>

→ GitHub Actions

</details>

<details>
<summary>15. 4️⃣ How do you manage Terraform state across multiple environments safely?</summary>

→ 5️⃣ Design a highly available Kubernetes cluster across multiple AZs.

</details>



<details>
<summary>16. 3. What is the purpose of storing the Terraform state file in Amazon S3?</summary>

→ 4. Write a basic Dockerfile. 5. Explain how to build a Docker image and deploy it to Kubernetes using CI/CD (Write Dockerfile, Kubernetes Deployment manifest, and CI/CD pipeline stages). 6. Write a Terraform configuration to create an S3 bucket.

</details>

<details>
<summary>17. 11. What are terraform taint and terraform import, and when do you use them?</summary>

→ 🔹 Level 2 – Troubleshooting, Architecture &amp; Experience

</details>

<details>
<summary>18. 3. You accidentally ran terraform destroy instead of terraform apply. How would you handle this situation?</summary>

→ terraform plan previews the changes; terraform apply executes the approved plan. Review replacement and deletion actions before applying. Example: run plan in a pull request and apply the saved plan after approval.

</details>

<details>
<summary>19. 3. How do you call a Terraform module from another module or root module?</summary>

→ Put reusable resources in versioned modules with a small set of typed inputs and useful outputs. Keep environment configuration in separate root folders. Example: modules/vpc is called by env/dev and env/prod with different CIDR values.

</details>

<details>
<summary>20. 10. If two engineers run Terraform apply at the same time, what problem can occur and how do you prevent it?</summary>

→ These questions don’t test memorization. They test real DevOps experience.

</details>



<details>
<summary>21. • How do you handle secrets in Terraform?</summary>

→ 8️⃣ Monitoring &amp; Production Debugging

</details>



<details>
<summary>22. 2. What is terraform refresh and is it recommended to use?</summary>

→ A refresh updates state from live infrastructure. Prefer terraform plan, which refreshes and shows proposed changes; avoid relying on the deprecated standalone refresh workflow. Example: plan reveals a tag changed in the console.

</details>

<details>
<summary>23. 3. What is a provider alias in Terraform?</summary>

→ Pin provider versions in required_providers and use aliases for separate accounts or regions. Pass the needed alias into a module. Example: aws.west uses us-west-2 while aws.east uses us-east-1.

</details>

<details>
<summary>24. 4. What are Terraform meta-arguments?</summary>

→ Keep infrastructure in version control, use remote locked state, and review every plan before apply. Example: a pull request runs fmt, validate, and plan; an approved pipeline applies the saved plan.

</details>

<details>
<summary>25. 6. How do you make a resource no longer managed by Terraform?</summary>

→ Use a removed block or terraform state rm when you want Terraform to forget a resource without deleting it. Use destroy -target only when you intend to delete it. Example: remove a resource from state before handing it to another team.

</details>

<details>
<summary>26. 7. You want to destroy a particular resource from Terraform template. How do you do it?</summary>

→ Keep infrastructure in version control, use remote locked state, and review every plan before apply. Example: a pull request runs fmt, validate, and plan; an approved pipeline applies the saved plan.

</details>

<details>
<summary>27. 9. If you use variables in backend configuration and run terraform init, will it initialize successfully?</summary>

→ Use a remote backend with encryption, versioning, and locking so teams share one protected state. Keep separate state keys per environment. Example: store prod.tfstate and dev.tfstate as separate objects in a versioned S3 bucket.

</details>

<details>
<summary>28. 10. What is the variable precedence order in Terraform?</summary>

→ Use input variables for values that differ by environment, data sources for existing resources, and outputs for values other modules need. Keep secrets in a secret manager. Example: pass region through var.aws_region.

</details>

<details>
<summary>29. 11. Terraform is taking a very long time to create resources — how do you debug where it is lagging?</summary>

→ Keep infrastructure in version control, use remote locked state, and review every plan before apply. Example: a pull request runs fmt, validate, and plan; an approved pipeline applies the saved plan.

</details>

<details>
<summary>30. 12. What are the different Terraform log levels and how can you store Terraform logs?</summary>

→ Set TF_LOG to TRACE, DEBUG, INFO, WARN, or ERROR and TF_LOG_PATH to save output. Use TRACE only briefly because logs can expose sensitive data. Example: set TF_LOG=INFO during a provider issue.

</details>

<details>
<summary>31. 13. How do you ensure your Terraform code works consistently across all environments?</summary>

→ Keep infrastructure in version control, use remote locked state, and review every plan before apply. Example: a pull request runs fmt, validate, and plan; an approved pipeline applies the saved plan.

</details>

<details>
<summary>32. 14. What is terraform taint and is it still used today?</summary>

→ The old taint command is deprecated; use terraform apply -replace=resource.address to request replacement. Do this only after reviewing the plan. Example: terraform apply -replace=aws_instance.web.

</details>

<details>
<summary>33. 15. If you are given a directory that contains a Terraform state file, how will you know what resources were created?</summary>

→ Use a remote backend with encryption, versioning, and locking so teams share one protected state. Keep separate state keys per environment. Example: store prod.tfstate and dev.tfstate as separate objects in a versioned S3 bucket.

</details>

<details>
<summary>34. 17. Terraform created a resource, but you manually changed it. For the next apply you want the manual changes to remain. What would you modify in the template?</summary>

→ Run terraform plan to identify the live change. If it is intended, update the HCL to match; if not, apply the reviewed configuration to restore the declared value. Example: update the bucket policy in code before the next apply.

</details>

<details>
<summary>35. 18. You want a resource to be recreated every time Terraform runs. What would you do?</summary>

→ The old taint command is deprecated; use terraform apply -replace=resource.address to request replacement. Do this only after reviewing the plan. Example: terraform apply -replace=aws_instance.web.

</details>

<details>
<summary>36. 3. Suppose your Terraform state file gets corrupted or out of sync. What steps would you take to recover from that?</summary>

→ Use a remote backend with encryption, versioning, and locking so teams share one protected state. Keep separate state keys per environment. Example: store prod.tfstate and dev.tfstate as separate objects in a versioned S3 bucket.

</details>

<details>
<summary>37. 6. There’s an existing AWS VPC created manually, but now you want to manage it through Terraform. How would you import it and make sure nothing breaks?</summary>

→ Run terraform plan to identify the live change. If it is intended, update the HCL to match; if not, apply the reviewed configuration to restore the declared value. Example: update the bucket policy in code before the next apply.

</details>



<details>
<summary>38. 10. If you had to create resources across two different AWS accounts using Terraform, how would you set that up?</summary>

→ Pin provider versions in required_providers and use aliases for separate accounts or regions. Pass the needed alias into a module. Example: aws.west uses us-west-2 while aws.east uses us-east-1.

</details>

<details>
<summary>39. 12. If someone manually changed an S3 bucket policy that was originally created with Terraform, how would you deal with that kind of drift?</summary>

→ Run terraform plan to identify the live change. If it is intended, update the HCL to match; if not, apply the reviewed configuration to restore the declared value. Example: update the bucket policy in code before the next apply.

</details>

<details>
<summary>40. 4. What is Terraform and how does it work?</summary>

→ Keep infrastructure in version control, use remote locked state, and review every plan before apply. Example: a pull request runs fmt, validate, and plan; an approved pipeline applies the saved plan.

</details>

<details>
<summary>41. 5. How do you secure the Terraform state file (tf.state)?</summary>

→ 6. Explain important Terraform commands.

</details>

<details>
<summary>42. 7. What is the difference between terraform plan and terraform apply?</summary>

→ terraform plan previews the changes; terraform apply executes the approved plan. Review replacement and deletion actions before applying. Example: run plan in a pull request and apply the saved plan after approval.

</details>

<details>
<summary>43. 13. what are all the loops available in Terraform?</summary>

→ Use count for similar numbered resources and for_each when each resource needs a stable key; use dynamic blocks for repeated nested blocks. Example: for_each = var.instances creates one instance per map entry.

</details>

<details>
<summary>44. 14. I'm having a database, middle server, and presentation layer, that is web servers. So everything, I set it in Terraform. I have created everything in Terraform. I need to create all these things on daily basis. I need to give Terraform apply. And if necessary, it will create a resource. And at evening, need to destroy the things. Okay. So what's happening?</summary>

→ terraform plan previews the changes; terraform apply executes the approved plan. Review replacement and deletion actions before applying. Example: run plan in a pull request and apply the saved plan after approval.

</details>





<details>
<summary>45. 8. How do you structure Terraform repos and remote S3 state across DEV, QA, UAT, and PROD?</summary>

→ Use a remote backend with encryption, versioning, and locking so teams share one protected state. Keep separate state keys per environment. Example: store prod.tfstate and dev.tfstate as separate objects in a versioned S3 bucket.

</details>



<details>
<summary>46. 10. How do you create Kubernetes clusters using Terraform? Explain control plane and worker nodes.?</summary>

→ terraform plan previews the changes; terraform apply executes the approved plan. Review replacement and deletion actions before applying. Example: run plan in a pull request and apply the saved plan after approval.

</details>


## Advanced Level

<details>
<summary>1. 3. You’re asked to migrate a Terraform backend from S3 to GCS without breaking concurrent CI pipelines. How do you plan for state locking, parallel applies, and drift protection during migration?</summary>

→ 4. A new container image passed CI but failed readiness probes in production.

</details>

<details>
<summary>2. 2. What is the recommended folder structure for a production-grade Terraform project?</summary>

→ Put reusable resources in versioned modules with a small set of typed inputs and useful outputs. Keep environment configuration in separate root folders. Example: modules/vpc is called by env/dev and env/prod with different CIDR values.

</details>

