# Remediating Review Findings

Read this only after the user explicitly authorizes fixing review findings.

## 1. Lock scope and revalidate findings

1. Identify the exact set of findings authorized by the user; do not silently
   fix excluded findings or mark them resolved/deferred.
2. Re-check each finding against current code (never rely on stale line
   numbers). If a finding was inaccurate or already resolved, report that
   instead of changing code to match the old review.
3. If fixing a finding exposes an unresolved product/architecture decision or
   requires expanding the authorized write scope, stop before editing that part,
   explain the dependency, and ask the user.

## 2. Adversarially check the fix design first

Before editing, design the smallest root-cause fix and challenge it as an
attacker, failing dependency, and concurrent caller:

- trust boundaries, auth, validation, escaping, canonicalization, and secret
  leakage;
- privilege expansion, insecure defaults, fail-open paths, or bypassed controls;
- partial failure, rollback, retries, duplicate execution, races, stale state,
  and exception ordering;
- compatibility regressions that let callers skip validation or fall back
  unsafely.

Prefer a narrow change that preserves existing invariants. Plan negative tests
(or static evidence) for credible abuse and failure paths—not only the happy
path.

## 3. Implement and validate

- Fix the root cause and directly affected callers, shared state, tests, and
  docs within authorized scope; report unrelated pre-existing issues without
  editing them.
- Run validation proportional to risk: reproduce or prove the original defect
  is fixed, and exercise related failure, concurrency, duplicate-execution, and
  compatibility boundaries.
- Never weaken valid test assertions or distort production code to satisfy a
  stale test.

## 4. Perform a fresh independent re-review

After implementing and running tests, discard prior assumptions and review the
final combined diff with the main workflow's contract and adversarial lenses:

- **Remediation-diff review:** Inspect the new changes for regressions,
  exception-order bugs, repeated side effects, security holes, unrelated edits,
  and doc drift.
- **Impact check:** Revisit original capabilities wherever the fix changed
  shared invariants, trust boundaries, or assumptions.

Treat any credible issue introduced by the fix as an active finding: fix it,
re-run affected validation, and re-review the updated diff. Do not close while a
remediation-caused defect remains, and do not substitute passing tests for this
review.

## 5. Deliver

Report per authorized finding: actual change made, evidence fixing the original
defect, fix-risk validation, fresh re-review outcome, and any unverified areas
or residual risks. List excluded and newly discovered out-of-scope findings
separately. If the user asked to update a saved Markdown review file, record
only verified statuses and evidence there.
