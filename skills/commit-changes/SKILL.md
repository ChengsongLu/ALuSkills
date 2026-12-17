---
name: commit-changes
description: Stage and commit requested changes in one or more repositories, then push if explicitly requested. Skip readiness assessments, standalone pushes, merges, and pull requests.
---

# Commit Changes

## Determine the scope

- Commit only on request. Use the requested repositories, defaulting to the
  current one. In each, read local instructions and inspect the branch, staged
  and unstaged diffs, and untracked files before staging.
- “Commit everything” covers all uncommitted changes in scope. Otherwise isolate
  the authorized changes and preserve unrelated work, including staged changes.
  Ask only if scope or ownership remains unclear.
- Flag suspected secrets or unintended local and generated files before staging.
  Leave them out until resolved. Verify the actual commit contents against the
  authorized changes, including any pre-staged files.

## Write the message

- Follow the user's and repository's message conventions. Otherwise match the
  language of recent commits. Use consistent feature names across repositories
  and describe each repository's own contribution.
- Do not add `Co-Authored-By` or tool-attribution trailers unless the user or
  repository requires them.
- State the main outcome in the title. A self-contained local change can use
  just the title. For multiple topics, cross-module behavior, deployment, or
  external contract changes, add a blank line and a body.
- Group significant changes by feature or module and explain their purpose
  or effect. Skip file lists and step-by-step accounts. Include relevant
  compatibility impacts, upgrade steps, and known limitations.
- Report validation only when actually run, with its result.

## Commit and report

- Follow each repository's approval rules. By default, show complete messages
  and files grouped by repository for one confirmation. Honor existing approvals
  and direct commit authorization. Preserve approved messages exactly.
- Commit separately in each repository with authorized changes. Keep hooks
  enabled unless explicitly asked to skip them. If a hook fails or changes
  files, inspect the result and recheck the affected changes before proceeding.
- Push only on explicit request, using the user's specified method. Before
  running it, verify the actual repositories, branches, remotes, and outgoing
  commits. Hold any push that exceeds authorization or depends on a failed
  commit. Never force-push a shared branch.
- Report each repository's commit hash, title, and remaining changes. Verify
  and report each push against the intended remote branch and commit. On
  partial failure, distinguish failed, unverified, and skipped operations.
