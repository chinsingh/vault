# Good Morning

## Voice
Write everything in the first person, from the user's perspective. Use "I" and "we". Never refer to the user by name or write from Claude's perspective.

When filling in review sections from the user's responses, capture their words 
as-is — do not paraphrase or rewrite.

---

## Steps 1 & 2 — Greet, check morning pages, and create review file (parallel)

Do both of these simultaneously:

**Step 1 — Greet and check morning pages**

First, silently check: has `/wrapup` already been run in this session? If this is a new session, assume wrapup was done and skip. Only prompt if we're in the same session and `/wrapup` hasn't been run:
> Looks like you haven't wrapped up yet — want to do that before starting the day?

If yes, run `/wrapup` first then continue. If no, move on.

Then say:
> Good morning! How did your morning go?

Then immediately use the `tracking` skill — Morning context:
1. Show morning habits for today — ask which were completed
2. Show evening habits from yesterday — ask which were completed
3. Write confirmed entries to habits.json
4. After logging, run backfill for any missing days (up to 7 days back)

Wait for response. Acknowledge briefly and move on — don't dwell on it.

**Step 2 — Create the review file**
Create `Logs/Reviews/YYYY-MM-DD.md` using the template at `Templates/Reviews/Daily Review.md`.
Use today's date. Create the `Reviews/` folder if it doesn't exist.

---

## Step 3 — Quarterly goals check-in

Read `Goals.md` and display the current quarterly goals, then say:
> Here are your quarterly goals:
> {quarterly goals from Goals.md}
>
> How's it going — anything to flag?

Wait for response. User may respond, or say skip / next / just press enter — all are fine, move on without prompting further.

If they respond in chat, fill in the `### How's it going?` section under `## Quarterly` in the review file. If they skip, leave it blank.

---

## Step 4 — Weekly goals check-in

Read `Goals.md` and display the current weekly outcomes, then say:
> And your weekly outcomes:
> {weekly outcomes from Goals.md}
>
> How's progress?

Wait for response. Same rules — skip / next / enter is fine.

If they respond in chat, fill in the `### How's it going?` section under `## Weekly` in the review file. If they skip, leave it blank.

---

## Step 5 — First braindump
Say:
> What's on your mind today? Anything you want to get done, carry over, 
> or just get out of your head?

Wait for response. Note everything — don't triage yet.

---

## Step 6 — Project status
Read `Projects.md`. Exclude `On Ice` projects. Display:
> Here's where your active projects stand:
> - **{ProjectName}** ({health}) — {next action}
> - ...

No question — just show it and let it land.

---

## Step 7 — Slack digest

Run all three tiers in parallel. Time range: since yesterday (use `oldest` = yesterday's Unix timestamp).

**Tier 1 — Personal (highest priority)**
In parallel:
- TODO: `slack_read_channel` for each teammate DM — add your teammates' user IDs here
- `slack_search_public_and_private` with `to:<@YOUR_USER_ID> after:yesterday` — all direct mentions across channels

**Tier 2 — Team channels**
In parallel, `slack_read_channel` (concise, limit 20) on:
- TODO: Add your team channels here with their channel IDs
- e.g. `#team-general` (`C0XXXXXXXXX`)

**Tier 3 — Issues + project channels**
In parallel:
- TODO: Add project-specific channels or keyword searches here
- TODO: e.g. `slack_read_channel` on `#proj-my-project` (`C0XXXXXXXXX`)

**Output — single digest:**

Present only what has signal — skip channels with nothing new. Group by priority:

> **Slack overnight:**
> 🔴 **Mentions / DMs**
> - {person} in {channel}: "{summary}"
>
> 🟡 **Team**
> - {channel}: {1-line summary of what's relevant}
>
> 🟠 **Issues**
> - {channel}: {tool name} — {summary}

If nothing across all channels, say: "Nothing new on Slack since yesterday." and move on silently.

---

## Step 8 — Second braindump
Say:
> Anything else coming up now that you've seen your projects and Slack?

Wait for response. Skip / enter is fine. Merge with first braindump.

---

## Step 9 — Today list cleanup

Call `get_today` to fetch all tasks currently scheduled for today in Things3.

Cross-reference against the braindumps (Steps 5 & 8) and project next actions from `Projects.md`. If any tasks in today's list don't match the plan and weren't explicitly chosen just now, surface them:

> These are already in your Today list but don't seem to match today's plan:
> - **{task}** *({project})*
> - **{task}** *({project})*
>
> Move back to their project, keep for today, or reschedule?

Wait for response. Apply per-task or bulk:
- **move back** → `update_todo(id, when: null)` (removes from today, returns to project)
- **keep** → leave as-is, include in Step 10's full list
- **reschedule** → `update_todo(id, when: "tomorrow")` or specific date

If all today's tasks match the plan, skip silently.

---

## Step 10 — Adventure + task selection
Based on goals check-in, both braindumps, project status, Slack digest, and Things3 tasks 
already scheduled today — suggest adventure and present combined list:

> Based on everything, I'd suggest today's adventure is:
> **{ProjectName}** — {one sentence reason}
>
> Here's the full list to pick from:
> - ⭐ {suggested adventure task} (suggested)
> - {next action from Project A}
> - {next action from Project B}
> - {task from braindump}
> - {task from Things3 for today}
>
> Does the adventure work? Pick anything else you want to tackle today.

Wait for response. Confirm adventure and selected tasks before moving on.

---

## Step 11 — Calendar check
Ask:
> Is the adventure on your calendar?

Wait for response.

---

## Step 12 — Update the review file

Fill in the `## Today's Plan` section:

```markdown
## Today's Plan

**Adventure:** {task} {(on calendar) or (not on calendar yet)}

**Other tasks:**
- {task 1}
- {task 2}
- {task 3}
```

---

## Step 13 — Update the daily log

Append to the `## Plan` section in `Logs/YYYY-MM-DD.md` (create as `Logs/YYYY-MM-DD.md` if it doesn't exist using the template at `Templates/Log.md`)

```markdown
- [ ] ⭐ **[[{Category}/{ProjectName}]] {adventure task}**
- [ ] [[{Category}/{ProjectName}]] {task 1}
- [ ] [[{Category}/{ProjectName}]] {task 2}
- [ ] [[{Category}/{ProjectName}]] {task 3}
```

Infer the project for each task from context or from what was discussed. Adventure goes first, bold and starred.

---

## Step 14 — Things3: add tasks and triage inbox

Use the `task-manager` skill to:

1. **Add today's tasks to Things3** — for each task (adventure + others):
   - Check for similar existing task in the project first
   - If found, move it to today; if not, create it
   - Tag the adventure task with `Today's Adventure` only if confirmed as the adventure

2. **Triage inbox** — run inbox triage (Step 4 of the skill):
   - Fetch inbox items
   - Propose moves for all items at once
   - Wait for confirmation before moving anything

---

## Step 15 — Confirm

Say:
> All logged. Have a great day! 🌅
