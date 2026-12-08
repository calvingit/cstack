---
name: cstack-core
description: 仅当用户手动触发，或任务需要读取共享判断约束、产物字段、共享判据或角色边界时使用。
disable-model-invocation: true
---

# cstack-core · 共享内核

## 定位

本 Skill 是 `cstack` 插件的**唯一共享来源**，集中定义跨 Skill 共用的不变量、产物字段、共享判据与角色边界。本 Skill 只提供参考，不执行任务、不写产物、不改代码，读取本身不扩大任何权限。

## 文档索引

| 文档 | 何时读 | 内容 |
| --- | --- | --- |
| [PRINCIPLES.md](PRINCIPLES.md) | 确认范围、认知、授权、证据、风险分级与收尾不变量时 | 共享不变量与 **L1 / L2 / L3 风险分级收尾规则** |
| [ARTIFACTS.md](ARTIFACTS.md) | 读写产物、对齐字段或 ID 约定、处理变更重判时 | `PROFILE` / `DECISIONS` / `SPEC` / `TECH` / `SLICES` / `EVIDENCE` 唯一写入者与字段 |
| [CRITERIA.md](CRITERIA.md) | 判断证据层级、可比基线、测试有效性或问题分级时 | 5 级证明层级、可比基线、测试有效性、`P0`–`P3` 与处置档 |
| [ROLES.md](ROLES.md) | 决定是否派发子代理或界定执行者边界时 | 4 个核心角色（Explorer / Implementer / Verifier / Reviewer）与 Orchestrator 契约 |

## 使用规则

- 按当前任务需要读取对应文档，无需整份加载。
- 读取本目录不改变调用方的职责、授权或完成条件。
