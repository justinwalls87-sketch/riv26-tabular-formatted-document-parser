# Agent changelog

| Date | Agent | Change | Reason |
|---|---|---|---|
| 2026-12-05 | python-coder | Added spawn_run and spawn_status. Prompt allows only -researcher agents, max 3 calls per task, no secrets or PHI in questions, cited answers only | Coder asks the researcher itself, no hand-off |
| 2026-12-05 | powershell-coder | Same as python-coder | Same |
| 2026-12-05 | cloudformation-drafter | Same, but only aws-researcher | Same |
| 2026-12-05 | researcher-agent-kiro, writer-agent-skill, reviewer-agent-skill | Created. Researcher read+web, official Kiro docs only. Writer proposes and writes skills, spawns researcher-agent-* only, no shell or web. Reviewer read-only | Research, write and review Kiro and Kiro Crew skills |
| 2026-12-05 | runner-agent-test | Created. Reads files and runs pytest, Invoke-Pester, cfn-lint, terraform validate and fmt -check. Every shell command asks first. No file writes, no network, no install, no apply or plan. Returns PASS or FAIL with exact error text. Has autonudge_stop | Test-runner step in the loop. Orchestrator needs exact error text to send to a researcher |
| 2026-12-05 | writer-agent-test | Created. Reads files, writes test files only (pytest, Pester, cfn-lint config, .tftest.hcl). No shell, no web, no spawn. Has autonudge_stop | Test-writer step in the loop. Writes regression tests for code another agent made |
| 2026-12-05 | orchestrator-agent-tasks | New flow: researcher, writer or coder, writer-agent-test, runner-agent-test, reviewer. On test FAIL, error text goes to a researcher and the loop restarts. Stops after 2 failed loops. Spawn cap 5 to 10. May spawn runner-agent-*. Tool name fixed to @kirocrew-core/autonudge_stop | Add test loop. Bare autonudge_stop name likely did not resolve |
| 2026-12-05 | coder-agent-python, coder-agent-powershell | No longer write or run tests. Shell reduced to lint (ruff, mypy; PSScriptAnalyzer). Added @kirocrew-core/autonudge_stop and a loop-stop rule | Tests now come from writer-agent-test and runner-agent-test. Least privilege |
| 2026-12-05 | writer-agent-cf, writer-agent-terraform | Prompt note that tests come from the test agents. Added autonudge_stop and a loop-stop rule | Same |
| 2026-12-05 | writer-agent-skill | Added autonudge_stop and a loop-stop rule. Shell allow changed to deny. Removed ~/.kiro/agents and kirocrew-* from write allow list and added a deny | Its file contradicted its "no shell" description and allowed writes to the agents folder. Least privilege |
| 2026-12-05 | reviewer-agent-code, reviewer-agent-cf, reviewer-agent-terraform | Added a TEST REVIEW section: check tests test the right things. Missing tests on state-changing code is HIGH | Reviewers now review tests too |
| 2026-12-05 | researcher-agent-*, writer-agent-runbook, writer-agent-user-guide, reviewer-agent-skill | No change | Descriptions do not mention tests. Not loop agents |
| 2026-12-05 | creator-agent | Removed the "also make it a Kiro Crew Bot" step. Old step 8 is now step 7 | User no longer wants every agent mirrored as a Bot |
| 2026-12-05 | researcher-agent-* (8), reviewer-agent-* | Explicit fs_read allow on ** added first. Deny kept for .ssh, .aws, .env, credentials, .tfstate, .tfvars, kirocrew-* | Reviewers had no read allow. Researchers lacked tfstate and tfvars denies |
| 2026-12-05 | researcher-agent-aws, reviewer-agent-cf, writer-agent-cf | Added AWS skills (13, 5 and 16). Skipped skills that start with the AWS CLI or API | New AWS skills installed. CloudFormation first |
| 2026-12-05 | writer-agent-test, runner-agent-test | Added skill://C:/Users/Justin/.agents/skills/*/SKILL.md | Test agents get all installed skills |
| 2026-12-05 | assigner-agent-skill | Created. Reads agents and skills, writes one draft in the workspace. No testing or review skills to writers, no writing skills to read-only agents, except multi-permission skills | Assign new skills to the right agents |
| 2026-12-06 | researcher-agent-docs | Created. One read-only researcher for all vendors. Per-vendor list of official doc sites. CloudFormation first for AWS | Vendor split cost about the same per call and added upkeep. Vendor know-how moves to skills |
| 2026-12-06 | writer-agent-docs | Created. Writes CloudFormation, Terraform, runbooks, staff guides and skills. No shell. Writes ask first | Replaces writer-agent-cf, -terraform, -runbook, -user-guide, -skill |
| 2026-12-06 | coder-agent-scripts | Created. Python and PowerShell. No shell. Tests come from the test agents | Replaces coder-agent-python and -powershell. Shell only in runner-agent-test |
| 2026-12-06 | reviewer-agent-all | Created. Read-only. Reviews all file types and their tests in one report | Replaces reviewer-agent-code, -cf, -skill, -terraform |
| 2026-12-06 | runner-agent-test | Added lint: ruff, mypy, Invoke-ScriptAnalyzer, tflint. Added CODE ONLY rule | Writer and coder lost shell. Tests run only for code |
| 2026-12-06 | writer-agent-test | Added CODE ONLY rule | Tests run only for code |
| 2026-12-06 | orchestrator-agent-tasks | Routes to the six role agents only. New LOOP SIZE rule: tests only for code (Python, PowerShell, CloudFormation, Terraform), one review per pass at the end, runbooks, guides and skills go straight to review, research only when a fact is missing | Cut credit use on small jobs |
| 2026-12-06 | reviewer-agent-all | ONE REVIEW PER PASS rule. No missing-test findings for documents | Same |
| 2026-12-06 | creator-agent | Rule 3: one researcher for all vendors. Rule 4: names writer-agent-docs and coder-agent-scripts. Rule 5: one coder, split by role not vendor or language. New rule 9: loop size | Match the 6-agent set |
| 2026-12-06 | 15 old role agents | Moved to ~/.kiro/agents-retired only if Install-SixAgents.ps1 runs with -RetireOld. Not deleted | Replaced by the 6-agent set |
| 2026-12-06 | creator-agent, explainer-agent-okta-workflow, helper-agent-ticket, writer-agent-test | Research pointer changed to researcher-agent-docs | Vendor researchers retired |
| 2026-12-06 | assigner-agent-skill | Risky skills flagged to reviewer-agent-all | reviewer-agent-skill retired |
| 2026-12-06 | runner-agent-test | Description now lists lint tools | Match its prompt and shell rules |
| 2026-12-06 | coder-agent-scripts, writer-agent-docs, writer-agent-test | Added limited shell. Look-only commands ask first; the coder may also run its scripts. Installs, network, deletes, aws, terraform apply, git push and chaining denied | User asked that agents with write access get shell |
| 2026-12-06 | all role agents | Renamed: orchestrator, researcher, creator-code, creator-tests, runner-tests, creator-docs, assigner-skill, explainer-okta-workflow, helper-ticket, creator-agents-and-skills. All cross-references updated. The coder and writers may spawn only "researcher" | User preferred shorter names |
| 2026-12-06 | reviewer-agent-all | Split into reviewer-code (code and tests), reviewer-docs (runbooks, guides, skills) and reviewer-all (one final check per task across all files). The orchestrator runs one pass review, then reviewer-all last | User wanted separate code and docs review plus a final check |
