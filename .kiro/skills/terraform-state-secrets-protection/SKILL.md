---
name: terraform-state-secrets-protection
description: Use to review how Terraform state and variables handle secrets. Do not use for CloudFormation.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. Check state is in a remote backend with encryption, locking, and limited access.
2. Check state files and `.tfvars` with secrets are not in git. Look at `.gitignore`.
3. Check secret variables use `sensitive = true` and come from a vault or env variable.
4. Remember: state can still hold secret values. Limit who can read it.
5. Check for hardcoded keys in `.tf` files.
6. Output: finding, risk, fix. Cite HashiCorp docs for claims.
