# Specification Readiness Review

Use this single review pass both at the end of spec authoring/updates and for
standalone read-only spec reviews. Recheck only affected areas after edits.

## 1. Establish the baseline

Inspect all in-scope spec files alongside the confirmed request, repository
rules, relevant source files, tests, configs, and analogous modules. In
standalone review mode, stay strictly read-only.

## 2. Check readiness dimensions

Evaluate only dimensions applicable to the spec's requested scope:

1. **Requirement traceability:** Every confirmed goal, constraint, and
   acceptance criterion maps to design and verification; flag unrequested scope
   creep.
2. **Internal consistency:** Terminology, interfaces, schemas, state transitions,
   ordering, and compatibility promises agree across sections/documents.
3. **Repository feasibility:** Referenced files, symbols, dependencies,
   migrations, and commands exist or are executable against current code. Flag
   decision-changing vagueness ("could", "A or B", "decide during
   implementation").
4. **State and failure boundaries:** Source of truth, valid/invalid transitions,
   commit points, partial failures, retries, idempotency, cancellation, and
   recovery have explicit dispositions where applicable.
5. **Test verifiability:** Acceptance criteria and high-risk invariants map to
   concrete, focused tests or manual checks using existing test infrastructure.

## 3. Check complexity and proportionality

A consistent spec can still be over-engineered. Challenge every material new
mechanism—including author-introduced ones (self-authored choices are not user
requirements):

- **Evidence for new mechanisms:** Does each added state, abstraction, config
  knob, retry, cache, or migration address a current requirement or concrete
  reachable failure path? Hypothetical future reuse or generic "for safety" is
  insufficient.
- **Ownership vs. reuse:** Check real semantics of existing storage, lifecycle,
  auth, or recovery paths before duplicating them; prefer one owner per fact.
  Conversely, do not force reuse when adaptation/coupling costs exceed a small
  local solution.
- **Proportionate safeguards:** Weigh the concrete failure impact against added
  branches, state, user friction, and false rejections. Keep essential auth,
  data-integrity, and high-impact side-effect protections; delete unnecessary
  defensive layers rather than complicating them.
- **Smallest complete alternative:** When a clearly simpler design preserves all
  required behavior and entry paths, propose or apply it—counting testing,
  migration, and operational costs, not just line count.

## 4. Report findings and verdict

Order findings by severity with exact spec location, repository evidence,
impact, and required fix or decision:

- **P1 (Blocking):** Permits materially wrong, unsafe, incompatible, or
  indeterminate implementation.
- **P2 (Material):** Significant design, failure-handling, or verification gap
  that does not invalidate the core direction.
- **P3 (Minor):** Localized clarity or non-blocking issue.

End with exactly one verdict: **READY**, **READY WITH NON-BLOCKING FINDINGS**,
or **BLOCKED** (any unresolved P1 or open decision). Summarize concrete
simplifications made (or why remaining complexity is necessary) and any residual
risks. Do not let confirmation alone override a **BLOCKED** verdict—resolve the
defect or explicitly record the scope/risk change first.
