---
name: review-code-changes
description: Review a requested code diff for logic, correctness, and adversarial failure risks, or fix identified findings when explicitly authorized. Skip routine implementation self-checks and whole-codebase audits.
---

# Review Code Changes

Inspect changed code against its contract and adversarial failure modes. Report
evidence-backed findings and keep repository files read-only during review.

## Modes

- **Review (default, read-only):** Report findings in the conversation. Only
  write a Markdown report file if the user asks for one (use the requested path,
  or `.review-code-changes/<slug>.md` if unspecified; never modify `.gitignore`
  or stage it unless asked).
- **Remediation:** Only when the user explicitly asks to fix specific findings.
  Read [references/remediation.md](references/remediation.md) before editing
  code.

Keep scope focused on logic, correctness, reliability, security, compatibility,
tests, and doc impact in the changed code—not PR approval, CI management, or
repo-wide audits.

## Establish the baseline

1. Read applicable repository instructions.
2. Check Git status and diff stats to fix the exact paths under review. Use the
   requested comparison base without silently substituting another.
3. Read the diff together with relevant requirements/specs, direct callers,
   direct dependencies, and affected tests. Preserve unrelated working-tree
   changes.
4. Judge risk by changed contracts, state, persistence, concurrency, security,
   and external side effects—not file count. For high-risk diffs, track coverage
   in memory across entry contracts, state ownership, persistence/side effects,
   failure/retry/cancellation paths, and tests so no critical path is skipped.

## Review in two passes

**Pass 1 — Contract and structure:** Verify the change actually solves the
stated problem and stays consistent with requirements, module ownership, public
interfaces, state/persistence ownership, migrations, compatibility, and docs.

**Pass 2 — Adversarial behavior:** Drop the happy-path assumption and probe
applicable failure conditions:
- failure of any important `await`, commit, write, or external call;
- partial effects committed before a later failure;
- auxiliary work (logging, metrics, cleanup, sync) failing after the core commit;
- stale snapshots or races overwriting newer state;
- cancellation before the first event, mid-stream, or near completion;
- retries, recovery, concurrency, and at-least-once delivery duplicating effects;
- process restart in an intermediate state;
- sensitive data escaping into responses, logs, files, or diagnostics.

Small low-risk diffs may combine both passes without skipping applicable
adversarial checks. Treat passing tests as evidence, not proof: check whether
assertions verify the real contract, mocks preserve real failure behavior, and
state/side-effect changes test failure injection, duplicates, and recovery.

## Classify and deliver

Use one severity scale (or the repository's required vocabulary):

- **Critical:** Data loss, security exposure, outage, or dangerous repeated
  side effects.
- **High:** Major functional bug, broken contract, or inconsistent state.
- **Medium:** Localized or recoverable incorrect behavior.
- **Low:** Concrete maintainability, doc, or minor UX issue.

Separate **confirmed defects** from **validation gaps** and **residual risks**.
Do not report speculation, style preferences, or concerns without a plausible
trigger as findings.

Lead with findings ordered by severity. For each, include: title, file and tight
line range, severity, code evidence, concrete trigger and consequence, and a
focused fix direction. Follow with validation performed/not performed, coverage
limits, and residual risks. If no finding meets the evidence bar, say so plainly
while noting any real verification gaps.
