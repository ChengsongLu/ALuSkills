# ALuSkills

[English](README.md) | **简体中文**

独立、零外部依赖的软件开发 Agent Skills，覆盖方案评估、需求澄清、技术设计、
代码库手册、代码审查、Git 提交和周报汇总。

每个 Skill 都可单独使用，直接用自然语言触发即可，无需固定顺序或额外运行依赖。

## Skills

点击名称查看完整说明。以下 Skill 均按需触发，不是常驻生效的全局规则。

| Skill | 适用场景 | 主要产物 |
| --- | --- | --- |
| [`reason-from-evidence`](skills/reason-from-evidence/SKILL.md) | 评估技术方案、设计取舍或被质疑的结论，避免盲目附和与刻意唱反调 | 判断结论与依据 |
| [`clarify-development-request`](skills/clarify-development-request/SKILL.md) | 编码前结合仓库事实逐项对齐目标、范围、行为与验收标准 | 共识结论（可选简报文件） |
| [`write-technical-spec`](skills/write-technical-spec/SKILL.md) | 为复杂或高风险改造编写、更新和审查技术规格，并做就绪度与复杂度复查 | `design.md`（按需 `flow.md` / `implement.md`） |
| [`codebase-handbook`](skills/codebase-handbook/SKILL.md) | 导航代码库并维护简洁的纯 Markdown 架构手册 | `.codebase-handbook/` Markdown 文档 |
| [`review-code-changes`](skills/review-code-changes/SKILL.md) | 对代码 diff 做对抗式逻辑与故障审查，并在授权后修复与独立复审 | 审查结论；授权后的修复 |
| [`commit-changes`](skills/commit-changes/SKILL.md) | 按授权范围暂存变更并生成准确清晰的 Git 提交说明 | Git 提交 |
| [`write-weekly-report`](skills/write-weekly-report/SKILL.md) | 汇总一周 Git 提交（默认自上周五 18:30 起）为简洁编号周报 | 周报 |

## 安装与更新

需要 Node.js 和 `npx`。

```bash
# 查看可用 Skills
npx skills add ChengsongLu/ALuSkills --list

# 全局安装全部 Skills
npx skills add ChengsongLu/ALuSkills --skill '*' --global

# 为指定 Agent 安装单个 Skill（常用如 codex、claude-code、cursor）
npx skills add ChengsongLu/ALuSkills \
  --skill review-code-changes --global --agent codex --yes
```

更新已全局安装的 ALuSkills：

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

可用 `npx skills list --global` 验证安装；安装或更新后请重启 Agent 或新建会话。

## 参与贡献

目录结构与校验要求见 [CONTRIBUTING.md](CONTRIBUTING.md)；安全漏洞报告方式见
[SECURITY.md](SECURITY.md)。

## 开源协议

[Apache License 2.0](LICENSE) © 2026 Chengsong Lu
