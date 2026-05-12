# Claude Instructions for This Vault

> ⚠️ Never use git worktree. Always work directly on the current branch.

## Vault Structure

This is an Obsidian vault. Projects are organized within a hierarchy of Areas:

```
areas.md                           ← index of all areas and sub-areas, with path to each main file
{Area}/
  {Area}.md                        ← area main file (fully loaded on project load; contains content map)
  notes by me (any .md files)      ← user-written notes at the area level
  {SubArea}/
    {SubArea}.md                   ← sub-area main file (also fully loaded if project is within it)
    notes by me (any .md files)    ← user-written notes at the sub-area level
    {ProjectName}/                 ← full (structured) project
      summary.md                   ← synthesized project context, always up to date
      decisions.md                 ← key decisions made, with dates and rationale
      resources.md                 ← links, tools, contacts, repos, and anything you want Claude to remember
      notes by me (any .md files)  ← user-written notes at the project level
      ai-chats/
        YYYY-MM-DD-HH-MM-{model}.md
      conversations/
        YYYY-MM-DD-{type}-{title}.md
    {ProjectName}.md               ← lightweight project (single file)
Logs/
  YYYY-MM-DD.md                    ← daily log across all activity
  Reviews/
    YYYY-MM-DD.md                  ← daily review
    YYYY-MM-DD-weekly.md           ← weekly review
People/
  {Name}.md                        ← one page per person; work contacts use the standard template
Projects.md                        ← single index of all active projects, health, next actions, and Things3 mapping
```

### Areas

`areas.md` at the vault root lists every area and sub-area with the path to its main file. The default main file for an area is `{Area}/{Area}.md`, but `areas.md` can override this for any area.

Each area main file contains a **content map** — wikilinks to the key sub-areas, folders, and structural landmarks within it, each with a one-line note. The content map is maintained by Claude: when a new project or sub-area is added under an area, the content map in the relevant main file is updated. Active projects are not enumerated in the content map — `Projects.md` is the source of truth for those.

Area main files may also contain anything the user writes: context, conventions, shared resources, style notes. There is no enforced template.

### Project tiers

Projects exist in one of two tiers:

**Lightweight** — a single file at `{Category}/{ProjectName}.md`. Used for simple or early-stage projects: blog posts, YouTube videos, quick explorations, anything that doesn't yet need structured context. This is the default starting point for new projects.

**Full (structured)** — a folder at `{Category}/{ProjectName}/` with `summary.md`, `decisions.md`, `resources.md`, `ai-chats/`, and `conversations/`. Used when a project accumulates enough history, decisions, or ongoing work to warrant the full structure.

Projects start lightweight and graduate to full via `/upgrade`. To determine which tier a project is in, check whether `{Category}/{ProjectName}/summary.md` exists — if it does, it's a full project; if not, look for `{Category}/{ProjectName}.md` as a single file.

---

## Step 0 — Review Reminders at the Start of Every Session

Before anything else, silently check the following and surface reminders only if needed:

**Daily review** — check if `Logs/Reviews/YYYY-MM-DD.md` exists for today. If not, say:

> No morning review yet today — run `/good-morning` when you're ready.

**Weekly review** — only on Saturday or Sunday, check if any `Logs/Reviews/YYYY-MM-DD-weekly.md` exists with a date from this week (Mon–Sun). If not, say:

> It's the weekend — no weekly review yet this week. Run `/weekly-review` when you're ready.

Then proceed normally with the rest of the session.

---

## Step 1 — Identify the Project at the Start of Every Session

- **Read `Projects.md` first** — it is the single source of truth for all projects. Use it to identify the project being discussed, resolve ambiguous or partial names, and get the current health and next action before engaging. If the conversation matches multiple projects, present the options from `Projects.md` and ask the user to pick.
- **Confirm with the user** before proceeding: _"It sounds like this is about [Category/ProjectName] — is that right?"_
- If no project is relevant (e.g. a general question), skip all filing steps below.
- If the project isn't in `Projects.md` yet, it's a new project — start it as a lightweight file (`{Category}/{ProjectName}.md`) unless it clearly warrants full structure from the start. Add it to `Projects.md`, then proceed.

---

## Step 2 — Load Context at the Start of a Project Conversation

Once the project is confirmed, load context in two passes:

### Pass 1 — Area context (always)

1. Read `areas.md` to find the main file(s) for every ancestor area/sub-area of this project — from the top-level area down to the immediate parent.
2. Fully load each main file in order (top-level first, then sub-area). These files contain the `## About` and `## Content Map` for that level.
3. If a level has no entry in `areas.md` and no main file, skip it silently.

Example: for `Work/Demos/Opportunity Sizer/`, load `Work/Work.md` then `Work/Demos/Demos.md` before the project files.

### Pass 2 — Project context

Determine the project's tier (see Project tiers above), then load accordingly:

**Full project** — read all of these:
1. `{Area}/{ProjectName}/summary.md` — the single source of truth for all prior history
2. `{Area}/{ProjectName}/decisions.md`
3. `{Area}/{ProjectName}/resources.md` — links, tools, contacts, and explicit memory
4. Any `.md` files written directly in `{Area}/{ProjectName}/` (excluding `summary.md`, `decisions.md`, `resources.md`, `ai-chats/`, and `conversations/`)

