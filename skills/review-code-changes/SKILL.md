---
name: review-code-changes
description: Review a diff or pending changes in one or more repositories for correctness, consistency, simplicity, and failure risks. Fix findings when explicitly authorized. Skip routine self-checks, whole-codebase audits, PR approval, and CI management.
---

# Review Code Changes

## Scope and authorization

- **Review** is read-only by default. Report in the conversation. Write a report
  only on request, at the specified path or `.review-code-changes/<slug>.md`.
  Leave staging and `.gitignore` untouched unless asked.
- **Review and fix** covers confirmed defects and behavior-preserving
  simplifications within scope. Honor exclusions. No separate approval is
  needed for each fix. Read [the repair guide](references/remediation.md)
  before editing.

In each requested repository, read the applicable instructions, check the branch
and status, and inspect the diff for the requested paths and comparison base.
When asked for all local changes, include staged, unstaged, and untracked files.
Preserve unrelated work.

Resolve questions using requirements, code, contracts, and project conventions.
Make routine technical choices independently. When evidence is insufficient,
defer to the user only for material decisions about product behavior, authorized
scope, compatibility, acceptance criteria, or costly architectural trade-offs.

## Review in two passes

**1. Contracts and simplicity.** Trace changed behavior through callers and
dependencies, including across repositories. Check requirements, ownership of
state and persistence, migrations, compatibility, tests, and docs. Compare what
producers send with what consumers expect, including defaults and failures.

Look for duplicated logic, validation, or tests. Prefer existing patterns for
shared behavior and preserve meaningful differences. Challenge abstractions,
fallbacks, and guards that lack a current requirement or credible risk. Avoid
adding state or recovery logic for unlikely, low-impact failures. Preserve
protections for access, data integrity, and high-impact side effects.

**2. Adversarial behavior.** Probe plausible failures on each critical path.
Small, low-risk changes can combine both passes.

- An `await`, write, commit, or external call fails before or after a side effect.
- Logging, cleanup, or synchronization fails after the core operation succeeds.
- Races or stale snapshots overwrite newer state.
- Cancellation, restart, retries, or repeated delivery leave state inconsistent
  or duplicate effects.
- Untrusted input or a failed check bypasses access controls.
- Sensitive data escapes through responses, logs, files, or diagnostics.

Check that tests assert observable behavior and mocks reflect how real
dependencies fail, retry, and recover.

## Verify the final changes

Complete required checks even when no defects surface. Reuse valid results and
run focused tests to fill gaps. When requested or when tests alone cannot
establish the outcome, call the real interface, verify the service interaction,
or exercise the affected flow in a browser. Check the observable result.
Follow project rules and keep external side effects within explicit authorization.

## Report findings and readiness

Lead with findings in severity order. Use the repository's scale or these defaults.

- **Critical** — data loss, security exposure, outage, or dangerous repeated effects.
- **High** — major malfunction, broken contract, or inconsistent state.
- **Medium** — localized or recoverable incorrect behavior.
- **Low** — concrete maintenance, documentation, or minor UX issue.

Give the file and lines, evidence, trigger, impact, and proposed or applied fix.
Omit speculation and style preferences. If no issues remain, say so. Separate
pending decisions and residual risks from defects. Distinguish automated tests,
live calls, and UI checks. Explain any missing required checks and their impact.

For pre-commit reviews, state whether the final diff is ready. Required checks
must pass and any issue or decision affecting correctness or acceptance must
be resolved. Optional polish need not block. A commit and a push each require
explicit authorization. Honor existing approvals and repository rules.
