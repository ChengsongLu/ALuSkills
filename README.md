# ALuSkills

**English** | [简体中文](README.zh-CN.md)

Independent, zero-dependency Agent Skills for software development—covering
proposal review, requirement clarification, technical design, codebase
documentation, code review, Git commits, and weekly reports.

Use any Skill on its own in natural language; no fixed sequence or external
runtime dependencies are required.

## Skills

Click a Skill name to view its full instructions. Each Skill is loaded on demand
rather than acting as an always-on global rule.

| Skill | Use it for | Output |
| --- | --- | --- |
| [`reason-from-evidence`](skills/reason-from-evidence/SKILL.md) | Evaluating technical proposals, tradeoffs, or challenged conclusions without reflexive agreement or forced opposition | Grounded judgment and reasons |
| [`clarify-development-request`](skills/clarify-development-request/SKILL.md) | Aligning on goals, scope, behavior, and acceptance one key decision at a time before coding | Agreed requirements (optional brief) |
| [`write-technical-spec`](skills/write-technical-spec/SKILL.md) | Creating, updating, or reviewing grounded specs for complex or high-risk changes, with a readiness and complexity check | `design.md` (optional `flow.md` / `implement.md`) |
| [`codebase-handbook`](skills/codebase-handbook/SKILL.md) | Navigating repositories and maintaining concise Markdown architecture handbooks | `.codebase-handbook/` Markdown docs |
| [`review-code-changes`](skills/review-code-changes/SKILL.md) | Adversarial diff review for correctness and failure risks, plus re-reviewed remediation when authorized | Review findings; authorized fixes |
| [`commit-changes`](skills/commit-changes/SKILL.md) | Staging authorized changes and writing clear, accurate Git commit messages | Git commit |
| [`write-weekly-report`](skills/write-weekly-report/SKILL.md) | Summarizing a week's Git commits (default: since last Friday 18:30) into a flat numbered report | Weekly report |

## Install and update

Requires Node.js and `npx`.

```bash
# List available Skills
npx skills add ChengsongLu/ALuSkills --list

# Install all Skills globally
npx skills add ChengsongLu/ALuSkills --skill '*' --global

# Install one Skill for a specific agent (e.g. codex, claude-code, cursor)
npx skills add ChengsongLu/ALuSkills \
  --skill review-code-changes --global --agent codex --yes
```

Update globally installed ALuSkills:

```bash
npx skills update --global \
  reason-from-evidence \
  clarify-development-request \
  write-technical-spec \
  codebase-handbook \
  review-code-changes \
  commit-changes \
  write-weekly-report
```

Verify installation with `npx skills list --global`, then restart the agent or
open a new session.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for structure and validation rules, and
[SECURITY.md](SECURITY.md) for reporting vulnerabilities.

## License

[Apache License 2.0](LICENSE) © 2026 Chengsong Lu
