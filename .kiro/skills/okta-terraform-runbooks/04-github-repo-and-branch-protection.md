# 04 GitHub Repo and Branch Protection

- **Owner:** <GITHUB_ORG_OWNER>
- **Last reviewed:** 2026-12-06 (draft)

## Purpose

Make a reviewed merge to `main` the only path to production.

All GitHub setting names below are VERIFY BEFORE USE against docs.github.com. They were not fetched from an official source, so no menu paths are given.

## Prerequisites

- GitHub org owner access. Private repo `<GITHUB_ORG>/<REPO_NAME>`.
- Teams `<CODEOWNER_TEAM>` and `<PROD_APPROVER_TEAM>` exist.
- Repo layout: TO BE FILLED LATER.

## Steps

Each step is CHANGES STATE (GitHub settings); approval: GitHub org owner. Record the old value before each change.

1. **Protect `main`.** Require a PR before merge. Block direct pushes, including admins. VERIFY BEFORE USE.
   - Verify: a direct push to `main` is rejected.
2. **Require reviews.** At least 2 approvals: Best practice (not from a fetched source). Dismiss stale approvals on new commits. Require code owner review. VERIFY BEFORE USE.
   - Verify: a PR with 1 approval cannot merge.
3. **Add CODEOWNERS** covering Terraform code, pipeline and CloudFormation files, and CODEOWNERS itself. Paths and teams: TO BE FILLED LATER. File location and syntax: VERIFY BEFORE USE.
   - Verify: a PR that touches a covered path requests the owner team.
4. **Require signed commits** on `main`. VERIFY BEFORE USE.
   - Verify: a PR with an unsigned commit is blocked.
5. **Require PR status checks** before merge. Design choice: four checks, run by the PR check project in [05](05-cloudformation-cicd-pipeline.md#pr-checks):
   1. `terraform fmt -check`
   2. `terraform init -backend=false` then `terraform validate`
   3. Scan: Checkov (default, user to confirm; Trivy or tfsec are alternatives)
   4. Read-only speculative plan against dev, using the dev read-only Okta app (no apply rights). Plan output is posted to the PR for reviewers.
   - Check names, trigger method and how output is posted: TO BE FILLED LATER.
   - Verify: a PR with a failing check cannot merge, and the plan output appears on the PR.
6. **Block force pushes and branch deletion** on `main`. VERIFY BEFORE USE.
   - Verify: a force push to `main` is rejected.
7. **Add a PR template** with: summary, Okta objects affected, environments, link to the posted PR plan, a section to acknowledge each change or destroy in the plan, rollback plan, security impact, tests run. Wording: TO BE FILLED LATER.
   - Verify: a new PR shows the template.
8. **Require explicit acknowledgement of changes and destroys.** A reviewer must name each change or destroy in the PR plan in a review comment (for example `Ack destroy <ADDRESS>`) before approving. Design choice. Whether this can be enforced by a tool: VERIFY BEFORE USE; until then reviewers check it by hand.
   - Verify: a PR with a destroy and no acknowledgement is not approved.
9. **Limit who can change protection, CODEOWNERS and the AWS connection** to the org owner and platform team. Best practice (not from a fetched source).
   - Verify: a non-owner's change to those files needs owner review.
10. **Turn on secret scanning and push protection** if your plan includes them. Best practice (not from a fetched source); availability VERIFY BEFORE USE.
    - Verify: a fake test secret is blocked or flagged.

## Rollback/undo

Restore the recorded value for any setting. Never loosen protection to get past a failed check.

## Security notes

- Nobody approves their own PR.
- The PR plan uses the read-only Okta app, so PR code cannot change Okta even if it is malicious. PR code still runs in CodeBuild, so the PR check role has no write access anywhere ([05](05-cloudformation-cicd-pipeline.md#pr-checks)).
- Read exposure (Design choice, VERIFY BEFORE USE): PR code can still read dev state and the read-only secret. Run PR plans only for same-repo branches, not forks. Give the read-only role the minimum state and secret access. How to block fork-triggered builds: VERIFY BEFORE USE (check the CodeBuild webhook and GitHub docs).
- Require MFA for all org members. Best practice (not from a fetched source).
- Emergency changes follow the break-glass steps in [08](08-change-process-and-rollback.md#steps-emergency-break-glass) and are audited.
