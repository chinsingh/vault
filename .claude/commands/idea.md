---
description: Capture an idea and file it to the right place with minimal interruption
argument-hint: <idea text>
---

Capture the following idea and file it immediately: **$ARGUMENTS**

Treat the idea verbatim — do not paraphrase, reframe, or expand it.

---

## Step 1 — Identify the destination

Read `Projects.md` and `areas.md` to find the best match for this idea.

Match in this order:
1. **Active project** — does the idea clearly belong to a specific project listed in `Projects.md`?
2. **Area or sub-area** — does it belong to an area or sub-area even if no specific project fits?
3. **No match** — genuinely new, unrelated to anything current

If the match is clear (one obvious project or area), go to Step 2 silently.

If ambiguous between two candidates, ask exactly one question:
> This idea could go under **{Option A}** or **{Option B}** — which fits better?

Wait for the single response, then go to Step 2. No follow-up questions.

If no match at all, ask exactly one question:
> No obvious home for this one. Where should it go? (or say "root" to add it to `Ideas.md`)

Wait for the single response. If the user says "root" or similar, file to `Ideas.md` at the vault root.

---

## Step 2 — File the idea

Determine the destination type and file accordingly:

**Full project** (has `{Category}/{ProjectName}/summary.md`):
- File: `{Category}/{ProjectName}/ideas.md`
- Create the file if it doesn't exist, with a `# Ideas` heading
- Append:
  ```markdown
  - YYYY-MM-DD: {idea verbatim}
  ```

**Lightweight project** (single `{Category}/{ProjectName}.md` file):
- Append to the bottom of that file:
  ```markdown
  ## Ideas
  - YYYY-MM-DD: {idea verbatim}
  ```
- If an `## Ideas` section already exists, append the new item to it

**Area or sub-area** (filing against an area, not a specific project):
- Append to the bottom of the area's main file (`{Area}/{Area}.md` or as listed in `areas.md`):
  ```markdown
  ## Ideas
  - YYYY-MM-DD: {idea verbatim}
  ```
- If an `## Ideas` section already exists, append to it

**No match / root**:
- File: `Ideas.md` at the vault root
- Create if it doesn't exist, with a `# Ideas` heading
- Append:
  ```markdown
  - YYYY-MM-DD: {idea verbatim}
  ```

---

## Step 3 — Confirm and resume

Respond with a single line confirming where the idea was filed, then immediately continue the conversation from where it was interrupted — pick up the previous topic as if the idea capture never happened.

> 💡 Filed to {destination}. [resume previous topic/question/task]
