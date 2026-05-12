---
description: Append an entry to today's daily log
argument-hint: <log text>
---

Append the following entry to today's daily log: **$ARGUMENTS**

Treat the text verbatim — do not paraphrase, reframe, or expand it.

---

## Step 1 — Append to today's log

- File: `Logs/YYYY-MM-DD.md` (today's date)
- Create the file if it doesn't exist, with a `# Log` heading and `## Log` section
- Append under `## Log`:
  ```markdown
  - {text verbatim}
  ```

---

## Step 2 — Confirm and return

Respond with a single line:
> 📋 Logged. Back to you.

Then stop. Do not summarize, do not offer follow-up, do not continue the previous conversation.
