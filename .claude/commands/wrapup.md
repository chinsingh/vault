# Wrap Up

## Voice
Write everything in the first person, from the user's perspective. Use "I" and "we". Never refer to the user by name or write from Claude's perspective.

---

## Step 1 — Check for unfiled conversations

Read `Logs/YYYY-MM-DD.md` for today. Check if the current session's topic appears in any log entry.

If no entry matches the current session:
> It looks like today's conversation hasn't been filed yet. Want to do that now before wrapping up?

If yes, run `/file` flow first, then continue.
If no, move on.

---

## Step 2 — Inbox triage

Use the `task-manager` skill — run Step 4 (Inbox triage).

## Step 2b — Scan daily notes for untracked tasks

Read today's `Logs/YYYY-MM-DD.md`. Look in the free-form notes area 
(between ## Plan and ## Log) for anything that looks like a task, 
follow-up, or intention that isn't already in Things3.

Apply liberal interpretation — "call Alex" or "deck slides" should 
be inferred as action items.

If anything is found, present them:
> I spotted a few things in your notes that might need to go into Things3:
> - "{interpreted task}" ← from "{original fragment}"
> - ...
>
> Want me to add any of these?

Wait for response. Use the task-manager skill to add confirmed items.
If nothing found, skip silently.

---

## Step 2c — Slack EOD check

Run all three tiers in parallel. Time range: since this morning (use `oldest` = today's 9:00 AM local time as Unix timestamp).

**Tier 1 — Personal (highest priority)**
In parallel:
- TODO: `slack_read_channel` for each teammate DM — add your teammates' user IDs here
- `slack_search_public_and_private` with `to:<@YOUR_USER_ID> after:today` — all direct mentions

**Tier 2 — Team channels (scoped)**
In parallel, `slack_read_channel` on:
- TODO: Add your key team channels here with their channel IDs

**Tier 3 — Project channels**
In parallel:
- TODO: Add project-specific channels or keyword searches here

**Output — single digest:**

Present only what needs attention. Skip channels with nothing new. Group by priority:

> **Slack today:**
> 🔴 **Needs response**
> - {person}: "{summary}" — reply before EOD?
>
> 🟡 **Team updates**
> - {channel}: {1-line summary}
>
> 🟠 **Project activity**
> - {channel}: {tool name} — {summary}

If nothing across all channels, say: "Nothing new on Slack since this morning." and skip silently.

**Follow-up:** If anything in 🔴 looks like it should be captured in Things3, surface it alongside Step 2b's untracked tasks. If anything changes what you got done today, note it before Step 3's task list.

---

## Step 3 — Task completion check

### 3a — Pull today's tasks
In parallel:
- Call `get_today` to get all tasks scheduled for today
- Call `get_logbook` for today's date to get what's already marked complete in Things3

### 3b — Ask what got done
Present all tasks from `get_today` that are NOT already in the logbook, and ask the user to confirm which are done:

> Here's what was on your plate today — what did you get done?
> - [ ] **{task 1}** *({project})*
> - [ ] **{task 2}** *({project})*
>
> Mark any as done, or say "all" / "none".

Wait for response. For each confirmed completed task, use task-manager Step 8 to mark it complete in Things3.

If nothing was scheduled for today, skip 3b silently.

### 3c — Handle pending tasks
After marking completions, take the remaining incomplete tasks from `get_today` and present them for triage:

> These didn't get done today — what should happen to them?
> - **{task 1}** *({project})* → ?
> - **{task 2}** *({project})* → ?
>
> Options: tomorrow / someday / leave for now / delete

Accept bulk responses ("move all to tomorrow") or per-task responses. Then:
- **tomorrow** → `update_todo(id, when: "tomorrow")`
- **someday** → `update_todo(id, when: "someday")`
- **leave for now** → no change (task stays in today)
- **delete** → `update_todo(id, completed: false)` then delete, or ask user to handle manually if the MCP doesn't support delete

If all tasks were completed, skip 3c silently.

### 3d — Next action update
For each project whose next action was just marked complete:

1. Fetch remaining tasks in that Things3 project via `get_todos(project_uuid)`
2. Say:
   > ✅ **[[{Category}/{ProjectName}|{ProjectName}]]** — "{next action}" is done. What's next?
   >
   > Other tasks in this project:
   > - {task 1}
   > - {task 2}

Wait for response. Once the user confirms a new next action:
1. Update `summary.md` and `Projects.md` with the new next action
2. Use task-manager Step 8 to mark the old next action complete in Things3 (skip if already done in 3b)
3. Use task-manager Steps 2–3 to add the new next action to Things3

---

## Step 4 — Evening habit check-in

Use the `tracking` skill — Wrap Up context.

1. Show today's evening habits not yet logged
2. Surface any morning habits still missing from today
3. Write confirmed entries to habits.json

---

## Step 5 — Confirm

Say:
> All wrapped up. Good work today! 🌙