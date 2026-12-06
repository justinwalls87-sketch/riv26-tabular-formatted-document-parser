# 05 CloudFormation CI/CD Pipeline

- **Owner:** <AWS_PLATFORM_TEAM>
- **Last reviewed:** 2026-12-06 (draft)

## Purpose

Build, with CloudFormation in the tooling account `<AWS_TOOLING_ACCOUNT_ID>`:

- PR checks: fmt, validate, scan, read-only dev plan.
- The main pipeline: fmt/validate, scan, regression tests, dev plan, dev apply, prod plan, manual approval, prod apply. Plans are saved as encrypted artifacts.
- A scheduled drift project.
- All pipeline roles and the cross-account target roles. Design choice: this file owns every role. [03](03-aws-foundation-state-and-secrets.md) step 9 then adds the role ARNs to the KMS, bucket and secret policies.

Sources:
- https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-codepipeline-pipeline.html
- https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-codebuild-project.html
- https://docs.aws.amazon.com/codepipeline/latest/userguide/action-reference-CodestarConnectionSource.html
- https://docs.aws.amazon.com/codepipeline/latest/userguide/approvals-action-add.html
- https://developer.hashicorp.com/terraform/cli/commands/plan
- https://developer.hashicorp.com/terraform/cli/commands/test

## Prerequisites

- [01](01-prerequisites-and-accounts.md), [03](03-aws-foundation-state-and-secrets.md) steps 1 to 8, [02](02-okta-service-app-oauth-setup.md) and [04](04-github-repo-and-branch-protection.md) done.
- A GitHub org owner is available for step 2.
- Template and buildspec files: TO BE FILLED LATER.
- Scanner: Checkov (default, user to confirm; Trivy or tfsec are alternatives). VERIFY BEFORE USE. The user said "CodeScan". **Ask the user which tool.**

## Cross-account roles

Design choice. Exact trust pattern and conditions: VERIFY BEFORE USE.

| Role (account) | Used by | Can do |
|---|---|---|
| `okta-pipeline` (tooling) | CodePipeline | Use the connection, start CodeBuild, read/write artifacts |
| `okta-cb-validate` (tooling) | Validate and scan projects | Read source artifact, write logs. No assume-role. |
| `okta-cb-prcheck` (tooling) | PR check project | Assume `dev-okta-readonly` only |
| `okta-cb-test` (tooling) | Test project | Assume `test-okta-tests` only |
| `okta-cb-dev` (tooling) | Dev plan and apply | Assume `dev-okta-deploy` only |
| `okta-cb-prod` (tooling) | Prod plan and apply | Assume `prod-okta-deploy` only |
| `okta-cb-drift` (tooling) | Drift project | Assume `dev-okta-readonly` and `prod-okta-readonly` only |
| `<ENV>-okta-deploy` (dev, prod) | Dev or prod plan/apply | State read/write, lock file, KMS, read-write secret |
| `<ENV>-okta-readonly` (dev, prod) | PR plan (dev), drift | State read, lock file, KMS decrypt, read-only secret |
| `test-okta-tests` (test) | Regression tests | Test secret only |

1. **Tooling roles allow `sts:AssumeRole` on one named target role ARN each.** No wildcards.
   - Verify: the IAM policy simulator denies `okta-cb-dev` assuming `prod-okta-deploy`.
2. **Target roles trust only their one tooling role ARN.** Deploy each target role stack in its own account. CHANGES STATE; approval: AWS platform lead per account.
   - Verify: each target role's trust policy names one principal ARN.
3. **Feed the target role ARNs into [03](03-aws-foundation-state-and-secrets.md) step 9.**
   - Verify: the dev deploy role can read its state; the dev read-only role cannot write it.

## PR checks

Design choice. Trigger method (CodeBuild webhook or other) and how output is posted to the PR: TO BE FILLED LATER, VERIFY BEFORE USE.

1. **Create the PR check CodeBuild project** with role `okta-cb-prcheck`.
   - Verify: a new PR starts a build.
2. **Run** `terraform fmt -check`, `terraform init -backend=false`, `terraform validate`, then the scanner.
   - Verify: a bad file or a known bad sample fails the build.
3. **Run a speculative plan against dev** after assuming `dev-okta-readonly`, with the dev read-only Okta app key. Do not save the plan. Locking behavior (`-lock=false`): VERIFY BEFORE USE.
   - Read exposure (Design choice, VERIFY BEFORE USE): PR code runs this plan, so it can read dev state and use the dev read-only app. Run PR plans only for branches in the same repo, never for forks. Limit `okta-cb-prcheck` and `dev-okta-readonly` to the minimum: read dev state, the read-only secret, KMS decrypt. No access to prod state, prod secrets or the read-write secret.
   - Verify: the plan runs and no Okta object changes. A PR from a fork does not start the plan.
4. **Post the plan output to the PR** for reviewers. Post the summary and resource changes; remove any sensitive values first. Best practice (not from a fetched source).
   - Note: the PR plan covers dev only. Prod changes, including prod imports, first appear in the post-merge prod plan (stage 7), which approvers must read ([06](06-terraform-code-standards-and-import.md) step 4).
   - Verify: the PR shows the plan; changes and destroys are easy to see for acknowledgement ([04](04-github-repo-and-branch-protection.md) step 8).

