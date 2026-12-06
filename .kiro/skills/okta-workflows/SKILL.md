---
name: okta-workflows
description: Use when planning, delegating, securing or reviewing Okta Workflows automation, connecting Workflows to Okta event hooks or inline hooks, or setting admin permissions for Workflows. Do not use for custom hook endpoints (okta-hooks) or for build-level flow design details; those are UNCONFIRMED here.
---

# Okta Workflows (governance and integration)

## Purpose
Safe use of Okta Workflows as a no-code automation platform. DRAFT skill with a small confirmed core. The research pass could not read help.okta.com Workflows pages (empty), so connector, limits, tables and execution details are UNCONFIRMED. Do not invent them; verify at https://help.okta.com first.

## 1. Confirmed facts (repo)
- Workflows is a no-code automation platform. Event hooks and inline hooks can extend it (concept docs `event-hooks`, `inline-hooks`).
- Admin permissions: `okta.workflows.read` (view delegated flows) and `okta.workflows.invoke` (view and run delegated flows). Source: `okta-developer-docs\packages\@okta\vuepress-site\docs\concepts\role-assignment\index.md`.
- Some features, including Workflows, are not pushed from parent to child orgs. Source: `okta-developer-docs\packages\@okta\vuepress-site\docs\concepts\org-creator\index.md`.
- Repo also has guide `submit-wfactions-app` (Workflows actions for OIN; not read in detail).
- The Management API spec lists a standard admin role type `WORKFLOWS_ADMIN` that can be assigned to users, groups and clients (`/api/v1/groups/{groupId}/roles`). CONFIRMED in `okta-management-openapi-spec\dist\current\management-minimal.yaml`. See okta-roles-resource-sets.
- The spec's Org Creator note says Workflows features aren't propagated to child orgs. CONFIRMED.
- I did not find a Workflows flow or connector API in the parts of the Management API spec I read. I did not read the whole spec, so this is UNCONFIRMED.

## 2. Procedure: delegate flow access
1. Decide who needs to view versus run flows.
2. Create a custom admin role with only `okta.workflows.read` or `okta.workflows.invoke`, and assign it to a group with a resource set if available (UNCONFIRMED).
3. Do not give Super Admin to flow authors.
4. Review assignments quarterly.

## 3. Procedure: trigger a flow from Okta events (UNCONFIRMED mechanism)
1. Prefer an Okta-provided Workflows event trigger in the Workflows console for System Log events. Menu paths UNCONFIRMED.
2. Alternative: an event hook that calls an HTTPS endpoint you control (see okta-hooks). Authenticate it.
3. Design flows to be idempotent; events can repeat.

## 4. Design guidance (ideas, not Okta facts)
1. One flow, one job. Name flows by purpose.
2. Handle errors; send failures to a channel.
3. Never store secrets in flow fields or tables. Use the connection's credential store.
4. Use least-privilege connections: the Okta connection should use a scoped OAuth app, not Super Admin. (Whether the Workflows Okta connector supports a custom app: UNCONFIRMED.)
5. Test with a non-production org first.
6. Export and version flows if the platform supports it (UNCONFIRMED).

## 5. Common errors and fixes
| Symptom | Fix |
|---|---|
| Flow not visible to a user | Missing `okta.workflows.read` |
| Cannot run flow | Needs `okta.workflows.invoke` |
| Flow missing in child org | Workflows is not pushed from parent orgs |
| Duplicate runs | Dedupe on event ID |

## 6. Security checklist
- [ ] Only needed people have invoke permission.
- [ ] Connections use least privilege; credentials never in flow bodies.
- [ ] Outbound HTTP steps go only to approved HTTPS hosts.
- [ ] Flow changes are reviewed; run history watched for failures.
- [ ] No PII in flow logs where avoidable.

## 7. Sources
- `okta-developer-docs\packages\@okta\vuepress-site\docs\concepts\role-assignment\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\concepts\org-creator\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\concepts\event-hooks\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\concepts\inline-hooks\index.md`
- `okta-management-openapi-spec\dist\current\management-minimal.yaml` (`WORKFLOWS_ADMIN` role type; OrgCreator note that Workflows features aren't propagated to child orgs)
- https://help.okta.com (Workflows section; not fetched)

## UNCONFIRMED
- Connectors, flow limits, tables, execution quotas, Workflows API, Admin Console paths, connection credential options, flow export and version control.

## Path note
All source paths in this skill are relative to `C:\Users\Justin\.kiro\crew\workspace\`. Spec paths start with `okta-management-openapi-spec\` (full base `C:\Users\Justin\.kiro\crew\workspace\okta-management-openapi-spec\`). Developer docs paths start with `okta-developer-docs\`; short paths that start with `guides\`, `concepts\`, `reference\` or `release-notes\` are under `C:\Users\Justin\.kiro\crew\workspace\okta-developer-docs\packages\@okta\vuepress-site\docs\`. If you copy this skill elsewhere, these paths only resolve on a machine that has both repos in that workspace.
