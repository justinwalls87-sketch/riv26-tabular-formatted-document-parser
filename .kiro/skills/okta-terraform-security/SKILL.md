---
name: okta-terraform-security
description: Use when hardening Terraform for Okta - secret handling, remote encrypted state with locking, least-privilege service app and custom admin role, network zones, CI controls and review of plans before apply. Do not use for general HCL authoring (okta-terraform-provider).
---

# Okta Terraform security

## Purpose
Keep Okta credentials, state and changes safe. DRAFT skill. It never runs Terraform commands; it tells humans or the test runner what to run.

## 1. Credentials
1. Auth with OAuth 2.0 service app + `private_key_jwt`, not an SSWS token.
2. The private key is shown once. Keep it in a secrets manager (for example HashiCorp Vault or AWS Secrets Manager). Feed it to Terraform via a sensitive input variable or environment variable (`TF_VAR_okta_private_key`). Never write it in `.tf` or `.tfvars` files, never commit it.
3. Declare the variable with `sensitive = true`.
4. Add to `.gitignore`: `*.tfstate`, `*.tfstate.*`, `*.tfvars`, `*.pem`, `.terraform/`.
5. Rotate the key on a schedule and on staff change. Host a JWKS URL for easy rotation.
6. Generate keys with your own tooling, never a public web generator.

## 2. Least privilege
1. Service app scopes: only those the config manages (`scopes` in provider block must be a subset of granted scopes).
2. Admin role: custom role with a resource set limited to managed objects. Org Administrator only for a throwaway test.
3. Separate apps and keys per org and per environment; read-only app for `plan` in CI, a write app only for `apply`. (Idea; separation of plan/apply identity is not in the repo.) This works because every Management API area has separate `.read` and `.manage` OAuth scopes (for example `okta.groups.read` / `okta.groups.manage`, `okta.policies.read` / `okta.policies.manage`). CONFIRMED in `okta-management-openapi-spec\dist\current\management-minimal.yaml`. Whether the provider's `plan` needs no `.manage` scope is UNCONFIRMED; test it.
3a. Grant `okta.roles.manage` and `okta.appGrants.manage` to the Terraform app only if the configuration manages admin roles or scope grants (see okta-roles-resource-sets).
4. Disable the **Public client app admins** org setting once role assignments are in your workflow (it auto-assigns Super Admin).
5. Restrict the service app with network zones: allow only your CI egress IPs. Network zone enforcement for OAuth service apps: UNCONFIRMED; for SSWS tokens it is confirmed.

## 3. State
1. Use a remote backend with encryption at rest and locking. Example (idea; AWS S3, pin versions):
```hcl
terraform {
  backend "s3" {
    bucket         = "<STATE_BUCKET>"
    key            = "okta/<ORG_ALIAS>/terraform.tfstate"
    region         = "<REGION>"
    encrypt        = true
    kms_key_id     = "<KMS_KEY_ARN>"
    dynamodb_table = "<LOCK_TABLE>"
  }
}
```
Locking options differ by Terraform version (S3 native locking vs DynamoDB). UNCONFIRMED; check HashiCorp's S3 backend docs.
2. State can hold sensitive values. Restrict read access to the state bucket as tightly as to the secrets. Turn on versioning, block public access, log access.
3. One state per org.
4. Never hand-edit state. Do not commit state.

## 4. Change control
1. Run `terraform plan -out=<PLAN_FILE>` in CI; a human reviews every `+`, `-`, `~`, especially policy, authenticator, network zone and admin role changes.
2. Apply only the reviewed saved plan.
3. Protect data-like resources with `lifecycle { prevent_destroy = true }` (groups, authorization servers, policies).
4. Require pull requests and code owners on the Terraform repo.
5. Do not run `apply` from laptops for production.
6. Provider and Terraform versions pinned; upgrade deliberately.

## 5. Monitoring and rollback
1. Alert on System Log events `policy.lifecycle.*`, `policy.rule.*`, `application.lifecycle.*` made by the Terraform service app only outside pipeline runs (see okta-system-log).
2. Rollback: revert the commit and apply the earlier plan after review. Policy lockouts: use break-glass admin (see okta-policies-mfa).
3. Handle 429 with saved plans and `-refresh=false` only when no one else edits the org (see okta-terraform-provider).

## 6. Common errors and fixes
| Symptom | Fix |
|---|---|
| Key appears in plan output | Mark variable `sensitive`; check outputs |
| State lock stuck | Confirm no run is active, then use the backend's documented unlock (human decision) |
| Plan wants to remove admin role | Role managed in console too; pick one owner |
| `Everyone` group reverts | Specify groups on enrollment policy |

## 7. Security checklist
- [ ] OAuth `private_key_jwt`; key in a vault only.
- [ ] `sensitive = true`; no secrets in code, state exports, logs or CI output.
- [ ] Remote encrypted state with locking and versioning; limited access.
- [ ] Custom role + resource set; minimal scopes; network zone.
- [ ] Human review of every plan; saved plan applied.
- [ ] `prevent_destroy` on important objects.
- [ ] System Log alerts for out-of-band changes.

## 8. Sources
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\terraform-design-access-security\main\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\terraform-overview\main\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\terraform-enable-org-access\main\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\create-an-api-token\main\index.md`
- `okta-management-openapi-spec\dist\current\management-minimal.yaml` (read and manage scope split)
- https://developer.hashicorp.com/terraform/language/backend (not fetched)

## UNCONFIRMED
- S3 backend locking arguments for your Terraform version.
- Whether network zones apply to OAuth service app token requests (the spec confirms zone API and SSWS restriction only; see okta-network-zones).
- Separate plan/apply identities (idea).

## Path note
All source paths in this skill are relative to `C:\Users\Justin\.kiro\crew\workspace\`. Spec paths start with `okta-management-openapi-spec\` (full base `C:\Users\Justin\.kiro\crew\workspace\okta-management-openapi-spec\`). Developer docs paths start with `okta-developer-docs\`; short paths that start with `guides\`, `concepts\`, `reference\` or `release-notes\` are under `C:\Users\Justin\.kiro\crew\workspace\okta-developer-docs\packages\@okta\vuepress-site\docs\`. If you copy this skill elsewhere, these paths only resolve on a machine that has both repos in that workspace.
