# CStack 产物类型与字段

本文件定义 6 类可按需启用的权威产物。不规定文件名或模板——产物可以是会话记录、Markdown 文件、issue 或 PR 描述。

## 6 类权威产物

| 层 | 产物 | 回答的问题 | 唯一写入者 | 主要消费方 |
| --- | --- | --- | --- | --- |
| 项目基座 | `PROFILE` | 这个项目长期怎么运作？ | `cstack-project-setup` | 所有 Skill |
| 需求契约 | `DECISIONS` | 哪些需求选择已由用户确认？ | `cstack-clarify` | `cstack-specify` |
| 需求契约 | `SPEC` | 要做什么，怎么算完成？ | `cstack-specify` | `cstack-design` / `cstack-slice` / `cstack-implement` / `cstack-verify` / `cstack-review` |
| 交付计划 | `TECH` | 哪些共享或难以撤回的技术选择已定？ | `cstack-design` | `cstack-slice` / `cstack-implement` / `cstack-verify` / `cstack-review` |
| 交付计划 | `SLICES` | 怎么分步交付，谁阻塞谁？ | `cstack-slice`（`cstack-orchestrate` 仅追加修正切片） | `cstack-implement` / `cstack-verify` / `cstack-orchestrate` |
| 结果 | `EVIDENCE` | 实际做到什么程度？ | `cstack-verify` | `cstack-review` / `cstack-ship` |

- `ADR` 是 `TECH` 中跨任务成立的 `D#` 的长期形态；提升为 ADR 后，`TECH` 保留 `D#` 与一行摘要链接。
- `DESIGN.md`（界面设计系统）与 `AGENTS.md`（项目指令入口）均由 `cstack-project-setup` 统一维护，不另立第 7 类产物。

## 最小字段

- **`PROFILE`**：术语表/领域模型位置、验证入口、需求权威来源、ADR 位置、任务文档约定、界面设计系统位置（可选）。只存稳定事实，不存任务状态。
- **`DECISIONS`**：`C#`、问题、选择、理由、可观察结果、确认来源、未决项（保留，不用假设填平）。
- **`SPEC`**：Goal / Scope / Out of scope、`R#`（可追溯来源）、`AC#`（前置/动作/可判定结果/必要失败情形）、Acceptance Seam（公开观察面）、约束、未决项。
- **`TECH`**：`D#`、依据（`R#`/`AC#` 或代码 `file:line`）、备选、权衡、恢复/迁移、Verification Seam（技术检查层）。
- **`SLICES`**：`S#`、交付行为（端到端纵向）、`covers`（`R#`/`AC#`/`D#`）、`blocked-by`（真实阻塞或“无”）、本地 AC（`S#-AC#`）、约束、`fixes`（仅修正切片）。
- **`EVIDENCE`**：粒度为**一份交付候选一份**。含逐条 `AC#` 结论（`PASS`/`FAIL`/`NOT VERIFIED`）、候选（HEAD/提交范围 + 工作树状态）、方法、环境、执行者、覆盖限制、证据位置。

## ID 与变化规则

- `C#`、`R#`、`AC#`、`D#`、`S#`、`S#-AC#` 各自独立编号；下游按 ID 引用，不复制正文。
- 需求变改 `DECISIONS`/`SPEC`，设计变改 `TECH`，拆分变改 `SLICES`，候选或环境变重判受影响的 `EVIDENCE`。
- 产物可以按需省略（如 L1 任务直接按会话契约执行），但省略不等于可以凭空假设。
