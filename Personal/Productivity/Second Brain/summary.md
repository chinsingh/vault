---
health: On Track
---

**Next Action:** Test the full good-morning and wrapup flows end-to-end with habits and Slack digest.

# Second Brain — Project Summary
_Last updated: 2026-05-05_

## What This Project Is

A system for managing projects in an Obsidian vault using Claude Code as the AI collaborator. The vault is the single source of truth — everything gets filed back here across work, personal, and creative projects.

## Current Status

The system is fully operational and mature. Core commands (good-morning, wrapup, file, weekly-review) are working. Habits tracking, Things3 integration, and Slack digest are all wired up. The vault itself is under active iteration as a meta-project.

## Key Context & Background

### Vault Structure
- Two project tiers: **lightweight** (single `.md` file) and **full** (folder with `summary.md`, `decisions.md`, `resources.md`, `ai-chats/`, `conversations/`)
- Projects start lightweight, graduate to full via `/upgrade`
- `Projects.md` at vault root — single index of all active projects, health, next actions, and Things3 mapping
- People pages under `People/` — wikilinked on decisions/action items
- Daily logs at `Logs/YYYY-MM-DD.md`; reviews at `Logs/Reviews/`

### Areas Hierarchy
- `areas.md` at vault root — index of all areas and sub-areas with path to each main file
- Each area/sub-area has a main file (default: `{Area}/{Area}.md`) with `## About` and `## Content Map`
- On project load: Claude reads `areas.md`, loads all ancestor main files top-down, then loads project context
- Content maps maintained by Claude; About sections written by user

### Config Architecture
- `CLAUDE.md` at vault root — session startup, project loading, two-tier system, area hierarchy, filing rules, Open Threads rules
- `.claude/commands/` — one file per slash command
- `.claude/skills/` — named skills (task-manager, tracking, command-development, skill-development, hook-development)
- `.claude/settings.local.json` — pre-approved permissions
- `~/.claude/CLAUDE.md` — global coding conventions (applies across all Claude Code sessions)

### Commands
| Command | Purpose |
|---------|---------|
| `/file` | File conversation: ai-chat, summary, decisions, daily log, Projects.md, task completion + Things3 sync |
| `/wrapup` | End-of-day: unfiled check, inbox triage, daily notes scan, Slack EOD digest, task completion triage, next action review, evening habits |
| `/good-morning` | Start of day: habits, goals, braindump, project status, Slack digest, Today list cleanup, adventure + task selection, Things3 |
| `/weekly-review` | Weekly: goals, wins/challenges, habit review, signal check, priorities, calendar look-ahead, projects audit |
| `/quarterly-review` | Quarterly: goals reflection, next quarter goals |
| `/upgrade` | Graduate lightweight project to full folder structure |
| `/sync` | Re-read project files and update summary from external changes |
| `/idea` | Fast idea capture — files to project/area/root with at most one clarifying question |
| `/log` | Append entry to today's daily log |
| `/note` | Append note between Plan and Log sections in today's daily log |

### Skills
| Skill | Purpose |
|-------|---------|
| `task-manager` | All Things3 interactions — mapping, add/move/complete, inbox triage, /next |
| `tracking` | Habit logging and review via Personal/Habits/habits.json |
| `command-development` | Guidance for creating/modifying vault slash commands |
| `skill-development` | Guidance for creating/modifying vault skills |
| `hook-development` | Guidance for Claude Code hooks |

### Slack Integration
- **good-morning** Step 7: digest of DMs, team channels, project channels since yesterday
- **wrapup** Step 2c: EOD Slack check scoped to today — DMs and key team/project channels
- **weekly-review** Step 7: signal check — community/dev channels + announcement channels (important only)

### Open Threads — People Pages
- Captured immediately mid-conversation when user says "I'll check with X", "need to ask X about Y" etc.
- Person page only — no duplication in project files
- Project context tagged inline with wikilink: `- re: [[path|ProjectName]]: {what to raise}`

### Things3 Integration
- Project UUIDs in `Things3` column of `Projects.md`
- Format: single UUID or `project_uuid::heading_uuid`
- task-manager marks old next action complete before adding new one — no task accumulation
- Task titles kept to 3-6 words; extra context goes in the `notes` field

### Filing Rules
- Filing always explicit — `/file`, `/wrapup`, `/record`, `/save`
- `resources.md` written immediately on "remember this"
- Rolling feedback loop: sessions blend into `summary.md`; archives never re-read
- "Write to the right level": shared/area-wide context goes to area main file, not project
- Step 7 of `/file`: scan for completed work, confirm, mark done in Things3, then sync new next action

### Next Action Propagation
Any next action change updates all three: `summary.md` → `Projects.md` → Things3

## Open Questions & Next Steps
- Test Slack digest in actual good-morning and wrapup runs
- Ideas queued in `ideas.md`: self-discovery command, sprint review/planning command, experiences/resume manager, content consumption filing, deep research flows
- Area About sections — still being filled out gradually