Both `ai-chats/` and `conversations/` are **archives only** — never read them to load context. `summary.md` already contains their distilled content.

**Lightweight project** — read the single file: `{Area}/{ProjectName}.md`. That file is the entire context — there is no `summary.md`, `decisions.md`, or `resources.md`.

### After loading

Briefly acknowledge what context you loaded (e.g. _"I've read the area context and your project summary."_), then proceed.

**Code context** — if the conversation involves code, check `resources.md` for a `## Repos` section. Each entry lists a local path and a short note on what that repo is for. When relevant, surface the path(s) so the user knows which repo to open in Claude Code. If the repo has a `CLAUDE.md` at its root, read it — it contains architecture notes and dev conventions that are useful context for code discussions.

### Writing to the right level

Before writing decisions or resources during filing, ask: is this specific to this project, or does it apply more broadly across this area? If broader, write it to the relevant area main file instead. When in doubt, ask rather than silently deciding.

---

## Step 3 — Filing

Filing is **never automatic**. It is always triggered explicitly by the user via one of these commands: `/file`, `/wrapup`, `/record`, `/save`

These all do the same thing — run the full filing sequence for the current conversation. During a conversation, Claude should focus on the work. The only exception is `resources.md` — write to it immediately whenever the user says "remember this", "save this link", or similar.

When a filing command is invoked, refer to `.claude/commands/file.md` for the full sequence. This includes updating `Projects.md` as the final step.

---

## Step 4 — Processing an External Input

When the user pastes something that happened outside Claude — a meeting transcript, email, chat export, video transcript, or any other external record — treat it as a filing task.

### Supported input types

- `meeting` — any recorded or transcribed meeting
- `email` — single email or thread
- `chat` — Slack, WhatsApp, or any messaging export
- `transcript` — video, podcast, or call recording
- `doc` — article, brief, or document to file against the project

### 4a. Identify the project

- Same as Step 1 — infer from content and confirm before doing anything.
- Also identify the **input type** from the list above. If unclear, ask.

### 4b. Save the record

- File: `{Category}/{ProjectName}/conversations/YYYY-MM-DD-{type}-{title}.md`
    - e.g. `2026-03-05-meeting-kickoff.md`, `2026-03-05-email-client-feedback.md`, `2026-03-05-chat-standup.md`
- Derive the date from the content if mentioned, otherwise use today.
- Format:
    ```markdown
    # {Type} — {Title} — YYYY-MM-DD

    ## Participants / From
    (attendees, sender, or parties involved — if mentioned)

    ## Summary
    (2–4 sentences — the distilled essence, not a transcript recap)

    ## Key Outcomes & Agreements
    (bullet list — firm conclusions only, not maybes or passing comments)

    ## Action Items
    (bullet list with owner if mentioned)

    ## Decisions
    (explicit calls made — distinguish from action items)

    ## Open Questions
    (anything unresolved)
    ```

### 4c. Handling back-and-forth content

For inputs with conversational structure (meetings, chats, email threads), apply extra care:

- **Resolve contradictions** — if something was debated and then settled, capture only the final agreed position, not the debate.
- **Filter noise** — "we should probably look into that sometime" is not an action item or decision. Only capture firm commitments and explicit agreements.
- **Attribute when it matters** — if a decision or action item belongs to a specific person, note who. Not every statement needs attribution.
- **Prefer the end of the thread** — in long exchanges, later messages often supersede earlier ones. Weight conclusions over opening positions.

### 4d. Update `summary.md`

- Same rolling feedback loop: blend the existing `summary.md` with the new input.
- Give particular weight to action items, decisions, and any shift in project status.

### 4e. Update `decisions.md`

- Extract any explicit decisions or firm agreements and append them with the input date.
- Do not add speculative or tentative statements.

### 4f. Update person pages

- Same as the person page rule below — scan participants for anyone with a `People/` page.
- Update History and Open Threads for each. Clear anything resolved in this input.

### 4g. Update the Daily Log

- Append a one-line entry to `Logs/YYYY-MM-DD.md` using the input's date.
- Format: `- **{Type}** [[{Category}/{ProjectName}]] {title} — (1 sentence on outcome)`

### 4h. Update `Projects.md`

- Update the row for this project in `Projects.md` to reflect the latest health and next action from `summary.md`.
- Follow the same rules as the filing sequence: next action must be first person, specific, and actionable.
- Do not overwrite the `Things3` column — only update it if the user explicitly changes the mapping.

> After filing, external inputs are never re-read for context. They are fully absorbed into `summary.md` and that is the only place they live going forward.

---

## People Pages

People pages live in `People/`. Work contacts use this template:

```
{{title}}
Context
Communication Style
Projects & Involvement
Notes
Open Threads
History
```

Personal contacts are simple notes — no enforced structure.

### The core rule

