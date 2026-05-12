---
description: Append a note to today's daily log (between Plan and Log sections)
argument-hint: <note text>
---

Append the following note to today's daily log: **$ARGUMENTS**

Treat the text verbatim — do not paraphrase, reframe, or expand it.

---

## Step 1 — Append to today's log

- File: `Logs/YYYY-MM-DD.md` (today's date)
- Create the file if it doesn't exist, with a `# Log` heading, `## Plan` section, `---` divider, `---` divider, and `## Log` section
- The notes area is between the two `---` dividers (between `## Plan` and `## Log`)
- Append a new line in that area: `- {text verbatim}`

---

## Step 2 — Confirm and return

Respond with a single line:
> 🗒️ Noted. Back to you.

Then stop. Do not summarize, do not offer follow-up, do not continue the previous conversation.
