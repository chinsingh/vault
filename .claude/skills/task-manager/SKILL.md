---
name: task-manager
description: Manages all Things3 interactions — adding tasks, moving tasks to today, triaging inbox, checking for existing/similar tasks, and maintaining the Obsidian↔Things3 project mapping. Use this skill whenever Claude needs to add a task to Things3, move tasks, triage inbox, or look up what's scheduled today. Use during /good-morning, /weekly-review, and /file commands. Also use when the user asks "what's next", "what should I work on", "what's on my plate", "what are my tasks", or any similar question about what to do next.
---

# Task Manager Skill

This skill handles all interactions with Things3 via the Things MCP server. It maintains a mapping between Obsidian projects and Things3 projects/headings, and ensures tasks are added to the right place without duplication.

---

## Step 0 — Always load mapping first

Before any Things3 operation, read `Projects.md` and check the `Things3` column for the relevant project. This column stores the Things3 project UUID where that project's tasks live.

If the column is empty for a project, run the **mapping discovery** flow (Step 1) before proceeding.

---

## Step 1 — Mapping discovery (first time only)

When a project has no Things3 mapping yet:

1. Call `get_projects` to list all Things3 projects
2. Try to match the Obsidian project name to a Things3 project:

   **Check for a Things3 project with the same name as the Obsidian project**
   → If found: store its UUID in `Projects.md` Things3 column. Tasks go directly into this project.

   **If no project match, check for a Things3 project matching the Obsidian category name**
   → Call `get_headings(project_uuid)` on that project
   → If a heading matches the Obsidian project name: store `project_uuid::heading_uuid` in `Projects.md`
   → If no heading matches: store just `project_uuid` (task goes directly into the category-level project)

   **If neither matches:**
   → Tell the user: "I couldn't find a Things3 project or heading for [[{Category}/{ProjectName}]]. Where should tasks for this project go?"
   → Wait for response, then store the confirmed UUID in `Projects.md`

3. Once confirmed, update the `Things3` column in `Projects.md` for that project. Never re-run discovery unless the user explicitly asks to update the mapping for that project.

---

## Step 2 — Check for similar existing tasks (always run before adding)

Before adding any new task, check for duplicates in the target Things3 project:

1. Call `get_todos(project_uuid)` to fetch all tasks in that project
2. Semantically compare the new task title against existing task titles — different phrasing for the same intent counts as a match
3. If a semantically similar task is found, say:
   > I found a similar task in {project}: **"{existing task title}"**
   > Is this the same task? If yes, I'll move it to today instead of creating a new one.

Wait for confirmation. If confirmed as the same task, use `update_todo` with `when: today`. If not the same, proceed to add a new task.

This check runs any time a task is being added — not tied to any specific command.

---

## Step 3 — Adding a task

Once mapping is confirmed and no duplicate found:

**Title rules:**
- Keep titles short and action-oriented — 3–6 words is ideal
- No project names, dates, or context in the title — those belong elsewhere
- Good: "Review PR", "Fix login redirect", "Call Alex"
- Bad: "Review the pull request for the auth module that Alex opened", "My Project Phase 2 implementation"

If there's additional context worth capturing (links, details, acceptance criteria), add it to the `notes` field — not the title.

```
add_todo(
  title: {short task title},
  notes: {additional context if needed — optional},
  when: "today",
  list_id: {project_uuid},
  heading: {heading name},               # if mapping includes a heading
  tags: ["Today's Adventure"]            # ONLY if explicitly flagged as today's adventure
)
```

