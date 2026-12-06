# 07 Regression Testing and Drift Detection

- **Owner:** <OKTA_ENGINEERING_TEAM>
- **Last reviewed:** 2026-12-06 (draft)

## Purpose

Catch errors before apply, and find changes made outside Terraform (drift).

Sources:
- https://developer.hashicorp.com/terraform/cli/commands/test
- https://developer.hashicorp.com/terraform/cli/commands/plan

## Prerequisites

- Pipeline, test project and drift project from [05](05-cloudformation-cicd-pipeline.md).
- Test environment (Design choice): Okta test org `<OKTA_TEST_ORG_NAME>` (preview org), its own app `<APP_NAME>-test-rw` ([02](02-okta-service-app-oauth-setup.md)), its own secret `test/okta/rw-private-key` ([03](03-aws-foundation-state-and-secrets.md) step 7), and its own AWS role `test-okta-tests` in `<AWS_TEST_ACCOUNT_ID>` ([05](05-cloudformation-cicd-pipeline.md#cross-account-roles)). `terraform test` can create real infrastructure, so use dedicated test accounts.
- Dev and prod read-only apps for drift ([02](02-okta-service-app-oauth-setup.md)).
- Test files (`*.tftest.hcl`): TO BE FILLED LATER.

## Steps: regression tests

1. **Static checks** on every PR and pipeline run: `terraform fmt -check`, `terraform init -backend=false`, `terraform validate`.
   - Verify: a bad file fails the check.
2. **Write test files** named `*.tftest.hcl`. Cover: naming rules, required descriptions, policy rule order, no Super Admin assignments, group rule expressions. Test cases: TO BE FILLED LATER. Coverage list is a Best practice (not from a fetched source).
   - Verify: each test case has an assert and a clear error message.
3. **Prefer plan-only test runs** where they are enough. Runs that apply create real objects in the test org. Plan-only syntax: VERIFY BEFORE USE. All runs use the test role `test-okta-tests`, the test secret and the test app only.
   - Verify: the test log shows which runs applied, and the org URL is the test org.
4. **Run tests** with `terraform test -junit-xml=<PATH>` in the pipeline test stage. Tests run only in the Okta test org. Never in the dev or prod org. CHANGES STATE (Okta test org only); approval: the merged PR review.
   - Verify: the JUnit report is published and any failure stops the pipeline.
5. **Naming guard.** Every object a test creates starts with `<TEST_PREFIX>`. A test fails if a name lacks it. Design choice.
   - Verify: a test with a wrong name fails.
6. **Clean up.** Confirm test runs destroy what they create.
   - Verify: no objects named `<TEST_PREFIX>*` remain in the test org after a run.

## Steps: drift detection

1. **Schedule the drift project** from [05](05-cloudformation-cicd-pipeline.md) step 9 per environment. It runs `terraform plan -detailed-exitcode`. Exit codes: 0 no changes, 1 error, 2 changes present. Schedule: TO BE FILLED LATER. Schedule method: VERIFY BEFORE USE.
   - Verify: a run with no drift exits 0.
2. **Use read-only access only.** The drift project uses role `okta-cb-drift`, assumes `<ENV>-okta-readonly`, and signs in to Okta with the read-only app `<APP_NAME>-<ENV>-ro`. Lock file handling (`-lock=false`): VERIFY BEFORE USE.
   - Verify: the drift role cannot start the apply projects, and the read-only app has no write scopes.
3. **Alert on exit code 2 or 1** to `<DRIFT_ALERT_TOPIC>` subscribers. Recipients: TO BE FILLED LATER.
   - Verify: a planned test drift in dev (a small console change, then reverted) triggers an alert. CHANGES STATE (Okta dev); approval: Okta engineering lead.
4. **Triage drift.** For each item decide: (a) bring the change into code by PR, or (b) revert it by re-applying code through the normal pipeline. Find who made the outside change in the Okta system log.
   - Verify: the next drift run exits 0.
5. **Do not save drift plans** unless encrypted. Plans can hold sensitive values in cleartext.
   - Verify: drift logs hold a summary, not sensitive values.

## Rollback/undo

- Disable the drift schedule to stop it. CHANGES STATE (AWS); approval: AWS platform lead.
- A failing test blocks the pipeline. Fix the code or the test in a PR. Never remove a test to pass the pipeline.

## Security notes

- Tests never point at the dev or prod org.
- Drift never uses a read-write app.
- Read exposure (Design choice, VERIFY BEFORE USE): the read-only app and role can read state, which holds sensitive values. Give them only the state, KMS and secret access for their own environment. The drift and PR plan jobs run only on code from the protected `main` branch or same-repo PR branches, never forks ([05](05-cloudformation-cicd-pipeline.md#pr-checks)).
- The read-only app should hold `.read` scopes only ([02](02-okta-service-app-oauth-setup.md#scope-table)).
- Cost drivers: CodeBuild minutes for test and drift runs. Limit: schedule frequency and build timeouts.
- Drift runs count against Okta rate limits ([10](10-rate-limits-and-troubleshooting.md)). Run at low-traffic times.
