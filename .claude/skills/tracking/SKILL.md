---
name: tracking
description: >
  Use this skill whenever the user wants to log, check, or review habits during
  any review flow — good morning, wrap up, or weekly review. Trigger whenever
  habit logging, habit tracking, or checking today's habits comes up, even if
  the user doesn't explicitly say "tracking". Designed to extend to calories
  and expenses in future.
---

# Tracking Skill

Handles logging and reviewing trackable items. Currently supports habits.
Designed to extend to calories and expenses without restructuring.

## Data Source
Read and write `Personal/Habits/habits.json` (relative to vault root).
Never hardcode habit names or types — always read from the `habits` array.

## JSON Structure
```json
{
  "habits": [
    { "name": "Habit Name", "type": "morning" | "evening" }
  ],
  "log": {
    "YYYY-MM-DD": { "Habit Name": true | false }
  }
}
```

## Contexts

### Morning (good morning)
1. Show morning habits for today — ask which were completed
2. Show evening habits from yesterday — ask which were completed
3. Write all confirmed entries to the log
4. Check for gaps (dates missing from log since last good morning, up to 7 days back)
5. For each missing day, prompt as a single batched question and fill in

### Wrap Up
1. Show today's evening habits not yet logged
2. Surface any morning habits still missing from today's log
3. Write confirmed entries to the log

### Weekly Review
1. Scan past 7 days for missing or incomplete log entries
2. Prompt to fill gaps in a single batched interaction
3. Show completion summary — per habit, days completed out of 7

## Interaction Style
- Always batch habits in a single prompt — never ask one by one
- "all" or "everything" → mark all as true
- "none" → mark all as false
- After writing, confirm briefly: "Logged. X/Y morning habits done today."

## Backfill Logic
- Cap at 7 days back from today
- Do not backfill beyond the earliest date already in the log
- Always handle current day first, gaps after
- When referencing a missing day, always include:
  - Day of the week
  - Date
  - Relative label: "yesterday", "2 days ago", "3 days ago" etc.
  - Example: "Wednesday (April 2nd, yesterday)" or "Tuesday (April 1st, 2 days ago)"
