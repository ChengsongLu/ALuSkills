---
name: record-project-decisions
description: Record a settled project design or optimization decision and its reason when requested or when wrapping up development work whose rationale would be hard to recover from the code. Skip routine edits and proposals still under discussion.
---

# Record Project Decisions

At task close, append a decision when a future maintainer could see what the
code does and still wonder why the project chose it. Include initial designs
and later changes. When the choice and reason are clear, record them directly.
If a decision merits an entry but its reason is missing, ask one focused
question. A diff alone establishes what changed, not the author's intent.

Use the project's existing decision log or the location specified by the user.
Otherwise use `.record-project-decisions/decisions.md` in the project root.
Create it with the first entry. Check existing entries to avoid duplicates.
When a later decision revises an earlier one, append the new choice and explain
what prompted the revision, preserving the original entry.

Follow the log's language and format. For a new log, use a dated topic heading
and two short lines per decision. Name the concrete constraint or tradeoff
from the discussion or project evidence. For example:

### 2026-11-23 · Serialize exports within each project

- **Decision** — Queue exports from the same project. Different projects can still export concurrently.
- **Reason** — Concurrent exports shared a project temp directory and overwrote each other's files. Exports are infrequent enough that queuing is acceptable.
