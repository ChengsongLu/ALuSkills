---
name: write-technical-spec
description: Create, update, or review a grounded technical specification before implementing complex or high-risk changes. Use when requested or when changes involve interacting contracts, state transitions, persistence, migrations, concurrency, security, or recovery boundaries; skip localized low-risk changes.
---

# Write Technical Spec

Author, update, or review a concise, implementation-ready technical
specification grounded in current repository code.

## Modes

- **Create / Update:** Investigate current code, tests, contracts, and analogous
  modules first, then write or revise the spec within authorized scope. When
  updating an existing spec, verify it belongs to the same design effort and
  preserve confirmed decisions.
- **Review (read-only):** Inspect an existing spec for implementation readiness
  using [references/readiness-review.md](references/readiness-review.md). Do not
  edit specs, source code, or repository files unless remediation is explicitly
  requested.

If repository facts leave a decision open that changes contracts, scope, data,
state, security, compatibility, or acceptance criteria, explain the impact and
ask the user before locking it in. Decide reversible local implementation
details directly without adding approval gates.

## Default layout

Use the user- or repository-specified path when given; otherwise write under
project-root `.write-technical-spec/`:

```text
.write-technical-spec/
└── YYYY_MM_DD_<feature>_NNN/
    ├── design.md        # Default single-file spec (decisions, flows, plan, validation)
    ├── flow.md          # Optional: only when requested or core flows need a standalone view
    └── implement.md     # Optional: only when multi-phase execution warrants a separate plan
```

- Default to a **single `design.md`**. Split into `flow.md` or `implement.md`
  only when requested or genuinely clearer; never split just to match a
  template.
- Start `NNN` at `000` for each independent spec; never overwrite an existing
  spec. Never modify `.gitignore` or stage spec files unless explicitly asked.
- Treat completed specs as historical snapshots—do not batch-rewrite old specs
  when conventions change. When a spec conflicts with current code/tests, code
  and tests are authoritative.

## What `design.md` should cover

Match the repository's documentation language and conventions. Omit inapplicable
sections and avoid speculative file inventories or test boilerplate.

- **Context, goals, scope, and non-goals**
- **Current state and module boundaries** (verified against real paths/symbols)
- **Core flow, data model, and state transitions** (use short Mermaid diagrams
  only when they clarify branches, commit points, or failure/recovery paths)
- **Contracts and compatibility** (public interfaces, configs, migrations,
  rollout/rollback)
- **Invariants and failure boundaries** (security, privacy, concurrency,
  idempotency, partial failures, retries, side effects—state the invariant and
  the sequence that enforces it)
- **Key tradeoffs and open risks**
- **Concise implementation steps and validation strategy** (ordered changes and
  focused checks for acceptance criteria and critical failure boundaries)

If `flow.md` is requested, focus it on high-level Mermaid core/subflows, branch
triggers, and failure/recovery paths without duplicating schemas or detailed
implementation steps. If `implement.md` is warranted, move ordered execution
phases, exact file/schema changes, and verification commands there and link it
from `design.md`.

## Final readiness check and delivery

Before delivering any new or updated spec, run a single pass of
[references/readiness-review.md](references/readiness-review.md), including its
complexity and proportionality check. Fix ordinary wording, omissions, and local
over-engineering directly; ask only before changing confirmed scope, contracts,
or product decisions.

Deliver a brief summary, the readiness verdict, any remaining blockers, and
links to the spec files. Authoring a spec does not itself authorize coding—stop
after delivery unless implementation was also authorized.
