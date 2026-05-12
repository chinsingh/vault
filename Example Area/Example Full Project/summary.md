---
health: On Track
---

**Next Action:** Run usability test with 3 participants and document findings in decisions.md.

# Example Full Project — Project Summary
_Last updated: 2026-05-05_

## What This Project Is

A full project lives in a folder with `summary.md`, `decisions.md`, `resources.md`, and archive subfolders. Use this tier when a project accumulates enough history, decisions, and ongoing work to warrant structure. Projects start lightweight and graduate here via `/upgrade`.

This example project represents a tool being built to help teams run async standups — short daily written updates instead of live meetings.

## Current Status

Core flow is built and working. The daily prompt is going out via email; team members reply and responses are aggregated into a digest. Next step is usability testing before deciding whether to build a proper UI.

## Key Context & Background

- Built on a simple Node.js script, no framework
- Responses stored as plain JSON — no database yet
- Three people are testing it internally; feedback so far is positive but no one has used it more than two weeks
- Decision made early: email-first, no web UI until pull from users is clear

## Open Questions & Next Steps

- Do users actually want to see the aggregated digest, or just their own history?
- Should replies go back to email or is a simple web link better for viewing the digest?
- If testing goes well, figure out auth — probably start with magic links
