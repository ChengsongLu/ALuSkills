# Remediating Review Findings

## Decide what to change

Recheck findings against current code. Report stale or already resolved items
without editing. Leave excluded and unrelated changes alone.

Make local, reversible improvements within scope. If a fix needs a user
decision or wider authorization, leave that part untouched. Explain what
is needed and why, then continue with independent fixes.

## Fix and simplify

Choose the simplest complete fix for the root cause. Include affected callers,
tests, and docs within scope. Before editing, check how the fix handles
untrusted input, permission failures, partial writes, and concurrent calls
where relevant.

Remove redundant branches, layers, or tests when the remaining code preserves
intended behavior and coverage. Check callers, stored data, and external
contracts before dropping compatibility or recovery logic.

Show that the original failure no longer occurs. Exercise relevant failure
paths and add regression coverage where it is missing. Never weaken valid
assertions or change production behavior to satisfy a stale test.

## Re-review independently

After verification, reassess the combined final diff across all affected
repositories using both review passes. Revisit existing behavior that shares
changed state, trust boundaries, or assumptions. Check for regressions,
unrelated edits, and documentation drift even when tests pass.

Correct any new defect introduced by the fix, rerun affected checks, and
review again. Report evidence for each fix and the fresh review outcome.
List excluded and out-of-scope findings separately.
