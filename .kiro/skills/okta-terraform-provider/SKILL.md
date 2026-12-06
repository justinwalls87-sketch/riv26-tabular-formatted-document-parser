---
name: okta-terraform-provider
description: Use when writing or reviewing Terraform HCL for the Okta provider (okta/okta), configuring provider OAuth auth, importing existing Okta objects, organizing configuration, or reducing 429 rate-limit errors in Terraform runs. Do not use for state or secret hardening alone (okta-terraform-security).
---

# Okta Terraform provider

## Purpose
Write correct, low-drift Okta Terraform. DRAFT skill. This skill never runs `plan`, `apply`, `destroy`, `import` or `state`; it tells the human or runner what to run.

## 1. Provider block (OAuth 2.0, private key)
```hcl
terraform {
  required_version = ">= 1.8.5"   # import guide lists 1.8.5+ as prerequisite
  required_providers {
    okta = {
      source  = "okta/okta"
      version = "~> 8.0"          # registry lists 8.0.0 (2026-11-24); pin and review upgrades
    }
  }
}

variable "okta_org_name" {
  type = string
}

variable "okta_base_url" {
  type    = string
  default = "okta.com"
}

variable "okta_client_id" {
  type = string
}

variable "okta_private_key" {
  type      = string
  sensitive = true
}

provider "okta" {
  org_name    = var.okta_org_name
  base_url    = var.okta_base_url
  client_id   = var.okta_client_id
  scopes      = ["okta.groups.read", "okta.groups.manage"]  # only what this config needs
  private_key = var.okta_private_key
}
```
- The arguments `org_name`, `base_url`, `client_id`, `scopes` and `private_key` are CONFIRMED in `guides\terraform-enable-org-access\main\index.md`. The `okta_group`, `okta_group_rule`, `okta_group_memberships` and `okta_user_group_memberships` resources are CONFIRMED in `guides\terraform-manage-groups\main\index.md`.
- `private_key` is a path or the key itself. The key must be PKCS#1 (`-----BEGIN RSA PRIVATE KEY-----`). Convert: `openssl rsa -in <ORIG> -out <NEW> -traditional`.
- `scopes` must be only scopes also granted to the service app. The app also needs an admin role (custom role limited to what Terraform manages; Org Administrator only for testing).
- OAuth is recommended over API tokens; not every resource supports OAuth (check per resource). 
- `max_api_capacity` pauses Terraform below a rate-limit threshold. UNCONFIRMED: valid range and semantics; read provider docs.
- Environment variable names for credentials are UNCONFIRMED; supply values via `TF_VAR_*` variables from a vault.

## 2. Key resources (names from registry listing)
`okta_app_oauth`, `okta_app_saml`, `okta_app_group_assignment(s)`, `okta_app_oauth_api_scope`, `okta_app_oauth_role_assignment`, `okta_app_signon_policy`, `okta_app_signon_policy_rule`, `okta_app_access_policy_assignment`, `okta_api_service_integration`, `okta_app_user`, `okta_group`, `okta_group_rule`, `okta_authenticator`, `okta_authenticator_method_webauthn`, `okta_policy`. Data sources: `okta_auth_server`, `okta_auth_server_claim`, `okta_auth_server_policy`, `okta_auth_server_scopes`. UNCONFIRMED: resource-side authorization server resource names and all argument lists. Read https://registry.terraform.io/providers/okta/okta/latest/docs.

## 3. Organize
1. One configuration per org (separate dirs or workspaces for dev/prod).
2. Manage each object type in Terraform or Admin Console, never both.
3. Tags/labels from variables where resources allow.
4. Remove unused resources to cut API calls.

## 4. Import existing objects (human or runner runs the commands)
1. Prefer `import {}` blocks (Terraform 1.5+), for example:
```hcl
import {
  to = okta_group.example
  id = "<GROUP_ID>"
}
```
2. Generate starter config with `terraform plan -generate-config-out=<NEW_FILE>.tf`. The file must not already exist.
3. Re-run plan until the object shows no changes. Review every `+`, `-`, `~`.
4. Groups are small and worth importing. Avoid importing users (large).
5. Policy rule and network zone IDs are not in the Admin Console URL; use the API list call.
6. Singleton objects import with ID `singleton`, `.` or `_`. Org feature settings cannot be imported.

## 5. Reduce 429 errors
1. Save the plan: `terraform plan -out=<PLAN_FILE>`; apply that saved file.
2. `-refresh=false` skips state refresh and cuts API calls. Use it only when nobody else changes the org. The Okta guide (`guides\terraform-design-rate-limits\main\index.md`) writes `-refresh-false` in one step and `refresh=false` elsewhere. UNCONFIRMED: the exact flag spelling has not been checked against HashiCorp's docs. Check https://developer.hashicorp.com/terraform/cli/commands/plan before use.
3. Use a dedicated service app with its own rate-limit share.
4. Lower parallelism (`-parallelism=<N>`) if needed. UNCONFIRMED flag; check the same HashiCorp page.

## 6. Drift traps
- Enrollment policy without a group: Okta adds Everyone; Terraform reverts. Specify groups.
- Duplicate policy priorities loop. Use unique priorities.

## 7. Common errors and fixes
| Error | Fix |
|---|---|
| `invalid_client` | Check client ID, key format (PKCS#1), key id registered |
| `invalid_scope` | Scope in provider block not granted to app |
| 403 on a resource | Admin role lacks permission or resource set |
| Resource unsupported with OAuth | Check docs; scope the exception tightly |
| Perpetual diff | See drift traps; check Terraform and Admin Console both managing it |

## 8. Security checklist
See okta-terraform-security. At minimum: private key via variable from vault, `sensitive = true`, remote encrypted state.

## 9. Sources
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\terraform-enable-org-access\main\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\terraform-design-access-security\main\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\terraform-design-rate-limits\main\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\terraform-import-existing-resources\main\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\terraform-overview\main\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\terraform-organize-configuration`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\terraform-manage-groups\main\index.md`
- `okta-management-openapi-spec\dist\current\management-minimal.yaml` (OAuth scope names for the provider `scopes` list)
- https://registry.terraform.io/providers/okta/okta/latest/docs

## UNCONFIRMED
- `-refresh=false` and `-parallelism` flag spelling (HashiCorp docs not read).
- Provider argument list beyond those shown; env var names; `max_api_capacity` semantics; import ID syntax per resource; provider version the guides target; valid `okta_base_url` values beyond `okta.com`.

## Path note
All source paths in this skill are relative to `C:\Users\Justin\.kiro\crew\workspace\`. Spec paths start with `okta-management-openapi-spec\` (full base `C:\Users\Justin\.kiro\crew\workspace\okta-management-openapi-spec\`). Developer docs paths start with `okta-developer-docs\`; short paths that start with `guides\`, `concepts\`, `reference\` or `release-notes\` are under `C:\Users\Justin\.kiro\crew\workspace\okta-developer-docs\packages\@okta\vuepress-site\docs\`. If you copy this skill elsewhere, these paths only resolve on a machine that has both repos in that workspace.
