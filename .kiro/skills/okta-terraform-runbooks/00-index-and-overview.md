# Okta as Code with Terraform: Index and Overview

- **Owner:** <TEAM_OR_ROLE>
- **Last reviewed:** 2026-12-06 (draft, not yet reviewed)

## Purpose

Manage Okta with Terraform (`okta/okta` provider). Changes go through a GitHub pull request (PR), review, merge to `main`, then an AWS pipeline built with CloudFormation. These runbooks cover process, steps, controls and checks. The final repo layout and file contents are added later.

## Prerequisites

Read this file first. For first-time setup, follow the order in [Setup order](#setup-order). [08](08-change-process-and-rollback.md) to [10](10-rate-limits-and-troubleshooting.md) are for daily use.

## Markers used

- **TO BE FILLED LATER**: repo layout or file content the owner adds later on a work laptop.
- **VERIFY BEFORE USE**: not confirmed from an official source. Check before you rely on it.
- **Best practice (not from a fetched source)**: general good practice from the author.
- **Design choice**: a decision by the owner or author, not a vendor fact.
- **CHANGES STATE**: the step changes a real system. The approval needed is named in the step.

## Architecture (Design choice)

- Four AWS accounts: one tooling account that runs the pipeline, plus dev, prod and test target accounts. The pipeline assumes cross-account roles into the target accounts ([05](05-cloudformation-cicd-pipeline.md#cross-account-roles)).
- Three Okta orgs: dev, prod, and a separate test org (preview org) used only by regression tests.
- Dev and prod orgs each have two service apps: a read-write app (apply) and a read-only app (PR plan and drift). The test org has its own app. Each app has its own key and secret ([02](02-okta-service-app-oauth-setup.md)).
- Separate state key, IAM roles and pipeline stage per environment.
- PR checks: fmt, validate (`init -backend=false`), scan, and a read-only speculative plan against dev, for same-repo branches only. Prod plan runs after merge, before manual approval. Prod changes, including prod imports, are first visible in that prod plan, so the approver reads it ([06](06-terraform-code-standards-and-import.md) step 4).

```mermaid
flowchart LR
  E[Engineer] -->|branch + PR| GH[GitHub repo]
  GH --> PRC[PR checks: fmt, validate, scan, read-only dev plan]
  PRC -->|reviews + checks pass| M[Merge to main]
  M -->|CodeConnections| CP[CodePipeline in tooling account]
  CP --> V[fmt + validate]
  V --> S[Scan]
  S --> T[Regression tests in Okta test org]
  T --> PD[Dev plan, saved encrypted]
  PD --> AD[Dev apply of saved plan]
  AD --> PP[Prod plan, saved encrypted]
  PP --> A{Manual approval via SNS}
  A -->|approved| AP[Prod apply of saved plan]
  AD -.-> OD[(Okta dev org)]
  AP -.-> OP[(Okta prod org)]
  T -.-> OT[(Okta test org)]
  DR[Scheduled drift job, read-only app] -.-> OD
  DR -.-> OP
```

Text version:

1. Engineer opens a PR from a feature branch.
2. PR checks run and post a read-only dev plan for reviewers.
3. Reviewers approve. Any change or destroy in the plan needs explicit reviewer acknowledgement.
4. PR merges to `main`.
5. Pipeline runs: fmt/validate, scan, regression tests (test org), dev plan, dev apply, prod plan, manual approval, prod apply.
6. A scheduled drift job checks dev and prod with the read-only apps.

## Roles

| Role | Duty |
|---|---|
| Engineer | Writes Terraform and opens PRs. |
| Reviewer / CODEOWNER | Reviews code and the PR plan. Never approves own PR. |
| Prod approver | Approves the manual approval action before prod apply. |
| Okta Super Admin | Creates service apps, grants scopes, assigns admin roles, rotates keys. Only a Super Admin can grant scopes. Source: https://developer.okta.com/docs/guides/implement-oauth-for-okta-serviceapp/main/ |
| AWS platform admin | Deploys and updates the CloudFormation stacks. |
| GitHub org owner | Creates the AWS connection to GitHub. Source: https://docs.aws.amazon.com/codepipeline/latest/userguide/action-reference-CodestarConnectionSource.html |
| Security owner | Approves secrets, roles and break-glass use. |
| Break-glass owner | Runs emergency changes under [08](08-change-process-and-rollback.md). |

## Setup order

1. [01](01-prerequisites-and-accounts.md): orgs, accounts, tools.
2. [03](03-aws-foundation-state-and-secrets.md) steps 1 to 8: KMS, state bucket, CloudTrail check, empty secrets. Policies use a placeholder principal list.
3. [02](02-okta-service-app-oauth-setup.md): Okta apps; fill the empty secrets.
4. [04](04-github-repo-and-branch-protection.md): repo and branch protection.
5. [05](05-cloudformation-cicd-pipeline.md): pipeline stack and all pipeline roles.
6. [03](03-aws-foundation-state-and-secrets.md) step 9: update KMS, bucket and secret policies with the role ARNs from 05.
7. [06](06-terraform-code-standards-and-import.md): code standards and import.
8. [07](07-regression-testing-and-drift-detection.md): tests and drift.
9. [09](09-security-hardening-checklist.md): checklist before first prod apply.

Verify: each file's own Verify lines pass before you start the next file, and the [Unconfirmed items](#unconfirmed-items-verify-before-use) are checked before first prod apply.

## Files

| File | Topic |
|---|---|
| [01](01-prerequisites-and-accounts.md) | Orgs, accounts, tools, version pinning |
| [02](02-okta-service-app-oauth-setup.md) | Okta service apps, OAuth, least-privilege roles |
| [03](03-aws-foundation-state-and-secrets.md) | State bucket, KMS, locking, secrets, CloudTrail |
| [04](04-github-repo-and-branch-protection.md) | Branch protection, CODEOWNERS, PR template |
| [05](05-cloudformation-cicd-pipeline.md) | Pipeline, CodeBuild, roles, cross-account, drift job |
| [06](06-terraform-code-standards-and-import.md) | Code standards and importing existing objects |
| [07](07-regression-testing-and-drift-detection.md) | Tests and drift checks |
| [08](08-change-process-and-rollback.md) | Daily flow, break-glass, rollback, state recovery |
| [09](09-security-hardening-checklist.md) | Security checklist |
| [10](10-rate-limits-and-troubleshooting.md) | Rate limits and common fixes |

## TO BE FILLED LATER (list)

1. Repo folder structure: shared modules that hold the resources, a thin root module per environment (backend key, provider inputs, module inputs only), tests folder ([01](01-prerequisites-and-accounts.md), [05](05-cloudformation-cicd-pipeline.md), [06](06-terraform-code-standards-and-import.md), [07](07-regression-testing-and-drift-detection.md)).
2. Terraform file contents: resources, variables, backend block values ([03](03-aws-foundation-state-and-secrets.md), [06](06-terraform-code-standards-and-import.md)).
3. `buildspec` contents per CodeBuild project ([05](05-cloudformation-cicd-pipeline.md)).
4. CloudFormation template file names and parameter values ([03](03-aws-foundation-state-and-secrets.md), [05](05-cloudformation-cicd-pipeline.md)).
5. CODEOWNERS paths and team names ([04](04-github-repo-and-branch-protection.md)).
6. PR template wording ([04](04-github-repo-and-branch-protection.md)).
7. List of existing Okta objects to import, with IDs ([06](06-terraform-code-standards-and-import.md)).
8. `*.tftest.hcl` test cases ([07](07-regression-testing-and-drift-detection.md)).
9. Final scope list (from the [scope table](02-okta-service-app-oauth-setup.md#scope-table)) and custom admin role definitions per Okta resource type, for the apply and read-only apps ([02](02-okta-service-app-oauth-setup.md)).
10. Names of AWS accounts, regions, buckets, KMS aliases, secrets and Okta orgs; placeholders until then ([01](01-prerequisites-and-accounts.md), [03](03-aws-foundation-state-and-secrets.md)).
11. Approver names and SNS topic subscribers ([05](05-cloudformation-cicd-pipeline.md)).
12. Drift check schedule and alert recipients ([07](07-regression-testing-and-drift-detection.md)).
13. Break-glass account names and storage location ([08](08-change-process-and-rollback.md)).
14. `<INCIDENT_RUNBOOK>`: the leaked-credential incident runbook to use on a key leak ([02](02-okta-service-app-oauth-setup.md)).
15. How PR checks are triggered and how the PR plan is posted to the PR ([04](04-github-repo-and-branch-protection.md), [05](05-cloudformation-cicd-pipeline.md)).
16. Where non-secret Okta settings are stored for CodeBuild ([02](02-okta-service-app-oauth-setup.md)).

## Unconfirmed items (VERIFY BEFORE USE)

1. GitHub branch protection, CODEOWNERS and signed-commit exact settings (check docs.github.com).
2. Scanner: Checkov (default, user to confirm; Trivy or tfsec are alternatives). The user said "CodeScan". **Ask the user which tool.**
3. Okta scopes: names are confirmed, but the family-to-endpoint mapping is medium confidence, and adjacent scopes Terraform may need (for example `okta.groups.*` for app group assignments, `okta.policies.*` for policy mappings) must be checked in a dev org. Minimum admin role per resource type: Okta docs name none; custom least-privilege role is a design choice to check per resource.
4. (Moved to the Confirmed line below. Number kept so item numbers stay stable.)

**Confirmed (not open):** latest local `okta/okta` provider is 8.0.0 (pin `~> 8.0.0`); "Public client app admins" setting; 50% default capacity; 1-hour token; SSWS 30 days from creation or last use, refreshed on each call.

5. The minimum Terraform version that supports `use_lockfile`, and the dependency lock file docs. (`required_version >= 1.14` is a design choice based on provider CI.)
6. Buildspec `secrets-manager` syntax and how to read a secret cross-account.
7. Rate limit text and differences for preview orgs (`oktapreview.com`); the Okta rate-limit page content was not read.
8. CloudFormation resource pages for S3 buckets, KMS keys, SNS topics and IAM roles.
9. IAM actions needed by pipeline approvers.
10. Okta admin console menu paths. Confirmed: "Public client app admins" is under Settings > Account ([02](02-okta-service-app-oauth-setup.md) step 7). All other menu paths are not confirmed.
11. Key generation commands (openssl or other).
12. Exact cross-account role trust pattern.
13. Whether a read-only plan can run without writing the lock file (`-lock=false`).
14. Terraform state commands used in break-glass state fixes.
15. Import ID formats: the ten in [06](06-terraform-code-standards-and-import.md) step 2 came from the provider docs. VERIFY BEFORE USE against `<REPO_CLONE>\terraform-provider-okta\docs\resources\<name>.md` for any resource not in that list.
16. Read exposure of PR plan and drift jobs: same-repo-only PR plans, minimum state and secret access for the read-only role ([02](02-okta-service-app-oauth-setup.md), [04](04-github-repo-and-branch-protection.md), [05](05-cloudformation-cicd-pipeline.md), [07](07-regression-testing-and-drift-detection.md)).

## Rollback/undo

These are documents. Revert the commit that added or changed them.

## Security notes

- No secrets, tokens, real org names, account IDs, PHI or PII in these files. Use placeholders such as `<OKTA_ORG_NAME>` and `<SECRET: see vault>`.
- Never use an Okta API token (SSWS). OAuth is strongly recommended and SSWS tokens inherit the creating admin's privileges. Source: https://developer.okta.com/docs/guides/create-an-api-token/main/
- Cost drivers across the set: CodePipeline, CodeBuild minutes (PR checks, pipeline, drift), S3 storage (including old versions), KMS keys and requests, Secrets Manager secrets (five or more), SNS, CloudWatch Logs. Limits are named in [03](03-aws-foundation-state-and-secrets.md) and [05](05-cloudformation-cicd-pipeline.md).
