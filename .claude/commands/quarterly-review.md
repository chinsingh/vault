# Quarterly Review

## Voice
Write everything in the first person, from the user's perspective. Use "I" and "we". Never refer to the user by name or write from Claude's perspective.
When filling in review sections from the user's responses, capture their words 
as-is — do not paraphrase or rewrite.

---

## Steps 1 & 2 — Greet and create review file (parallel)

Do both simultaneously:

**Step 1 — Greet**
Say:
> Let's do your quarterly review. This will take a bit longer than usual — set aside 20–30 minutes.

**Step 2 — Create the review file**
Create `Logs/Reviews/YYYY-MM-DD-quarterly.md` using the template at `Templates/Reviews/Quarterly Review.md`.
Use today's date. Create the `Reviews/` folder if it doesn't exist.

When creating the file, read `Goals.md` and copy in the actual text (not transclusions) for:
- `## Quarterly` — current quarter's goals
- `## YYYY` — current year's goals (e.g. `## 2026`)

---

## Step 3 — Quarterly goals reflection

Say:
> Here were your goals for the quarter:
>
> {paste quarterly goals text}
>
> Were you able to achieve them? Walk me through each one — what worked, what didn't, and why.

Wait for response. Skip / next / enter is fine — this may be personal.

If they respond in chat, fill in the `### Reflection` section under `## Quarterly Goals` in the review file. If they skip, leave it blank.

---

## Step 4 — Yearly goals check-in

Say:
> And your goals for {YYYY}:
>
> {paste yearly goals text}
>
> How are these tracking overall? Any that need to shift given how this quarter went?

Wait for response. Skip / next / enter is fine.

If they respond in chat, fill in the `### Reflection` section under `## Yearly Goals` in the review file. If they skip, leave it blank.

---

## Step 5 — Next quarter's goals

Say:
> What are your goals for next quarter?
>
> Make sure the goals are SMART:
> - **Specific** — clear and well-defined, not vague
> - **Measurable** — you can tell when it's done
> - **Achievable** — realistic given your constraints
> - **Relevant** — connected to what actually matters right now
> - **Time-bound** — has a deadline or timeframe

Wait for response. Once confirmed:
- Update the `## Quarterly` section in `Goals.md` with the new goals
- Fill in the `## Next Quarter` section in the review file

---

## Step 6 — Financial review

Use the `financial-analyst` skill for this entire section.

### Step 6a — Load previous quarter's context

Read the most recent `Logs/Reviews/YYYY-MM-DD-quarterly.md` file (other than the one just created). Look for:
- Any financial commitments made ("I will increase SIP by X", "planning to move money to Y")
- Any concerns flagged ("lagging in this goal", "need to review this fund")
- Any intentions or thoughts noted about investments

Note these — you'll bring them up after the analysis in Step 6f.

### Step 6b — Snapshot current state

Before any updates, read and internally snapshot `Personal/Finance.md` as it stands now. This is "last quarter's values" for QoQ comparison.

### Step 6c — Fetch current values

Say:
> Ready to fetch your latest investment values. I'll run:
> ```
> python .claude/scripts/fetch_groww.py
> ```
> Go ahead?

Wait for confirmation, then execute the script. Report any errors. Once complete, proceed to Step 6d.

### Step 6d — Read updated values

Once the script has run, read `Personal/Finance.md` to get the updated current values. Use these for the QoQ comparison and analysis — no need to ask for values manually.

### Step 6e — Run financial analysis

Using the `financial-analyst` skill, analyze the updated data:
- Compare current values against the snapshot from Step 6b (QoQ)
- Check each investment against its goal target and term
- Surface flags: shortfall, concentration, performance, stale data, contribution gaps
- Check risk profile — flag if it seems to have changed based on the conversation

Present findings clearly, flags first.

### Step 6f — Surface past commitments

After the analysis, bring up anything found in Step 6a:

> Last quarter you mentioned: "{commitment or thought}"
> Did that happen / is that still the plan?

Wait for response. One at a time if there are multiple.

### Step 6g — Append to review file

Append to `## Financial Review` section in the quarterly review file:

```markdown
## Financial Review

### Snapshot — Q{N} {YYYY}
{summary table: investment, current value, QoQ change, shortfall}

### Flags
{flags surfaced during analysis, tiered by priority}

### Past Commitments Follow-up
{commitments from last quarter and whether they were actioned}

### Notes & Observations
{anything discussed, decisions made, intentions for next quarter}
```

---

## Step 7 — Calendar reminder

Say:
> Don't forget to put your next quarterly review on the calendar.

---

## Step 8 — Update the review file

Ensure all sections filled in from the conversation are saved to the review file before closing.

---

## Step 9 — Update the daily log

Append to the `## Log` section in `Logs/YYYY-MM-DD.md` (create if it doesn't exist):

```markdown
- Quarterly review complete — new quarterly goals set for Q{N} {YYYY}
```

---

Once done, confirm:
> Quarterly review done. Review saved to `Logs/Reviews/YYYY-MM-DD-quarterly.md`. Quarterly goals updated in `Goals.md`.