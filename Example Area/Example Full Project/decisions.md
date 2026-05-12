# Decisions — Example Full Project

| Date       | Decision                                                                 | Rationale                                                                                                   |
| ---------- | ------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------- |
| 2026-03-15 | Email-first, no web UI until there's clear pull from users               | Building UI before validating the core habit is wasted effort; email is zero infrastructure                 |
| 2026-03-15 | Store responses as plain JSON, not a database                            | Fastest path to working prototype; can migrate to a real store if the tool survives usability testing       |
| 2026-03-22 | Daily prompt goes out at 9am local time for each participant             | Async standups work best when people respond at the start of their day, not a fixed global time             |
| 2026-04-01 | Keep the digest aggregation logic server-side, not client-side           | Simpler to reason about; client-side aggregation would require shipping all raw responses to the browser    |
| 2026-04-10 | Magic links for auth if/when a UI is needed — no passwords               | Reduces friction; the user base is small and known, so full OAuth would be over-engineered for now          |