## Pipeline steps

1. **Create the connection** (resource type: VERIFY BEFORE USE). CHANGES STATE (AWS); approval: AWS platform lead.
   - Verify: the connection exists with status Pending.
2. **Authorize the connection in the AWS console.** A GitHub org owner must create and authorize it. It stays Pending until authorized. Limit the GitHub app to `<REPO_NAME>` only: Best practice (not from a fetched source).
   - Verify: status is Available.
3. **Artifact bucket.** KMS-encrypted with a customer-managed key, public access blocked, versioning on, `Retain` policies, lifecycle to expire old artifacts after `<ARTIFACT_RETENTION_DAYS>`. Saved plans contain sensitive values in cleartext, so treat them as secrets.
   - Verify: SSE-KMS and the lifecycle rule show on the bucket.
4. **Pipeline role** `okta-pipeline` with `codeconnections:UseConnection` and `codestar-connections:UseConnection` on this connection ARN only.
   - Verify: the policy names one connection ARN.
5. **CodeBuild projects** (`AWS::CodeBuild::Project`) with `Artifacts.Type: CODEPIPELINE`, one role each from the table above. Encrypt with the KMS key. Set log retention on each log group (`<LOG_RETENTION_DAYS>`). Privileged mode off, unless the scanner needs it and the security owner approves. Image and compute size: TO BE FILLED LATER.
   - Verify: each project shows the KMS key, its own role, and privileged mode off.
6. **Secrets in CodeBuild.** After assuming the target role, read `OKTA_API_PRIVATE_KEY` from the target account secret at run time. Buildspec `secrets-manager` syntax and the cross-account read method: VERIFY BEFORE USE. Never echo the key or run with shell trace on.
   - Verify: build logs show no key material.
7. **SNS topic** for approvals and alerts, encrypted with a KMS key, subscribers `<PROD_APPROVER_TEAM>`. Best practice (not from a fetched source) for encryption.
   - Verify: the topic shows a KMS key and only approved subscribers.
8. **Pipeline stages** (`AWS::CodePipeline::Pipeline`, source action `CodeStarSourceConnection` on `main`):
   1. Source. Verify: a merge to `main` starts a run.
   2. Validate: `terraform fmt -check`, `terraform init -backend=false`, `terraform validate`. Verify: a bad file fails.
   3. Scan with the chosen tool. Fail on high findings. Verify: a known bad sample fails.
   4. Regression tests: `terraform test -junit-xml=<PATH>` in the Okta test org only, as `test-okta-tests` ([07](07-regression-testing-and-drift-detection.md)). CHANGES STATE (Okta test org only). Verify: the JUnit report is published.
   5. Dev plan: `terraform plan -out=tfplan` as `dev-okta-deploy`. Save `tfplan` as an encrypted artifact. Verify: the plan artifact exists.
   6. Dev apply: `terraform apply tfplan`. CHANGES STATE (Okta dev); approval: the merged PR review. Verify: apply succeeds and a fresh plan shows no changes.
   7. Prod plan: `terraform plan -out=tfplan` as `prod-okta-deploy`. Verify: the plan artifact exists and its summary goes with the approval request.
   8. Manual approval with SNS to `<PROD_APPROVER_TEAM>`. Approvers read the prod plan first. Approver IAM: allow approval only on this pipeline's approval action; exact actions VERIFY BEFORE USE. Verify: approvers get the message; a rejection stops the run.
   9. Prod apply: `terraform apply tfplan` with the plan from stage 7. CHANGES STATE (Okta prod); approval: stage 8. Verify: apply succeeds and a fresh plan shows no changes.
9. **Drift project** with role `okta-cb-drift` and the read-only Okta apps. Runs `terraform plan -detailed-exitcode` per environment on a schedule ([07](07-regression-testing-and-drift-detection.md#steps-drift-detection)). Schedule method: VERIFY BEFORE USE.
   - Verify: a manual start exits 0 when there is no drift.
10. **Deploy the stacks.** CHANGES STATE (AWS); approval: AWS platform lead.
    - Cost drivers: CodePipeline, CodeBuild minutes (PR checks, pipeline, drift), S3 artifact storage, KMS keys and requests, SNS, CloudWatch Logs.
    - Limits: artifact lifecycle, log retention, small compute, build timeouts, drift schedule frequency.
    - Verify: stack status `CREATE_COMPLETE`, and a no-op PR merge runs end to end with no Okta changes.

## Rollback/undo

- Pipeline stacks: CloudFormation rolls back a failed update. Revert the template PR to go back.
- A bad Okta change: revert PR ([08](08-change-process-and-rollback.md#steps-rollback-by-revert-pr)).
- A stale or rejected plan: let the run fail and start a new run. Never apply an old plan by hand.

## Security notes

- Prod apply only uses a plan an approver saw.
- PR code runs only with read-only roles and the read-only Okta app.
- Saved plans and state are secrets. Encrypt the artifact bucket with KMS.
- No long-lived AWS keys in GitHub. The pipeline uses IAM roles.
- Protect pipeline and template files with CODEOWNERS ([04](04-github-repo-and-branch-protection.md)).
