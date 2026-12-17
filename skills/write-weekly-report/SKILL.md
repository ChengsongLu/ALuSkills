---
name: write-weekly-report
description: Write one concise weekly progress report from Git history across one or more repositories. Use for weekly reports or summaries of a week's commits.
---

# Write Weekly Report

## Set the scope and window

- Use the requested repositories, defaulting to the current one. In each, use
  commits reachable from the requested revision or local `HEAD`.
- Use one inclusive range in the user's time zone. Honor each supplied bound.
  The default start is 18:30 on the last Friday before today, seven days back
  if today is Friday. The default end is the latest qualifying commit across
  repositories, or the current time if none qualify.
- Treat an unborn branch as empty. Flag missing or incomplete histories as
  coverage gaps.

## Collect evidence

- Track the repository, hash, date, and title for each commit in the window.
  Inspect stats or diffs when titles leave the outcome or relationship unclear.
- Use only commit evidence. Avoid inferring deployment, production availability,
  or successful validation. Count mirrored changes and merged work only once.

## Write the report

- Combine related contributions across repositories into one item per feature
  or outcome. Keep distinct results separate. Describe the final effect after
  revisions and reversions, without crediting superseded work.
- Start with the shared date range, each repository's revision, and any coverage
  gaps. If no commits qualify, report that only for the histories checked.
  Otherwise write one flat numbered list in the user's language.
- Usually give one sentence per capability, improvement, or fix. Omit minor
  implementation details and extra commentary unless requested.
