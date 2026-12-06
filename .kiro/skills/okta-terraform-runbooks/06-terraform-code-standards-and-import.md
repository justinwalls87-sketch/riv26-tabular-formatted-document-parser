# 06 Terraform Code Standards and Import

- **Owner:** <OKTA_ENGINEERING_TEAM>
- **Last reviewed:** 2026-12-06 (draft)

## Purpose

Set code standards for Okta Terraform and bring existing Okta objects under management with import, without changing them.

Sources:
- Provider docs: `<REPO_CLONE>\terraform-provider-okta\docs\index.md` and `<REPO_CLONE>\terraform-provider-okta\docs\resources\<name>.md`
- https://developer.hashicorp.com/terraform/cli/commands/plan

## Prerequisites

- [01](01-prerequisites-and-accounts.md) to [05](05-cloudformation-cicd-pipeline.md) done.
- Repo layout and file contents: TO BE FILLED LATER.
- A read-only export of current Okta objects and their IDs: TO BE FILLED LATER.

## Code standards

1. Provider `source = "okta/okta"`, pinned `version = "~> 8.0.0"` (latest local version is 8.0.0, released Nov 23, 2026). Set `required_version = ">= 1.14"` (Design choice: provider CI tests Terraform 1.14.0; docs say "0.14 and later"; see [01](01-prerequisites-and-accounts.md) step 6). Never use `oktadeveloper/okta`.
2. Provider block uses OAuth only. Leave settings out of code and let the provider read env vars: `OKTA_ORG_NAME`, `OKTA_BASE_URL`, `OKTA_API_CLIENT_ID`, `OKTA_API_PRIVATE_KEY_ID`, `OKTA_API_PRIVATE_KEY`, `OKTA_API_SCOPES`. Never set `api_token`.
3. Rate-limit settings set on purpose: `backoff` (default true), `min_wait_seconds` (default 30), `max_wait_seconds` (default 300), `max_retries` (default 5), `max_api_capacity` (1 to 100 percent; set it below the Okta app's capacity, which defaults to 50%, as a Design choice). See [10](10-rate-limits-and-troubleshooting.md).
4. Variables typed, with `validation` blocks and descriptions. Best practice (not from a fetched source).
5. No secrets in variables, defaults or tfvars. Mark any sensitive variable `sensitive = true`.
6. Same code for dev and prod. Shared modules hold the resources. Each environment has a thin root module that holds only the backend key, the provider inputs and the module inputs. Design choice. Exact layout: TO BE FILLED LATER (same as [00](00-index-and-overview.md) TO BE FILLED LATER item 1).
7. `prevent_destroy` lifecycle on high-impact objects (admin groups, sign-on policies, auth servers). Best practice (not from a fetched source).
8. `terraform fmt` clean; `terraform init -backend=false` and `terraform validate` pass.

## Import steps (per object type, dev first, then prod)

1. **List the objects** to import and their IDs. TO BE FILLED LATER.
   - Verify: each object has an owner and a target resource address.
2. **Write import blocks** using the import ID formats below.
   - Source: the ten commands in this list came from the provider docs (`<REPO_CLONE>\terraform-provider-okta\docs\resources\<name>.md`), read by the first researcher.
   - VERIFY BEFORE USE against `docs\resources\<name>.md` for any resource not in this list.
   - `okta_group` : `<group_id>`
   - `okta_group_rule` : `<group_rule_id>`
   - `okta_user` : `<user_id>`
   - `okta_app_oauth` : `<app_id>`
   - `okta_app_saml` : `<app_id>`
   - `okta_policy_signon` : `<policy_id>`
   - `okta_policy_rule_signon` : `<policy_id>/<rule_id>`
   - `okta_policy_password` : `<policy_id>`
   - `okta_auth_server` : `<auth_server_id>` (related: `okta_auth_server_policy`, `_policy_rule`, `_scope`, `_claim`)
   - `okta_network_zone` : `<zone_id>`
   - The docs show the CLI form, for example `terraform import okta_group.example <group_id>`. In this design, imports run only through a PR and the pipeline, never from a laptop. Design choice.
   - Verify: each block names one address and one ID.
3. **Generate config** with `terraform plan -generate-config-out=<PATH>`. This option is experimental. Run it in the PR check build (read-only dev app) and review and clean the output by hand. How the file is returned from the build: TO BE FILLED LATER.
   - Verify: the generated file has no secrets; remove any secret values.
4. **Open a PR** with import blocks and config. The PR speculative plan ([05](05-cloudformation-cicd-pipeline.md#pr-checks)) runs only against dev. A prod import is therefore **not** visible in any PR plan. It first shows in the post-merge prod plan. Before approving prod, the approver must read that prod plan by hand and confirm it shows imports only, with 0 to add, 0 to change, 0 to destroy. Any change or destroy needs explicit reviewer acknowledgement ([04](04-github-repo-and-branch-protection.md) step 8), and for imports it normally means stop and fix the config. If the prod plan shows a change or destroy, reject the approval.
   - Verify: for dev, the posted plan summary shows imports only. For prod, the manual approval record states that the prod plan was read and shows imports only.
5. **Merge and let the pipeline apply** the import. CHANGES STATE (Terraform state); approval: normal PR review plus prod approval after the manual prod plan review in step 4.
   - Verify: a fresh plan shows no changes.
6. **Remove the import blocks** in a follow-up PR once applied. Best practice (not from a fetched source).
   - Verify: the plan still shows no changes.

## Special cases

- **Built-in zones:** `DefaultExemptIpZone` and `BlockedIpZone` cannot be created. Import them. Source: `<REPO_CLONE>\terraform-provider-okta\okta\services\idaas\resource_okta_network_zone.go` lines 133-140.
- **Default profile enrollment rule (provider 8.0.0):** the 8.0.0 changelog says `okta_policy_rule_profile_enrollment` should be brought under management with import. It also says `terraform destroy` now deletes that rule in Okta. To stop managing the default rule, use `terraform state rm` (break-glass state command, [08](08-change-process-and-rollback.md#steps-break-glass-state-commands)), never destroy. Source: `<REPO_CLONE>\terraform-provider-okta\CHANGELOG.md`, 8.0.0 entry.
- **Import IDs not listed above:** the formats are in `<REPO_CLONE>\terraform-provider-okta\docs\resources\<name>.md`. Read the page for each resource before writing the block. Not confirmed here: VERIFY BEFORE USE.
- **Group rules:** if the API sets a group rule to `INVALID`, the provider deletes and recreates it. `status` defaults to `ACTIVE`. Review plans for recreates.
- **Group membership drift:** `okta_group_memberships` tracks only the listed user IDs unless `track_all_users` is set. `okta_user_group_memberships` does not override memberships made by group rules. Pick one way to manage each group and do not mix with group rules. Best practice (not from a fetched source).
- **Secrets in state:** `okta_app_oauth` `client_secret` is stored in state in plain text (`<REPO_CLONE>\terraform-provider-okta\examples\resources\okta_app_oauth\README.md`). Keep state encrypted and access-limited ([03](03-aws-foundation-state-and-secrets.md)).
- **Users:** managing users with Terraform puts user data (PII) in state. Prefer managing users through the identity source. Best practice (not from a fetched source).

## Rollback/undo

- Wrong import before apply: remove the import block in the PR, or revert it.
- Wrong import after apply: the object must be removed from state with a state command. That is a break-glass action; follow [08](08-change-process-and-rollback.md#steps-break-glass-state-commands) (method VERIFY BEFORE USE; approval: Okta engineering lead and security owner).
- Never delete the real Okta object to fix an import mistake.

## Security notes

- Imports must not change live objects. A plan with changes or destroys during import is a stop.
- Generated config can contain sensitive values. Review every line.