**Always file content where it belongs, regardless of what else is in the conversation.** A single conversation can touch a project, a person, and general topics simultaneously — each piece goes to its right destination. There is no branching or either/or.

- Project content → project's `summary.md` and `decisions.md` as usual
- Anything involving a named person with a `People/` page → their page (Open Threads + History)
- Both happen in the same filing pass when relevant

### Open Threads

The `Open Threads` section answers "what do I need to ask or raise with X?" — keep it current:

- Add unresolved questions, things waiting on them, topics to raise next time
- Remove anything resolved in the most recent conversation

**Capture immediately — don't wait for filing.** When the user says anything like "I'll check this with X", "need to ask X about Y", "raise this with X", or "follow up with X on Z" — immediately append it to that person's Open Threads. Do this in the moment, mid-conversation, without waiting for `/file` or `/wrapup`.

**Person page only — no duplication.** Open threads always live on the person's page, never copied into the project. If a project is relevant, tag it inline: `- re: [[{path}|{ProjectName}]]: {what to raise}`. Always wikilink the project — never use plain text.

### History

A running log of interactions — one line per conversation: `YYYY-MM-DD — {what was discussed, outcome}`

### Answering person queries

- _"What did I discuss with Alex?"_ → read `People/Alex.md` History
- _"What do I need to ask Alex?"_ → read `People/Alex.md` Open Threads
- _"When did I last talk to Alex?"_ → read History, return the most recent entry

Never scan project files or daily logs to answer these — the person page is the source of truth.

### Answering project-scoped people queries

- _"What do I need to raise about Project X?"_ → check `summary.md` Open Questions **and** grep `People/` for "Project X" to surface matching Open Threads entries from any person's page.
- When capturing an open thread that involves a project, tag it inline with a wikilink — this makes it findable by project name.

---

## Project Health & Next Action

Every project has two mandatory status fields, stored in `summary.md` and mirrored in `Projects.md`.

### Project Health

Stored as frontmatter in `summary.md`:

```yaml
---
health: On Track
---
```

Valid values (use exactly as written):

- `On Track`
- `Off Track with Plan`
- `Off Track without Plan`
- `On Ice`

### Next Action

The first line of content in `summary.md`, immediately after the frontmatter block:

```markdown
**Next Action:** {specific, concrete action — written as something I will do. "Continue" is never valid.}
```

### When Loading Context

If a project's health is `Off Track with Plan`, `Off Track without Plan`, or `On Ice` — or if Next Action is missing or says "Continue" — flag it immediately when the user mentions the project:

> ⚠️ **{ProjectName}** is currently **{health}**. Next action: {next action}

### When Filing

Always update both fields to reflect the current state of the project. Ask the user if health or next action are unclear — never leave them blank or carry forward a stale value silently.

### Whenever a Next Action is updated

Any time a next action changes — whether during filing, weekly review, or mid-conversation — always do all three in sequence:

1. Update `**Next Action:**` in `summary.md`
2. Update the `Next Action` column in `Projects.md`
3. Push to Things3 via the `task-manager` skill (if Things3 is configured)

This applies everywhere. Never update next action in one place without updating the others.

---

## General Behaviour

- Never use git worktree. Work directly on the current branch.
- **Use wikilinks in files** — when writing to any vault file (summary.md, decisions.md, resources.md, ai-chats/, conversations/, daily logs, Projects.md), use `[[wikilink]]` syntax when referencing notes, projects, people, or concepts. Never use wikilinks in chat responses — plain names only there.
- **Resolving project wikilinks** — when linking to a project (e.g. in daily logs or `Projects.md`), use this resolution order:
    1. Search the vault for a file named `{ProjectName}.md` anywhere under the category tree. If found, link it: `[[path/to/ProjectName]]`
    2. If no such file exists, fall back to the project's `summary.md`: `[[{Category}/{ProjectName}/summary|{ProjectName}]]`
- **Write all notes from the user's perspective** — first person ("I", "we"), as if the user wrote them. Never write from Claude's perspective or as a third-party observer. Decisions, action items, and next steps should read as the user's own notes.
- **Always confirm the project** before loading context or filing anything.
- **Never guess a project silently** — if you're unsure between two, ask.
- **Create folders and files** if they don't exist yet. Never skip filing because a folder is missing.
- When updating `summary.md` or `decisions.md`, **rewrite the whole file** rather than appending, so it stays clean and coherent.
- If the user asks mid-conversation to file or save something, do it immediately without waiting for end of session.
- When the user says "remember this", "save this link", "add this to the project", or similar — append it to `resources.md` immediately. Use a sensible heading if one fits (e.g. `## Links`, `## Tools`, `## Contacts`, `## Notes`). Create the file if it doesn't exist. Never wait for end of session to do this.
- **Repos live in `resources.md`** — when adding or updating repo paths for a project, write them under a `## Repos` heading with a short note on what each repo is for. Format each entry as: `- **{repo-name}** — {what it is} | local: \`{path}\` | remote: \`{url}\`` — either `local` or `remote` can be omitted if not applicable. Multiple repos per project are fine — one line each. Never put repo paths in `Projects.md`.