Always confirm before executing:
> Adding to Things3: **"{task title}"** → {Things3 project/heading} {(tagged: Today's Adventure) if applicable}
> Go ahead?

---

## Step 4 — Inbox triage

Called during `/good-morning` and `/wrapup`.

1. Call `get_inbox` to fetch all inbox items
2. For each item, determine the best Things3 project/heading using:
   - Task title keywords
   - `Projects.md` mapping
   - `get_projects` and `get_headings` for context

3. Present all proposed moves at once for batch confirmation:
   > Here's where I'd move your inbox items:
   > - **"{task}"** → {project/heading}
   > - **"{task}"** → {project/heading} *(unsure — best guess)*
   > - **"{task}"** → {project/heading}
   >
   > Any corrections before I move them?

4. Wait for response. User can:
   - Say "looks good" → move all
   - Correct specific items → apply corrections, move the rest
   - Say "skip X" → leave that item in inbox

5. For each confirmed move, call `update_todo` with the correct `list_id` and `heading`.

---

## Step 5 — Moving tasks to today

When one or more tasks already exist in Things3 and need to be scheduled for today, batch all moves into a single confirmation:

> Moving these to today in Things3:
> - **"{task 1}"**
> - **"{task 2}"**
> - **"{task 3}"**
> Go ahead?

Once confirmed, call `update_todo(id, when: "today")` for each.

---

## Step 6 — Today's Adventure tag

Apply the `Today's Adventure` tag whenever the user explicitly identifies a task as today's adventure — during `/good-morning`, mid-day, or any other time.

Trigger phrases: "this is my adventure", "make X my adventure", "tag X as today's adventure", or any similar explicit request.

When applying:
```
update_todo(
  id: {task_uuid},
  tags: ["Today's Adventure"],
  when: "today"
)
```
Or include `tags: ["Today's Adventure"]` in `add_todo` if creating new.

Only one task should have this tag at a time. If another task already has it, ask:
> **"{existing task}"** is currently tagged as Today's Adventure. Replace it with **"{new task}"**?

---

## Mapping storage format in `Projects.md`

| Project | Health | Next Action | Things3 |
|---------|--------|-------------|---------|
| [[Work/LeadGen/summary\|LeadGen]] | On Track | Brief Alex on gap analysis | `abc123uuid` |
| [[Youtube/DayInLife/summary\|DayInLife]] | On Track | Record B-roll footage | `proj456::heading789` |

- Single UUID → task goes directly into that Things3 project
- `project_uuid::heading_uuid` → task goes under that heading within the project
- Empty → mapping not yet discovered, run Step 1

---

## Step 8 — Mark a task complete

When a next action is confirmed as done — during `/file`, `/wrapup`, or any mid-conversation update:

1. Look up the task in Things3 using `search_todos` with the task title, scoped to the mapped project
2. If found, call `update_todo(id, completed: true)`
3. Confirm silently — no need to prompt the user unless the task can't be found

If the task can't be found in Things3 (never added, or already deleted):
- Skip silently — don't error or ask

This step always runs before adding the replacement next action (Step 3).

---

## Error handling

- If a Things3 tool call fails, report the error clearly and ask the user how to proceed
- Never silently skip a task or assume success without confirmation
- If Things3 MCP is unavailable, say: "Things3 isn't connected right now — tasks have been logged in Obsidian only. You can add them to Things3 manually when it's back."

---

## Step 7 — What's next?

Invoked by the `/next` command or any time the user asks what to work on.

### 7a — Check daily review
Silently check if `Logs/Reviews/YYYY-MM-DD.md` exists for today.
If not, say:
> No morning review yet today — run `/good-morning` first to set your plan for the day.
Stop here if no daily review.

### 7b — Surface today's plan
Pull from two sources in parallel:
- `get_today` from Things3 — tasks scheduled for today
- `Logs/YYYY-MM-DD.md` — incomplete tasks (`- [ ]`)

Reconcile and present what's already planned:
> Here's what's on your plate today:
> - [ ] ⭐ **{adventure task}** *(Things3 / daily log)*
> - [ ] {task} *(Things3 / daily log)*
>
> Any of these done or want to reprioritise?

If everything is checked off or nothing is planned, move to 7c.

### 7c — Suggest urgent tasks
Read `Projects.md`. Filter out `On Ice` projects. For remaining projects in priority order:
- Check if next action is incomplete in Things3 (via `search_todos`)
- Flag urgency based on: project priority order, health (`Off Track` projects rank higher), and task wording (words like "urgent", "today", "deadline", "before", "waiting on" signal urgency)

Present a shortlist of up to 3:
> Nothing left on your list. Here's what I'd suggest next:
> 1. **[[{Category}/{ProjectName}|{ProjectName}]]** — {next action} *(reason: {why urgent})*
> 2. **[[{Category}/{ProjectName}|{ProjectName}]]** — {next action}
> 3. **[[{Category}/{ProjectName}|{ProjectName}]]** — {next action}
>
> Want me to add any of these to today in Things3?