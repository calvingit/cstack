---
name: cstack-project-setup
description: 仅当用户手动触发，要求建立或更新项目工程档案（PROFILE）、AGENTS.md、验证方法或 DESIGN.md 时使用。
disable-model-invocation: true
---

# cstack-project-setup · 项目工程基座维护

## 目标

统一维护项目级长期工程元文档：工程档案（`PROFILE`）、Agent 指令（`AGENTS.md`）、可重复验证方法（Verification Harness）与界面设计系统（`DESIGN.md`），避免多处写入冲突和信息重复。

共享不变量与产物约定见 `cstack-core`。

## 强制约束

- **只记录有仓库依据的稳定事实**；不存当前任务状态、进度或临时计划。
- **写入前展示检测依据与拟写差异，经用户确认后再写**；审查/建议模式保持只读。
- **单一权威，不复制正文**：`AGENTS.md` 只放高频规则与指向其他文档的指针；配置本身不授予提交或推送权限。

## 子任务路由（按需读取对应参考）

| 用户请求 | 参考文件 | 目标文件 |
| --- | --- | --- |
| 建立或更新项目工程档案（术语、验证入口、需求来源、ADR、任务约定） | [references/profile.md](references/profile.md) | 已有档案或 `.agents/profile.md` + `AGENTS.md` 指针 |
| 创建、审查或精简项目级 Agent 指令 | [references/agents-md.md](references/agents-md.md) | `AGENTS.md`（或子目录 `AGENTS.md`） |
| 盘点、建立或修复可重复的项目验证方法 / 本地验证 Skill | [references/verification.md](references/verification.md) | 已有验证文档或 `.agents/skills/verify-<scope>/SKILL.md` |
| 从现有代码扫描或从零起草界面设计系统文档 | [references/design-md.md](references/design-md.md) | `DESIGN.md`（或 `PROFILE` 指定路径） |

若一次请求涉及多项（如新建 `DESIGN.md` 并登记到 `PROFILE`），按顺序完成并同步更新指针，不再要求用户二次触发。

## 停止与报告

- 报告变更项、依据来源、校验或试运行结果（未运行明确标未验证）、以及未解决冲突。
- 完成后重读改动并检查 diff；不擅自提交或推送。
