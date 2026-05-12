# Weekly Review

## Voice
Write everything in the first person, from the user's perspective. Use "I" and "we". Never refer to the user by name or write from Claude's perspective.

When filling in review sections from the user's responses, capture their words 
as-is — do not paraphrase or rewrite.

---

## Steps 1 & 2 — Greet and create review file (parallel)

Do both simultaneously:

**Step 1 — Greet**
Say:
> Good morning! Let's do your weekly review.

**Step 2 — Create the review file**
Create `Logs/Reviews/YYYY-MM-DD-weekly.md` using the template at `Templates/Reviews/Weekly Review.md`.
Use today's date. Create the `Reviews/` folder if it doesn't exist.

---

## Step 3 — Quarterly goals check-in

Read `Goals.md` and display the current quarterly goals, then say:
> Here are your quarterly goals:
> {quarterly goals from Goals.md}
>
> Any wins, blockers, or things slipping?

Wait for response. Skip / next / enter is fine — move on without prompting further.

If they respond in chat, fill in the `### How's it going?` section under `## Quarterly` in the review file. If they skip, leave it blank.

---

## Step 4 — Weekly outcomes check-in

Read `Goals.md` and display the current weekly outcomes, then say:
> This week's top 3 outcomes:
> {weekly outcomes from Goals.md}
>
> Did you hit them?

Wait for response. Skip / next / enter is fine.

If they respond in chat, fill in the `### How's it going?` section under `## Weekly` in the review file. If they skip, leave it blank.

---

## Step 5 — Reflect: wins

Say:
> What were the good and great things that happened this week?

Wait for response. Skip / next / enter is fine — this may be personal.

If they respond in chat, fill in the `## Wins` section in the review file. If they skip, leave it blank.

---

## Step 6 — Reflect: challenges

Say:
> What were the challenges? Any ways you didn't act in line with your intentions — and anything you'd want to change next week?

Wait for response. Skip / next / enter is fine — this may be personal.

If they respond in chat, fill in the `## Challenges` section in the review file. If they skip, leave it blank.

## Step 6b — Habit review

Use the `tracking` skill — Weekly Review context.

1. Scan past 7 days for missing or incomplete habit log entries
2. Prompt to fill any gaps
3. Show completion summary — per habit, days completed out of 7

---

## Step 7 — Signal check

Run in parallel for signal channels (past 7 days, limit 20 each):
- TODO: Add channels you want to scan for industry signals, new tools, or community discussion
- TODO: e.g. `slack_read_channel` on `#your-signal-channel` (`C0XXXXXXXXX`)

**For signal channels:** Surface anything interesting — new tools, techniques, workflows people are sharing. One line per item. Skip channels with nothing notable.

**For announcements channels:** Surface only genuinely important news — org changes, policy updates, major product announcements, anything that affects how you work. Skip routine broadcasts, event invites, and low-signal posts. If nothing clears that bar, omit the 📢 section entirely — do not mention that you checked.

Also run in parallel for announcements (past 7 days, limit 10 each):
- TODO: Add your company announcement channels here

Present as:

> **Weekly signals:**
>
> 💡 **Community / signals**
> - {channel}: {1-line summary}
> - ...
>
> 📢 **Company news**
> - {channel}: {1-line summary}
> - ...

If nothing worth surfacing in any channel, say: "Nothing notable in the signal channels this week." and move on.

---

## Step 8 — Next week's top 3 priorities

Say:
> What are your top 3 priorities for next week? 
>
> Remember to keep it SMART:
> - **Specific** — clear and well-defined, not vague
> - **Measurable** — you can tell when it's done
> - **Achievable** — realistic given your constraints
> - **Relevant** — connected to what actually matters right now
> - **Time-bound** — has a deadline or timeframe

Wait for response. Once confirmed, update the `## Weekly` section in `Goals.md` with the new priorities.

---

## Step 8 — Calendar look-ahead

Read `Projects.md`. Filter out `On Ice` projects. Based on active projects and their next actions, suggest what might need scheduling in the next 2 weeks:

Say:
> Looking at your active projects, here's what might need calendar time in the next 2 weeks:
>
> - **[[{Category}/{ProjectName}|{ProjectName}]]** — {next action} → {reason it may need scheduling}
> - ...
>
> Anything you want to block time for?

Wait for response. Note any scheduling decisions in the review file under `## Calendar Look-ahead`.

---

## Step 9 — Projects audit

Read `Projects.md`. Check each project for:
- Missing or stale next action (blank, or says "Continue")
- Missing or unclear health status
- Projects that may need reprioritising based on this week's check-in

Say:
> Here's a quick audit of your projects:
>
> **Priority order** (suggest reordering if needed based on what you've said):
> 1. [[{Category}/{ProjectName}|{ProjectName}]] — {health} — {next action}
> 2. ...
>
> ⚠️ **Needs attention:**
> - **[[{Category}/{ProjectName}|{ProjectName}]]** — {reason: missing next action / stale status / off track}

Say:
> Does the priority order look right? Any next actions or statuses to update?

Wait for response. Apply any changes — next action updates will automatically propagate to `summary.md` and Things3 per the update rule in `CLAUDE.md`.

---

## Step 10 — Quarterly review check

Silently check the date of the most recent `Logs/Reviews/YYYY-MM-DD-quarterly.md` file.

- If it's been **10–13 weeks**, say:
  > Your last quarterly review was {N} weeks ago — getting close to time. Worth scheduling `/quarterly-review` for this weekend or next.

- If it's been **13+ weeks**, say:
  > Your last quarterly review was {N} weeks ago — you're overdue. Run `/quarterly-review` when you get a chance.

- If it's been **less than 10 weeks**, say nothing.

---

## Step 11 — Chores

Say:
> Let's run through your weekly chores one by one.

Then for each chore, prompt individually and wait for confirmation:

1. > Have you sorted through your phone photos?
   Wait for response, then move to next.

2. > Clear any unnecessary files and apps?
   Wait for response, then move to next.

3. > Check groceries — anything you need to order or buy?
   Wait for response, then move to next.

---

## Step 12 — Update the review file

Fill in any remaining sections from the conversation. Ensure the file is complete before closing.

---

## Step 13 — Update the daily log

Append to the `## Log` section in `Logs/YYYY-MM-DD.md` (create if it doesn't exist):

```markdown
- Weekly review complete — next week's priorities set, projects audited
```

---

Once done, confirm:
> Weekly review done. Review saved to `Logs/Reviews/YYYY-MM-DD-weekly.md`. Goals and projects updated.