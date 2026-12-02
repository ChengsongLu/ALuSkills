# Writing and Reviewing Handbook Chapters

## Write for mental models, not file catalogs

Explain each module from current implementation, configuration, and test
evidence. Open with its purpose and central mechanism, then cover only the
applicable questions:

- **Responsibility & entry:** What does this module own, and what invokes or
  consumes it?
- **Main flow & branches:** How does execution or state progress, and what
  conditions choose materially different paths?
- **State & ownership:** What data does it read, retain, replace, or publish,
  and who is the source of truth?
- **Commit, failure & recovery:** Where does work commit or terminate, what
  survives failure or cancellation, and what is safe to retry?
- **Change boundaries:** Which invariants, contracts, or couplings are easy to
  break when editing this module?

Use these questions to catch omissions, not as mandatory headings. Omit sections
that do not apply.

## Keep entries compact and navigable

- Put a brief `Key entry points` list (typically 2–6 stable repository-relative
  paths and key symbols, e.g. `src/auth/service.py — AuthService.verify()`) near
  the top of each chapter. Do not enumerate every helper, caller, or test file,
  and avoid durable line numbers.
- State clearly in `index.md` that entry paths are a starting map and that
  current callers, registrations, and tests must be searched in source before
  editing.
- In `index.md`, provide a short system overview, a domain/module map with
  one-line purposes, recommended reading paths, and known gaps or draft modules.

## Express concisely with visuals

Choose the clearest compact representation instead of long prose:

- **Execution or state flow:** Small standard Mermaid diagram (`flowchart`,
  `sequenceDiagram`, `stateDiagram-v2`, `classDiagram`, `erDiagram`) or plain
  text arrows labeling branches, commit points, and end conditions.
- **Component or scenario differences:** Short comparison table with concrete
  conditions and outcomes (no paragraphs inside cells).
- **Directory or ownership layout:** Compact annotated tree.
- **Single rule or constraint:** One direct sentence.

Do not repeat a diagram or table row by row in prose. Keep Mermaid diagrams
standard (no init directives, click handlers, or external images) so they render
cleanly across IDEs and Git hosts. Never drop safety, permission, concurrency,
or recovery conditions just to make text shorter.

## Evidence discipline and in-place updates

- Separate verified current behavior, documented intent, inference, and
  uncertainty. When code and docs or tests disagree, report the discrepancy and
  its practical impact rather than guessing which one is right.
- Keep each fact's main explanation in one chapter and link to it elsewhere
  rather than duplicating it.
- When updating a chapter, revise existing sections in place and remove
  verified-obsolete claims instead of appending patch chronologies.
- Mark a chapter complete only after checking its claims against current source
  and tests—never from file names, symbol lists, or docstrings alone.
