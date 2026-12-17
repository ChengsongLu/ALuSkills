# ALuSkills

[English](README.md) | **简体中文**

独立、零外部依赖的软件开发 Agent Skills，覆盖方案评估、需求澄清、技术设计、
代码库手册、问题排查与修复、代码审查、Git 提交和周报汇总。

每个 Skill 都可单独使用，直接用自然语言触发即可，无需固定顺序或额外运行依赖。

## Skills

点击名称查看完整说明。以下 Skill 均按需触发，不是常驻生效的全局规则。

| Skill | 适用场景 | 主要产物 |
| --- | --- | --- |
| [`reason-from-evidence`](skills/reason-from-evidence/SKILL.md) | 评估技术方案、设计取舍或被质疑的结论，避免盲目附和与刻意唱反调 | 判断结论与依据 |
| [`clarify-development-request`](skills/clarify-development-request/SKILL.md) | 编码前结合仓库事实逐项对齐目标、范围、行为与验收标准 | 共识结论（可选简报文件） |
| [`write-technical-spec`](skills/write-technical-spec/SKILL.md) | 为复杂或高风险改造编写、更新和审查技术规格，并做就绪度与复杂度复查 | `design.md`（按需 `flow.md` / `implement.md`） |
| [`codebase-handbook`](skills/codebase-handbook/SKILL.md) | 导航代码库并维护简洁的纯 Markdown 架构手册 | `.codebase-handbook/` Markdown 文档 |
| [`diagnose-and-fix`](skills/diagnose-and-fix/SKILL.md) | 从异常现象追查根因，默认只排查，获授权后修复并验证 | 诊断依据、修复方案或实际验证结果 |
| [`review-code-changes`](skills/review-code-changes/SKILL.md) | 检查单仓库或跨仓库改动的正确性、简洁性和故障风险。“审查并修复”包含修复、精简和独立复审 | 审查结论、验证结果及是否可提交 |
| [`commit-changes`](skills/commit-changes/SKILL.md) | 按授权范围逐仓库提交，仅在明确要求时推送 | 各仓库的提交和推送结果 |
| [`write-weekly-report`](skills/write-weekly-report/SKILL.md) | 按功能和成果合并单个或多个仓库的一周提交，默认自上周五 18:30 起 | 一份编号周报 |

## 安装与更新

需要 Node.js 和 `npx`。

```bash
# 查看可用 Skills
npx skills add ChengsongLu/ALuSkills --list

# 全局安装全部 Skills
npx skills add ChengsongLu/ALuSkills --skill '*' --global

# 为指定 Agent 安装单个 Skill（常用如 codex、claude-code、cursor）
npx skills add ChengsongLu/ALuSkills \
  --skill diagnose-and-fix --global --agent codex --yes
```

新增 Skill 用 `add` 安装。更新全局安装的 ALuSkills 时，只保留已安装的名称。

```bash
npx skills update --global \
  reason-from-evidence \
  clarify-development-request \
  write-technical-spec \
  codebase-handbook \
  diagnose-and-fix \
  review-code-changes \
  commit-changes \
  write-weekly-report
```

可用 `npx skills list --global` 验证安装；安装或更新后请重启 Agent 或新建会话。

## 参与贡献

目录结构与校验要求见 [CONTRIBUTING.md](CONTRIBUTING.md)；安全漏洞报告方式见
[SECURITY.md](SECURITY.md)。

## 开源协议

[Apache License 2.0](LICENSE) © 2026 Chengsong Lu
