# State, Backends, and Locking

State maps configuration addresses to real objects and stores attributes Terraform needs. It can contain credentials or other sensitive values even when variables and outputs are marked sensitive. Treat state and plans as secrets.

## Remote state

A backend stores state and may provide locking. Teams should use an approved remote backend with encryption, access control, backups/versioning, and locking where supported. Restrict access and separate production from lower-environment state.

Backend changes are initialized with `terraform init`. Review migration prompts carefully; do not casually use `-reconfigure` or `-migrate-state`.

## Inspect state

| Command | Purpose | Caution |
| --- | --- | --- |
| `terraform state list` | Lists tracked addresses | Read-only |
| `terraform state show ADDRESS` | Shows one tracked object | May expose secrets |
| `terraform show` | Shows current state or a saved plan | Protect captured output |
| `terraform output` | Displays root outputs | Handle sensitive values carefully |
| `terraform state pull` | Downloads raw state JSON | Highly sensitive; avoid logs/shared terminals |

Use state commands only with a backup and a clear plan. Never edit state JSON manually.

## Locks and recovery

Locking prevents concurrent state writers when the backend supports it. If a run is interrupted, confirm no Terraform process is active and inspect the backend/CI job first. `terraform force-unlock LOCK_ID` is a last resort for a verified stale lock; unlocking an active run risks state corruption.

**Important:** Locking coordinates writers; it does not prevent two different state files from managing the same cloud object. Define clear resource ownership and state boundaries.
