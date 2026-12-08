---
name: gitlab-git-flow
description: 当在 GitLab 协作流中要写提交信息、原子拆分提交、把特性分支变基到目标分支，或把大改动拆成小 MR 链时使用。
---

# gitlab-git-flow · GitLab 提交、变基与 MR 链拆分

## 目标

整理干净、可独立评审的 Git 历史：写清“为什么”的原子提交、不丢目标分支改动的安全变基、以及中间态可用的链式 MR。

命令陷阱与写操作安全约束见 `gitlab-core`（`CLI-TRAPS.md`、`SAFETY.md`）。

## 强制约束

- **默认不提交、不推送、不强推、不建 MR**：生成方案/信息或整理本地分支均不等于推送或平台写操作授权。
- **项目既有约定优先**：写提交前先看 `git log --oneline -20`。
- **绝不静默丢弃目标分支改动，也不产生无法编译/测试的中间态**。

## 场景路由（按需读取对应指南）

| 场景 | 参考指南 | 核心原则 |
| --- | --- | --- |
| 写提交信息 / 把改动拆成原子提交 | [references/commit.md](references/commit.md) | 一提交一件事，标题祈使句讲行为，正文讲“为什么”，关联 issue 用完整 URL |
| 特性分支变基到前进的 `release` / 主干分支 | [references/rebase.md](references/rebase.md) | 确认目标分支 → 无副作用冲突预检 → 两侧意图共存 → `range-diff` 核对 → 仅确认后 `--force-with-lease` |
| 大改动拆成可独立评审的小 MR 链 | [references/stack.md](references/stack.md) | 按可独立描述切层，每层独立编译测试通过，链尾 `git diff` 与原分支一致，按顺序建 MR 链 |
