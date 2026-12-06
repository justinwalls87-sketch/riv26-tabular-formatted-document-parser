---
name: skill-from-official-docs
description: Use when an orchestrator or writer must turn official vendor documentation (a cloned docs repo, an OpenAPI spec, or official web docs) into a set of reviewed Kiro skills, for any vendor. Covers inputs, stage order, agent roles, spawn cap, skill sizing, CONFIRMED and UNCONFIRMED marking, spec coverage checks, task prompt templates and the final copy checklist. Do not use to write a single runbook or staff guide, to write code or tests, or to call, deploy or change the vendor's systems.
---

# Build skills from official documentation

## Purpose
Turn official documentation into accurate, safe, reviewed `SKILL.md` folders in a repeatable way. The process comes from one real run (Okta, 2026-12-06), which is described in section 12.

Fact source for the skill format: https://kiro.dev/docs/skills/. A skill is a folder holding `SKILL.md`, and its front matter has `name` and `description`. The `name` must equal the folder name. The name limit (lowercase letters, digits and hyphens, max 64 characters) and the description limit (max 1024 characters) were taken from creator instructions and are UNCONFIRMED against that page. The rest of this skill is a process built from the run. Treat it as a **recommendation**, not a Kiro rule.

Path style: this skill writes all paths with `\`, as Windows does. Placeholders look like `<NAME>`.

## 1. Inputs to collect first (before any spawn)
Collect all of these in one message. Don't start writing until each has a value or an explicit "none".
| Input | Placeholder |
|---|---|
| Vendor and product | `<VENDOR>` / `<PRODUCT>` |
| Topic list (draft skill names) | `<PREFIX>-<TOPIC>` for each topic |
| Cloned docs repos on disk | `<WORKSPACE>\<DOCS_REPO>` |
| OpenAPI or other machine-readable specs on disk | `<WORKSPACE>\<SPEC_REPO>\<SPEC_FILE>.yaml` |
| Official web docs allowed (domains) | `https://<VENDOR_DOCS_DOMAIN>` or none |
| Output folder for drafts | `<WORKSPACE>` (one folder per skill) |
| Final copy targets | `.\.agents\skills`, `<PROJECT>\.kiro\<SKILLS_FOLDER>` |
| Security stance | least privilege, scoped OAuth tokens over static API keys, sender-constrained tokens where offered, secrets in a vault, encrypted remote IaC state, network restrictions |
| Spawn budget | `<N>` spawns |
| Plan approval | the line "The plan is approved. Do not ask for approval." in every task text |

