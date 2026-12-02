---
name: codebase-handbook
description: Use an existing Markdown codebase handbook to orient in a repository or assess whether code changes affect documented architecture and behavior. Also initialize, update, or audit a handbook when requested; skip unrelated or localized mechanical edits.
---

# Codebase Handbook

Maintain a concise, evidence-grounded Markdown handbook explaining the
repository's architecture, core flows, state ownership, failure boundaries, and
change risks. Focus on the mental model that cannot be guessed from file names
alone, so both humans (in an IDE, Git host, or Markdown viewer) and Agents can
orient quickly without drowning in stale file catalogs.

## Layout

Store all handbook files under the project-root `.codebase-handbook/`:

```text
.codebase-handbook/
├── index.md              # System overview, domain/module map, reading paths, open gaps
├── preferences.md        # Optional user-maintained scope and conventions (read-only)
└── <module>.md           # Or <domain>/<module>.md for multi-domain repositories
```

- Small or single-domain repositories can keep module chapters flat; multi-domain
  repositories group module chapters under domain directories and mirror that
  grouping in `index.md`.
- Keep all chapters inside `.codebase-handbook/` using relative links; never
  follow symlinks outside it.
- Do not generate HTML, YAML manifests, or build caches. Keep Markdown as the
  single source of truth.
- Match the language of maintained repository docs or the user's request.

## Workflows

Choose the workflow from the request and repository state:

- **Navigate (read-only):** Start from `index.md` and read only the relevant
  chapters. Treat the handbook as a map, not proof: recheck current source,
  callers, registration, and tests before making behavior-sensitive claims or
  code edits. Report material gaps without editing the handbook.
- **Initialize (explicit request only):** If no handbook exists during ordinary
  work, continue the underlying task without proposing initialization. When
  requested, discover tracked responsibilities, flows, state owners, and
  contracts; explain the planned scope and exclusions; write `index.md` and a
  representative module chapter first to calibrate depth, then cover the agreed
  modules. Keep unfinished chapters clearly marked as draft and list gaps in
  `index.md`.
- **Assess or update after code changes:** Inspect the relevant diff (working
  tree, commit range, or branch merge base) against documented modules. A path
  match is a reason to inspect, not to rewrite. If nothing durable changed,
  report no update needed. If invoked implicitly without update authorization,
  report the concrete impact and ask before writing. When updating, edit
  affected sections in place and refresh `index.md` if modules or gaps changed.
- **Audit or restructure:** An audit is read-only unless edits are authorized.
  Compare current code with documented responsibilities, flows, links, and entry
  paths; flag stale claims, broken links, duplication, and missing coverage.

For drafting, updating, or auditing chapter prose, read
[references/writing-guide.md](references/writing-guide.md).

## Boundaries

- Write only inside `.codebase-handbook/`. Source code, tests, ordinary docs,
  and Agent instructions are read-only evidence. Never modify `.gitignore`, add
  hooks, or stage handbook files unless explicitly asked.
- Inspect tracked files by default; exclude dependencies, generated files,
  binaries, and caches. Never record secrets or private runtime data.
- Never edit `preferences.md`, `Maintainer notes` sections, or blocks between
  `<!-- codebase-handbook:preserve:start -->` and
  `<!-- codebase-handbook:preserve:end -->`. If protected content conflicts with
  current code, preserve it and flag the conflict.
- Preserve unrelated edits and valid existing handbook structure. During local
  updates, do not rewrite an entire legacy handbook merely to match new layout
  conventions; report broader restructuring opportunities instead.

## Finish

Verify relative links and referenced entry paths in every file you wrote or
edited. Report changed chapters, verified-unchanged areas, remaining gaps or
uncertainties, and note explicitly that the handbook is a point-in-time map
requiring current source checks before code edits.
