# Kiro Crew: Agents, Skills, Bots and Memory

## Purpose
One page that defines the four Kiro Crew building blocks, shows how they differ and connect, and gives an install quick start.

- Owner: IT Operations
- Last reviewed: 2026-12-06
- Source rule: a fact followed by a URL from the list below is official. Items marked **Local observation** or **UNVERIFIED** are not official.

Official pages used (verified list):
- Agents: https://kiro.dev/docs/crew/capabilities/agents.md
- Skills: https://kiro.dev/docs/crew/capabilities/skills.md
- Agent templates: https://kiro.dev/docs/crew/capabilities/agent-templates.md
- Memory: https://kiro.dev/docs/crew/features/memory.md
- Security: https://kiro.dev/docs/crew/security.md
- Install: https://kiro.dev/docs/crew.md and https://kiro.dev/docs/crew/installation.md
- Manage bots: https://kiro.dev/docs/crew/bots/manage-bots.md

## Prerequisites
- Windows, macOS or Linux machine where you can install a desktop app or Python packages (https://kiro.dev/docs/crew/installation.md).
- Permission to install software (CHANGES STATE, needs your device admin or IT approval).
- Credits: bots and scheduled jobs use credits on every model call. UNVERIFIED: no source recorded for the exact billing rules.

## Definitions

| Block | What it is | Where it lives | Source |
|---|---|---|---|
| Custom Agent | A config of model, system prompt, tools and MCP servers. Every session runs under an agent. Default agent is `kirocrew`. | Customize > Agents (https://kiro.dev/docs/crew/capabilities/agents.md). The JSON folder `~/.kiro/agents/` exists on this machine (Local observation); its official status is UNVERIFIED. | https://kiro.dev/docs/crew/capabilities/agents.md |
| Agent template | Reusable config. Each capability is Inherited, Override or Removed. | Agent Capabilities > Agent templates (https://kiro.dev/docs/crew/capabilities/agent-templates.md). UNVERIFIED: any other "Crew templates" location. | https://kiro.dev/docs/crew/capabilities/agent-templates.md |
| Skill | Markdown loaded on demand. Frontmatter fields: name, description, triggers, always (https://kiro.dev/docs/crew/capabilities/skills.md). Local SKILL.md files also use `metadata` (Local observation). | Settings > Skills > Discover (https://kiro.dev/docs/crew/capabilities/skills.md). The folder `~/.kiro/crew/skills/<name>/SKILL.md` exists on this machine (Local observation); official path UNVERIFIED. | https://kiro.dev/docs/crew/capabilities/skills.md |
| Bot | A persistent agent with its own thread, memory and workspace. It tracks goals and delegates to workers. | UNVERIFIED: where bots are listed ("Crew bots"). Permissions are set at Bot Profile card > Profile > Settings > Permissions (https://kiro.dev/docs/crew/bots/manage-bots.md). | UNVERIFIED for the definition (https://kiro.dev/docs/crew/bots.md is not in the verified list). |
| Memory | Six layers: preferences, projects, recent history, semantic, episodic, lessons. Lessons rank highest. | UNVERIFIED: the "Crew memory store" location. Named stores: `kirocrew memory create-store <name>` (https://kiro.dev/docs/crew/features/memory.md). | https://kiro.dev/docs/crew/features/memory.md |

## Differences

| | Custom Agent | Skill | Bot | Memory |
|---|---|---|---|---|
| Is a | Configuration | Instructions | Persistent worker | Stored knowledge |
| Lasts | Per session | Loaded when needed | Ongoing, owns goals | Across sessions |
| Costs credits by itself | UNVERIFIED | UNVERIFIED | UNVERIFIED: heartbeat and goal check-ins cost credits and are off by default | UNVERIFIED |
| Key detail | Approval modes (Automatic, Interactive, Trust this command, Trust this tool, Autopilot): UNVERIFIED, not in the verified list | Modes: Always-on, On-demand (default, via `skill_search`), Triggered. Triggered needs `skills.max_triggered` above 0; default is 0 (https://kiro.dev/docs/crew/capabilities/skills.md) | Permission modes: Normal, Reads, Trust (https://kiro.dev/docs/crew/bots/manage-bots.md). UNVERIFIED: that new bots start in Trust. | UNVERIFIED: that bots cannot read each other's memory |

Bot versus custom agent: the key difference is ongoing ownership. UNVERIFIED (https://kiro.dev/docs/crew/bots.md is not in the verified list).

## Interconnectivity

Agent = config. Skills attach to agents and templates. A bot adds persistent goals and its own memory on top.

```mermaid
flowchart TD
  T[Agent template] --> A[Custom agent]
  S[Skills] --> A
  S --> T
  A --> B[Bot]
  G[Goals and schedules] --> B
  M[(Bot memory + workspace)] <--> B
  B --> W[Workers / subagents]
  W --> M
  P[Policy + Profile ceiling] -. limits .-> A
  P -. limits .-> B
```

ASCII version:

```text
Template ──> Agent <── Skills
               │
               ▼
Goals ───────> Bot <──> Memory + workspace
               │
               ▼
         Conductor + workers (share bot memory and workspace)

Policy + Profile = tightest-wins ceiling over all of the above
```

- Template, agent, skill and bot links follow the definitions above. The bot-specific links are UNVERIFIED.
- Conductor and workers share the bot's memory and workspace: UNVERIFIED (https://kiro.dev/docs/crew/bots/how-bots-work.md is not in the verified list).
- Policy and Profile form a tightest-wins ceiling. Editing agent config cannot weaken it. Policy commands and Settings > Security are in https://kiro.dev/docs/crew/security.md. The paths `~/.kiro/crew/security_policy.json` and `~/.kiro/crew/profiles/` are UNVERIFIED.

## Install quick start
Sources: https://kiro.dev/docs/crew.md and https://kiro.dev/docs/crew/installation.md. Details beyond this quick start are UNVERIFIED.

1. Choose an install route: desktop app (macOS, Windows, Linux), or the wheel via pipx or a venv at `~/.kiro/crew-venv` (https://kiro.dev/docs/crew/installation.md). CHANGES STATE: installs software; needs device-owner approval.
2. Run `kirocrew setup` (https://kiro.dev/docs/crew/installation.md).
3. Run `kirocrew doctor` to check the install (https://kiro.dev/docs/crew/installation.md).
4. Run `kirocrew gateway` (https://kiro.dev/docs/crew.md).
5. Open the dashboard at http://localhost:5476 (port 5476: https://kiro.dev/docs/crew.md).

## Steps: set up each block
1. Agent: open Customize > Agents (https://kiro.dev/docs/crew/capabilities/agents.md). CHANGES STATE (new agent); approval: IT Operations. Adding a JSON file to `~/.kiro/agents/` is UNVERIFIED as an official method.
2. Skill: import from a public GitHub repo via Settings > Skills > Discover (https://kiro.dev/docs/crew/capabilities/skills.md). Import is pinned to a commit, is a snapshot not a subscription, and must be reviewed on import (same page). CHANGES STATE; approval: IT Operations. Adding `~/.kiro/crew/skills/<name>/SKILL.md` by hand is UNVERIFIED as an official method.
3. Bot: UNVERIFIED. No verified steps exist for creating a bot. To change an existing bot's permission mode, open Bot Profile card > Profile > Settings > Permissions and pick Normal, Reads or Trust (https://kiro.dev/docs/crew/bots/manage-bots.md). CHANGES STATE and can spend credits; approval: IT Operations.
4. Memory: add a top-ranked lesson with `kirocrew learn add "<text>"` (https://kiro.dev/docs/crew/features/memory.md). CHANGES STATE; approval: IT Operations.

## Use case examples

| Block | Example |
|---|---|
| Custom Agent | A read-only researcher agent that only has read and web tools, for answering vendor questions. (Idea, not a Kiro fact.) |
| Skill | A `runbook-standard-structure` skill that gives every runbook the same headings. (Local example.) |
| Bot | A bot that owns a bug backlog or build health. UNVERIFIED (https://kiro.dev/docs/crew/bots.md is not in the verified list). |
| Memory | A lesson such as "never put secrets in docs", added with `kirocrew learn add` (https://kiro.dev/docs/crew/features/memory.md). |

## Best practices
- Give each agent one job and the fewest tools it needs. (Idea, not a Kiro fact.)
- Keep skills short, one job each. Review any imported skill before use (https://kiro.dev/docs/crew/capabilities/skills.md).
- Leave bot heartbeat and goal check-ins off until you need them. UNVERIFIED: that they cost credits.
- Do not treat bot memory isolation as a filesystem boundary. UNVERIFIED (https://kiro.dev/docs/crew/bots/how-bots-work.md is not in the verified list).
- Back up memory with `kirocrew snapshot`. Create named stores with `kirocrew memory create-store <name>`. Memory config keys: `memory.persistence_enabled`, `inject_memory`, `inject_lessons`, `inject_activity` (https://kiro.dev/docs/crew/features/memory.md).
- Check limits with `kirocrew policy show`, `kirocrew policy explain`, `kirocrew policy validate` and `kirocrew security events` (https://kiro.dev/docs/crew/security.md).
- **Local observation, not official:** a subagent appeared to get its parent agent's deny rules. Keep blanket deny rules off orchestrator profiles.

## Verification
- `kirocrew doctor` reports no errors (https://kiro.dev/docs/crew/installation.md).
- Dashboard opens at http://localhost:5476 (https://kiro.dev/docs/crew.md).
- Your agent appears in Customize > Agents (https://kiro.dev/docs/crew/capabilities/agents.md).
- Your skill is found by `skill_search`. UNVERIFIED: no source for this tool name in the verified list.
- Bot: open Bot Profile card > Profile > Settings > Permissions and confirm it shows the mode you set (https://kiro.dev/docs/crew/bots/manage-bots.md).
- Memory: run `kirocrew snapshot` and confirm it finishes with no error message (https://kiro.dev/docs/crew/features/memory.md). UNVERIFIED: the exact success output.

## Rollback
- Agent or skill: remove the item you added. UNVERIFIED: no official removal steps in the verified list.
- Bot: UNVERIFIED. Export and delete behavior (`.kirobot`, what a delete keeps) is not in the verified list. Set the permission mode back with Bot Profile card > Profile > Settings > Permissions (https://kiro.dev/docs/crew/bots/manage-bots.md).
- Memory: restore from a `kirocrew snapshot` backup (https://kiro.dev/docs/crew/features/memory.md). UNVERIFIED: the restore command.
- Install: uninstall the app, or remove `~/.kiro/crew-venv`. UNVERIFIED: no official uninstall steps. CHANGES STATE; approval: device owner.

## Escalation
IT Operations.

## Risks
- Bots and scheduled jobs may spend credits on every model call. UNVERIFIED billing details. Limit: keep check-ins off, set a budget.
- Imported skills act as instructions. Limit: review on import (https://kiro.dev/docs/crew/capabilities/skills.md).
- Bot permission mode Trust is the widest of Normal, Reads, Trust (https://kiro.dev/docs/crew/bots/manage-bots.md). Limit: check the mode on each bot.
- Overly broad deny rules on a parent profile may block subagents (Local observation).

## Open questions
- UNVERIFIED: official install steps for skills.sh. No official source found.
- UNVERIFIED: whether Crew reads `~/.agents/skills`.
- UNVERIFIED: how "crewmate" relates to "bot".
- UNVERIFIED: install details beyond the quick start.
- UNVERIFIED: how to create a bot, and where bots are listed.
- UNVERIFIED: official folders `~/.kiro/agents/`, `~/.kiro/crew/skills/`, `~/.kiro/crew/security_policy.json`, `~/.kiro/crew/profiles/`.
- UNVERIFIED: uninstall steps, memory restore command, `.kirobot` export behavior.
- UNVERIFIED: credit costs per block, approval mode names, and memory isolation between bots.
