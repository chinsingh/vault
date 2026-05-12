File this conversation to the vault. Perform all steps below in order.

## Voice
Write everything in the first person, from the user's perspective — as if they wrote these notes themselves. Use "I" and "we", not "the user" or "Claude". Action items, decisions, and next steps should read as the user's own intentions, not observations about them.

Good: "Confirm approach with Alex before next sprint"
Bad: "User should confirm their proposal with Alex"

Good: "10:00 [[Work/ProjectName]] Reviewed implementation — pausing dev pending gap analysis"
Bad: "Claude reviewed the transcript and the user decided to pause development"

---

## 1. Confirm the project
If a project was identified earlier in this conversation, confirm it.
If not, infer from the conversation and confirm with the user before proceeding.
If no project applies, log under `General` in the daily log only — skip steps 2–5.

---

## 2. Save the AI chat summary
- File: `{Category}/{ProjectName}/ai-chats/YYYY-MM-DD-HH-MM-claude.md`
- Format:
  ```markdown
  # Claude Conversation — YYYY-MM-DD HH:MM

  ## What We Discussed
  (2–4 sentence summary of the main topics)

  ## Key Outcomes
  (bullet list of conclusions, answers, things resolved)

  ## Code Changes
  (only include if code was written or modified in this session — infer from presence of code blocks, file paths, or repo discussion)
  - {file or component} — {what changed and why}
  - {technical decision or tradeoff made}

  ## Open Questions / Next Steps
  (anything left unresolved or flagged for follow-up)
  ```

---

## 3. Update `summary.md`
- Rolling feedback loop: blend the existing `summary.md` with this conversation to produce a new summary.
- Do not re-read past ai-chats — `summary.md` is already their distilled record.
- Rewrite the whole file. Format:
  ```markdown
  ---
  health: {On Track | Off Track with Plan | Off Track without Plan | On Ice}
  ---

  **Next Action:** {specific, concrete next action — written as something I will do, not a project task or someone else's action. "Continue" is never valid.}

  # {ProjectName} — Project Summary
  _Last updated: YYYY-MM-DD_

  ## What This Project Is
  (1–2 sentences)

  ## Current Status
  (where things stand right now)

  ## Key Context & Background
  (important facts, constraints, history)

  ## Open Questions & Next Steps
  (what needs to happen next)
  ```
- **Health:** If the conversation clarified project status, update accordingly. If unclear, ask before filing — never carry forward a stale value silently.
- **Next Action:** Must reflect the single clearest next thing I need to do. If unclear, ask. "Continue" is not valid.

---

## 4. Update `decisions.md`
- Extract any decisions made in this conversation — technical choices, strategic calls, things explicitly agreed upon.
- Only record decisions that were explicitly confirmed by the user during the conversation. If something was proposed, discussed, or left open — capture it in the Open Questions & Next Steps section of summary.md instead.
- Append new entries only. Never delete old ones.
- Format:
  ```markdown
  | YYYY-MM-DD | (what was decided) | (why, and any trade-offs noted) |
  ```


---

## 5. Update the daily log

- File: `Logs/YYYY-MM-DD.md` (create if it doesn't exist)
- Append a single line to the `## Log` section:
  ```markdown
  - **HH:MM** [[{Category}/{ProjectName}]] (1 sentence on what was discussed and outcome)
  ```
- If no project, log under `General`.

---

## 6. Update `Projects.md`
- File: `Projects.md` at the vault root (create if it doesn't exist).
- Find the row for this project and update it in place. If the project isn't listed yet, add it under the correct category heading. If the category heading doesn't exist yet, add it.
- **Next Action** must be written as something I will do — first person, specific, actionable. Not a project description, not someone else's task. "Continue" is never valid.
- Do not overwrite the `Things3` column — only update it if the user explicitly changes the mapping.
- Format:
  ```markdown
  # Projects

  ## {Category}
  | Project | Health | Next Action | Things3 |
  |---------|--------|-------------|---------|
  | [[{Category}/{ProjectName}/summary\|{ProjectName}]] | {health} | {next action} | {uuid or empty} |
  ```
- Never delete rows for other projects. Only update the row for the current project.

---

---

## 7. Task completion + Things3 sync

### 7a — Scan for completed work
Review the conversation for any signals that a task was completed — explicit statements ("I finished X", "that's done", "shipped Y", "fixed Z") or implicit ones (a bug was resolved, a PR was merged, a feature was built).

If any are found, confirm before acting:
> It sounds like these were completed in this session:
> - "{task 1}"
> - "{task 2}"
>
> Mark these as done in Things3?

Wait for response. For each confirmed task, use task-manager Step 8 to mark it complete in Things3.

### 7b — Sync next action
Use the `task-manager` skill:

1. Read the **previous** next action from `Projects.md` (loaded at session start — use that value)
2. If it has changed: run task-manager Step 8 to mark the old next action complete in Things3 (skip if already done in 7a)
3. Run task-manager Steps 2–3 to add the new next action to Things3

If the next action hasn't changed, skip 7b silently.

---

Once done, confirm: _"Filed to {Category}/{ProjectName}. Health: {health}. Next action set. {N} decisions recorded."_