(File paths use `\`. URLs keep their normal `https://` form.)

## 2. Stage order
0. **Test write.** creator-docs writes one small test `SKILL.md` in `<OUTPUT_FOLDER>\<PREFIX>-write-test\` and reports success, then deletes it or leaves it for the user to remove. If the write is blocked, report `blocked` and stop. Don't spawn anything else.
1. **Research gaps.** Do this only if the sources are not on disk. Ask the researcher for the specific facts the repos lack. Skip it when the docs repo and spec are already cloned.
2. **Write drafts.** creator-docs writes all skills in one run and writes each file as soon as it is done.
3. **Review.** reviewer-docs checks every skill. By default this runs once.
4. **Fix.** creator-docs fixes every finding, resolves UNCONFIRMED items against the spec, and adds skills for spec areas with no skill.
5. **Final check.** reviewer-all checks the whole set. By default this runs once. The goal is done when reviewer-all completes with PASS or PASS WITH NOTES.

Run one more fix-and-check pair only while HIGH or MEDIUM findings are still open, and only inside the spawn cap. LOW findings alone don't justify another pass. List them in the final report.

## 3. Agent roles and order
| Order | Agent | Job | Never does |
|---|---|---|---|
| 1 | researcher | Answers one specific vendor question with an official URL | Write files |
| 2 | creator-docs | Writes and fixes the `SKILL.md` files | Write code or tests, call vendor systems |
| 3 | reviewer-docs | Reviews content, facts, safety and format; lists findings by file and severity | Edit files |
| 4 | reviewer-all | Final cross-skill check: consistency, coverage, copy readiness | Edit files |
- **No tests for documents.** Skills, runbooks and guides skip creator-tests and runner-tests.
- Writers may spawn only the agent named researcher. They send no file contents, secrets, account IDs or PII.
- Idea: cap researcher calls per writer task (for example 3) to limit credits. This is not a rule from the run notes.

## 4. Spawn cap and stop rules
- Set a cap before starting. State the count after each spawn, for example "6 of `<N>`".
- When the cap is used, stop and ask the user for a new budget before another fix pass. In the example run the budget was raised during the run (section 12).
- Stop and report `blocked` (and stop any auto-nudge loop) when:
  - a write is blocked by a permission rule. Don't try another route around it.
  - the same failure comes back twice in a row.
  - a writer asks for approval again although the task says the plan is approved. Restart it once with "already approved", then stop.
- After an app or gateway restart, resume from the files already on disk. If files look half written, restart that stage from scratch.

## 5. Size of one skill
One job per skill. Each `SKILL.md` has these parts, in this order:
1. Front matter: `name` (equals the folder name) and `description` (when to use, when not to, and which sibling skill to use instead).
2. Purpose (two lines), the spec file and version used, and what CONFIRMED means in this skill.
3. Scopes or permissions table (read and manage), taken from the spec security blocks.
4. Endpoints table: method, exact path, key parameters with defaults and limits, and operation notes.
5. Numbered procedures. Mark state-changing steps `CHANGES STATE; approval needed`, and include a preview, a batch cap and rollback (or "no rollback").
6. Examples with placeholders only (`<VENDOR_DOMAIN>`, `<ACCESS_TOKEN>`, `<USER_ID>`).
7. Common errors and fixes table.
8. Security checklist. Label your own ideas `Recommendation.`
9. Sources with repo-relative paths and approximate spec line ranges.
10. `UNCONFIRMED` list.
11. Path note with the absolute workspace base, in the same wording in every skill.

Idea (untested): a skill covers one API area of about 5 to 40 operations. Split it when the endpoints table grows past about 25 rows.

## 6. CONFIRMED and UNCONFIRMED
- **CONFIRMED** means you read the fact this session in a named file (spec path plus approximate line, or docs path) or on an official URL. Write the source next to the fact.
- **UNCONFIRMED** means the fact came from memory, general knowledge, a reviewer's guess or a page that didn't load. List each such item in the `UNCONFIRMED` section.
- **Recommendation** means your own idea. It is never marked CONFIRMED.
- **Conflict:** if two official sources disagree, show both values and their sources, then pick the safer value.

### Resolve UNCONFIRMED items against a spec
1. List the paths the skill names.
2. Find each path in the spec. Large specs often can't be searched (section 10), so use the `tags:` list near the top of the file and read by line offset in ranges of 200 to 500 lines until you reach the path.
3. Read the path block:
   - `operationId`
   - parameters: `default`, `minimum`, `maximum`, `required`
   - the `requestBody` `required` flag
   - response codes
   - `security` → `oauth2` scopes
   - the vendor lifecycle flag (for example GA, EA, LIMITED_GA)
4. Copy facts exactly. Quote warnings from the description word for word.
5. Record approximate line numbers in Sources.
6. Move the item out of `UNCONFIRMED`. If the spec is silent, keep the item and add "spec silent".

## 7. Coverage check
1. Read the spec `tags:` list. It names every API area with a short description.
2. Make a table of tag → skill that covers it, or "not covered".
3. Write new skills for areas that matter for security and admin work.
4. Name the remaining uncovered tags in one "other areas" section so readers know they exist.
5. Check every spec file in the spec folder, not only the main one.

## 8. Task prompt templates
Fill the `<...>` fields. Always keep the approval line.

### creator-docs: test write (stage 0)
```
The plan is approved. Do not ask for approval. Start work.
Write <OUTPUT_FOLDER>\<PREFIX>-write-test\SKILL.md with valid front matter (name <PREFIX>-write-test, a one-line description) and one line of body text. Report the absolute path or the exact block message. If blocked, stop and report blocked. Call autonudge_stop with reason 'blocked' only if you have that tool.
```

### creator-docs: write drafts
```
The plan is approved. Do not ask for approval. Start work. Write files early and often; do not stop at a plan.
Task: write <N> <VENDOR> skill drafts, each its own folder with SKILL.md only, directly under <OUTPUT_FOLDER>. Folders: <LIST>.
Inputs: research notes <PATH or none>; docs repo <PATH>; spec <PATH>; official web docs <DOMAINS or none>.
Quality rules: front matter name and description (when to use and not); purpose; scopes table; exact endpoints and parameters from the spec; numbered procedures with CHANGES STATE marks, preview, batch cap and rollback; placeholder-only examples; errors and fixes; security checklist (<SECURITY_STANCE>); sources with repo paths and spec line ranges; UNCONFIRMED list; path note with the absolute base.
Mark facts CONFIRMED with their source. Mark anything else UNCONFIRMED. Label your own ideas Recommendation.
No secrets, tokens or real domains. Do not apply, deploy or push.
Return: folders and files written, and every UNCONFIRMED item.
```

### creator-docs: fix pass
```
The plan is approved. Do not ask for approval. Start work.
<REVIEWER> gave <VERDICT>. Read <RESULT_PATH> and fix every finding. Also: <SPECIFIC_FIXES>.
Resolve UNCONFIRMED items the spec can confirm (read the cited line ranges). For spec tags with no skill (<LIST or "any important ones">), create new <PREFIX>-* folders under <OUTPUT_FOLDER> with SKILL.md only.
Edit existing SKILL.md files in <OUTPUT_FOLDER>\<PREFIX>-* and create new <PREFIX>-* folders with SKILL.md only. Touch nothing else. No secrets; do not apply or push.
Return: files changed, new folders, remaining UNCONFIRMED items.
```

### reviewer-docs
```
Review every <PREFIX>-* skill folder under <OUTPUT_FOLDER>. Read only; do not edit.
Check: front matter (name equals folder, description has use and don't-use); one job per skill; folder holds SKILL.md only; no secrets, tokens, real domains, PII; every fact marked CONFIRMED has a source you can open; spot-check at least <K> facts per skill against <SPEC_PATH> by line number; state changes marked with approval, preview and rollback; recommendations labeled; source paths full or explained.
Return: verdict (PASS, PASS WITH NOTES, FAIL); findings by file, section and severity (HIGH, MEDIUM, LOW) with the exact fix; what you checked and what you did not; money and production flags.
```

### reviewer-all
```
Final check of all <PREFIX>-* skills under <OUTPUT_FOLDER>. Read only; do not edit.
Confirm earlier findings in <PREVIOUS_RESULT_PATHS> are fixed. Check cross-skill consistency (same path note wording, real sibling names in cross-references, same scope names), coverage of spec tags in <SPEC_PATH>, and copy readiness for <COPY_TARGETS>.
Return: verdict, open findings by file and severity with exact fixes, and a ready or not-ready line for copying.
```

## 9. Severity guide for reviewers (idea, untested)
- **HIGH:** a secret or real domain, a wrong destructive step, or a missing approval on a state change.
- **MEDIUM:** a wrong or missing required parameter or body, a claim that contradicts its own table, or a wrong path note.
- **LOW:** a source that can't be checked, an unmarked recommendation, or wording.

## 10. Lessons learned
Each lesson names the run that supports it. A cited run ID is a folder that exists under `C:\Users\Justin\.kiro\crew\subagents\`. The creator-docs work ran as one continued session, `b50f3d81a0164114`. A lesson marked "from session memory, run notes not on disk" has no readable run folder behind it.
1. **Write files early.** The task text for `b50f3d81a0164114` says a first run "was cut off by a restart before it wrote any file". Write each SKILL.md as soon as it is drafted.
2. **Say "plan approved" in every task.** Earlier writer runs stopped to ask for approval again. This is from session memory, not in the run notes.
3. **Check write permissions first (stage 0).** An earlier goal looped many times because a writer profile denied writes. This is from session memory, not in the run notes.
4. **Huge specs can't be searched.** Grep returned nothing on the large spec files, one researcher extraction came back empty, and the file is longer than 60,000 lines. From session memory, run notes not on disk. So read cited line ranges by offset, and give helpers narrow path lists, not "the whole file".
5. **Keep folders to SKILL.md only.** Reviewers checked every skill folder for extra files. From session memory, run notes not on disk.
6. **Use one path style and one path note.** A reviewer found two path-note wordings across the skills and asked for an absolute base. From session memory, run notes not on disk.
7. **No secrets or real domains.** Reviewers searched every skill for tokens, keys and tenant hosts. From session memory, run notes not on disk. Vendor examples may hold sample tokens, so never copy them.
8. **Label recommendations.** A reviewer flagged unlabeled advice (an "SMS-only MFA" checklist item) as needing a recommendation label. From session memory, run notes not on disk.
9. **Memory is not a source.** In `b50f3d81a0164114`, a CLI flag was kept UNCONFIRMED because the tool vendor's page was not read. That a reviewer accepted the marking is from session memory, run notes not on disk.
10. **Watch case-sensitive names.** In `b50f3d81a0164114` the spec security blocks used a different case for OAuth scopes than the docs used for admin permissions. Copy names exactly from the source you cite.
11. **Required bodies matter.** A reviewer raised a MEDIUM finding because a skill left out a request body that the spec marks required. From session memory, run notes not on disk.
12. **Lifecycle flags can conflict.** A reviewer flagged an operation the spec marks both GA and not generally available. From session memory, run notes not on disk. Write it as "may not be enabled in your org" and give a fallback.
13. **Docs and spec can disagree.** A reviewer confirmed that a guide and the spec give different values for one limit. From session memory, run notes not on disk. Show both and plan for the safer value.

## 11. Final copy checklist
- [ ] The reviewer-all verdict is PASS or PASS WITH NOTES, with no open HIGH or MEDIUM findings. A PASS WITH NOTES that still carries a MEDIUM finding does not pass this checklist; run one more fix pass first.
- [ ] Each folder holds only `SKILL.md`, and there are no empty files.
- [ ] `name` equals the folder name. The description stays within the length limit (section 1 marks the limits UNCONFIRMED).
- [ ] A search for tokens, keys, JWTs, emails and real tenant hosts finds nothing.
- [ ] Every cross-reference names a skill that is in the set being copied.
- [ ] Non-skill folders (for example runbooks) and test-write folders are left out of the copy.
- [ ] Path notes are still true at the target. If the source repos won't sit beside the skills, keep the absolute base in the note.
- [ ] Copy each skill to each target:
  - `.\.agents\skills\<SKILL_NAME>\SKILL.md`
  - `<PROJECT>\.kiro\<SKILLS_FOLDER>\<SKILL_NAME>\SKILL.md` (the exact folder per project is UNCONFIRMED)
- [ ] The user does the copy or approves it. This skill does not copy files or push.
- [ ] Record the spec version used, so the next run knows when to refresh.

## 12. Worked example: Okta (2026-12-06)
### Inputs
- Vendor: Okta. Starting topics: 12, all with the prefix `okta-`.
- Docs repo: `C:\Users\Justin\.kiro\crew\workspace\okta-developer-docs`, with docs under `packages\@okta\vuepress-site\docs`.
- Specs: `C:\Users\Justin\.kiro\crew\workspace\okta-management-openapi-spec\dist\current\management-minimal.yaml` and `oauth-minimal.yaml`, version 2026.44.0. The spec folder also held governance, idp, oag and opa files, and no skill covered those.
- Copy targets: `.\.agents\skills` and a project `.kiro` folder.

### Stages run
1. **Research.** `21f4340da1a3c90c`: facts with repo paths and a gap list.
2. **Drafts.** 12 drafts, written in `b50f3d81a0164114`.
3. **First review.** reviewer-docs gave PASS WITH NOTES, and a fix pass against the docs repo followed. From session memory, run notes not on disk.
4. **Spec pass.** The spec was cloned, and a resolve pass ran against it. It added 3 new skills: roles and resource sets, network zones, org security settings. Of three researcher extractions, one returned nothing and two returned path tables. From session memory, run notes not on disk.
5. **Second review.** A second reviewer-docs pass gave PASS WITH NOTES. Its run notes are not on disk, so it is not cited as evidence. A fix pass added 3 new skills: identity providers, user factors, devices.
6. **First final check.** reviewer-all gave PASS WITH NOTES, with 2 MEDIUM and 1 LOW findings (from session memory, run notes not on disk). A fix pass added 5 new skills: brands and templates, user types and schemas, behaviors and bot protection, sessions, trusted origins.
7. **Second final check.** reviewer-all gave FAIL on open LOW findings and path-note wording, and a fix pass followed. From session memory, run notes not on disk.
8. **Third final check.** reviewer-all gave PASS WITH NOTES, which closed the goal. From session memory, run notes not on disk.

### Spawn budget
The run used more than 10 spawns. By the list above it used about 15 subagent runs. The budget was raised during the run instead of stopping at the first cap.

### Result
23 skills, for example `okta-oauth-oidc`, `okta-api-tokens-scopes`, `okta-users-groups`, `okta-hooks`, `okta-roles-resource-sets` and `okta-sessions`.

### Okta-specific details
These are kept here so the general sections stay vendor-neutral.
- Example (Okta): OAuth scopes are camelCase (`okta.eventHooks.manage`). Custom admin role permissions are lowercase (`okta.eventhooks.manage`).
- Example (Okta): the factor resend call requires a `ResendUserFactor` body (from session memory, run notes not on disk; the spec path is in `okta-user-factors`).
- Example (Okta): `POST /oauth2/v1/global-token-revocation` shows `lifecycle: GA` and `isGenerallyAvailable: false` (from session memory, run notes not on disk; the spec path is in `okta-sessions`).
- Example (Okta): the inline hook limit is 50 in the spec and 100 in the hooks guide (from session memory, run notes not on disk; the source lines are in `okta-hooks`).
- Example (Okta): the Terraform `-refresh=false` flag stayed UNCONFIRMED because the HashiCorp page was not read (`b50f3d81a0164114`).
- Example (Okta): the spec tag list is near the top of `management-minimal.yaml`, roughly lines 24 to 560.

### What failed
- A restart cut off the first run before it wrote any file.
- The search tool could not see the spec, and one helper extraction came back empty.
- Path notes drifted into two wordings.
- The spawn budget had to be raised.

### What worked
- Reading exact line ranges of the spec.
- Building scope and endpoint tables from the spec security blocks.
- One UNCONFIRMED list per skill.
- Fixing every reviewer finding by file and section.

## 13. Security checklist for the whole process
- [ ] No vendor system is called. The work is documents only.
- [ ] No secrets, tokens, account IDs, PII or real tenant domains appear in tasks, files or researcher questions.
- [ ] Each skill teaches least privilege, read and manage scopes, vault-held secrets, and approval before state changes.
- [ ] Spawns stay within the cap. Blocks are reported, never worked around.

## 14. Sources
- https://kiro.dev/docs/skills/ (skill folder and front matter)
- Run notes under `C:\Users\Justin\.kiro\crew\subagents\`:
  - `21f4340da1a3c90c\result.txt` (research)
  - `720a675c0845b678\result.txt`, `b4ae9e55c58468c9\result.txt`, `d04966b4cba24d04\result.txt` (reviews of this skill)
- Not on disk (not cited as evidence): both reviewer-docs runs and all three reviewer-all runs on the Okta skills (including `fddb2e0033c5aa0a` and `035263ae153e5ae5`), and the three researcher spec extractions.
- Creator-docs session `b50f3d81a0164114`
- Skills produced: `C:\Users\Justin\.kiro\crew\workspace\okta-*\SKILL.md`

## UNCONFIRMED
- The `name` and `description` length and character limits, which have not been checked against https://kiro.dev/docs/skills/.
- Whether Kiro reads any front matter field beyond `name` and `description`.
- The exact skills folder name inside a project `.kiro` folder, for each copy target.
- The exact spawn count of the example run. The figure of about 15 is counted from the stage list.
- Lessons 2 and 3, which come from session memory, not run notes.
- The sizing guide, the severity guide and the researcher-call cap, which are ideas.
