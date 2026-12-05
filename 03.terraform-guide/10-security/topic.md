# Terraform Security

Terraform security includes the identity running it, state backend, CI/CD, provider APIs, and created infrastructure.

## Identity and secrets

- Prefer short-lived workload identity/OIDC or managed identity over long-lived client secrets.
- Grant least privilege at the narrowest useful scope; separate plan and apply identities if supported.
- Keep secrets out of `.tf` files, Git, `-var` arguments, shell history, plan output, and logs.
- Use an approved secret manager or CI secret store to provide credentials at runtime.
- `sensitive = true` affects display handling; values may still be stored in state and plans.
- Restrict state access like production credentials; use encryption and access logging where available.

## Repository protections

```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
*.plan
*.tfvars
!example.tfvars
crash.log
```

Review ignore rules against team policy. Commit `.terraform.lock.hcl`; do not ignore it. Use sanitized example variable files without secrets.

## Secure configuration habits

- Prefer private networking and restrictive ingress; avoid `0.0.0.0/0` unless justified and approved.
- Use encrypted storage, secure transport, managed identities, and centralized logging where supported.
- Require pull-request review, protected branches, least-privilege CI tokens, and secret scanning.
- Add policy-as-code or scanners to reject risky plans, such as public management ports or unencrypted storage.

**Important:** A sensitive marker is not encryption or access control. Plan artifacts, state backups, crash logs, and debug logs may reveal values. Avoid `TF_LOG` in shared production pipelines unless redaction and retention are controlled.
