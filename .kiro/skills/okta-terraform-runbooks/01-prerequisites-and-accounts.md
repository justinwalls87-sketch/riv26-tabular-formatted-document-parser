# 01 Prerequisites and Accounts

- **Owner:** <TEAM_OR_ROLE>
- **Last reviewed:** 2026-12-06 (draft)

## Purpose

List the orgs, accounts and tools needed before any Okta Terraform work, and pin tool versions. See [00](00-index-and-overview.md) for the setup order.

## Prerequisites

- Approval from the security owner to set up the accounts below.
- A vault or password manager for admin credentials. Never store them in the repo or in chat.

## Steps

1. **Confirm the Okta orgs:** dev `<OKTA_DEV_ORG_NAME>`, prod `<OKTA_PROD_ORG_NAME>`, and test `<OKTA_TEST_ORG_NAME>`. Design choice: one org per environment, and a separate preview org used only for regression tests.
   - Verify: a named admin can sign in to each org admin console with MFA.
2. **Record the base URL for each org:** `okta.com` or `oktapreview.com`. The test org uses `oktapreview.com`. Source: provider `base_url` setting, `<REPO_CLONE>\terraform-provider-okta\docs\index.md`.
   - Verify: the value is in the environment table in the vault note, not in the repo.
3. **Confirm the AWS accounts.** Design choice: four accounts.
   - `<AWS_TOOLING_ACCOUNT_ID>`: runs CodePipeline and CodeBuild. Holds no Okta state.
   - `<AWS_DEV_ACCOUNT_ID>`: dev state, dev secrets, dev target roles.
   - `<AWS_PROD_ACCOUNT_ID>`: prod state, prod secrets, prod target roles.
   - `<AWS_TEST_ACCOUNT_ID>`: test secret and test role for `terraform test`. Tests can create real infrastructure, so use dedicated test accounts. Source: https://developer.hashicorp.com/terraform/cli/commands/test
   - The pipeline reaches dev, prod and test through cross-account roles ([05](05-cloudformation-cicd-pipeline.md#cross-account-roles)). Exact pattern: VERIFY BEFORE USE.
   - Verify: a human runs `aws sts get-caller-identity` with an approved profile in each account and sees the expected account.
4. **Confirm the GitHub org and repo:** `<GITHUB_ORG>/<REPO_NAME>`, private. Name the GitHub org owner who will create the AWS connection ([05](05-cloudformation-cicd-pipeline.md)).
   - Verify: the owner is listed in the Roles table in [00](00-index-and-overview.md).
5. **Install tools on engineer laptops:** Git, Terraform, AWS CLI, an editor. Install method: TO BE FILLED LATER.
   - Verify: `git --version`, `terraform version` and `aws --version` print versions.
6. **Pin Terraform and the provider in the repo.** Provider source is `okta/okta`. The docs example pin is `version = "~> 8.0.0"`. The old `oktadeveloper/okta` provider is unsupported. Source: `<REPO_CLONE>\terraform-provider-okta\docs\index.md`.
   - Provider: the latest local version is 8.0.0 (released Nov 23, 2026; `<REPO_CLONE>\terraform-provider-okta\okta\version\version.go` and `CHANGELOG.md`). Pin `~> 8.0.0`.
   - Terraform: provider docs say "Terraform 0.14 and later", but provider CI tests Terraform 1.14.0 (`<REPO_CLONE>\terraform-provider-okta\.github\workflows\ci.yml`). Set `required_version = ">= 1.14"`. This is a Design choice. It also fits `use_lockfile`, which needs a recent Terraform. The first Terraform version that supports `use_lockfile`: VERIFY BEFORE USE ([03](03-aws-foundation-state-and-secrets.md) step 5).
   - Commit `.terraform.lock.hcl` to the repo. Best practice (not from a fetched source). Lock file docs: VERIFY BEFORE USE.
   - File that holds the pins: TO BE FILLED LATER.
   - Verify: `terraform init -backend=false` locally and in CodeBuild selects the same provider version.
7. **Use one Terraform version everywhere.** Keep the version in one place that CodeBuild reads. Location: TO BE FILLED LATER.
   - Verify: the pipeline log prints the pinned version.
8. **Reserve the test org for tests only.** Regression tests run only in `<OKTA_TEST_ORG_NAME>`, with their own service app, secret and AWS role, and a `<TEST_PREFIX>` naming guard ([07](07-regression-testing-and-drift-detection.md)). Design choice.
   - Verify: no test config holds the dev or prod org name or base URL.

## Rollback/undo

- Accounts and orgs: do not delete. Remove access through each system owner.
- Version pins: open a revert PR ([08](08-change-process-and-rollback.md)).

## Security notes

- MFA on every admin account. No shared admin accounts. Best practice (not from a fetched source).
- Keep real org names and account IDs out of the repo, docs and chat.
- Engineers do not hold Okta keys on laptops. Local work is limited to fmt and validate.
