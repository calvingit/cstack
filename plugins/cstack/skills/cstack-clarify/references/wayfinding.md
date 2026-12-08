# 跨会话大工程地图模式（Wayfinding）

> 当工作方向未决、需要跨多个会话逐步拆解多个大决策时，在 `cstack-clarify` 中按需启用本模式。

## 地图结构（MAP）

沿用项目已有任务系统或单一文档，不另建并行状态机：

- **Destination**：终点形态（一份 SPEC、一个架构决策或一次改动），1–2 行。
- **Notes**：领域背景、约束与长期偏好。
- **Decisions so far**：已关闭工单的一行摘要与链接。
- **Not yet specified**：知道要来但尚未说清的议题；能说清问题时才升为工单。
- **Out of scope**：明确排除的事项。

## 决策工单与推进

- 每张工单只解一个决策，标注 `blocked-by` 与类型：`research`（派 `cstack-explorer` 查资料，可并行）、`prototype`（交 `cstack-prototype`）、`grilling`（回到 `cstack-clarify` 对话）、`task`（前置手工工作）。
- 一次会话聚焦关闭一张前沿工单，记录答案后更新地图；通往目的地的路径清楚后，转入 `cstack-specify` / `cstack-design` / `cstack-slice`。
