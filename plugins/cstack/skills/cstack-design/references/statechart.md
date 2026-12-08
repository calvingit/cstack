# 状态模型与状态图分析指南

> 由 `cstack-design` 在需要梳理实体生命周期、隐式状态机或并发状态转换时按需读取。

## 核心规则

- **区分需求与现状**：Contract（需求/ADR/契约）与 Observed（当前代码/运行记录）分开记录；冲突并列报告。
- **区分 State 与 Context**：只有改变实体允许的后续行为时才建为独立 State；普通数据、计数器留在 Context 作 Guard。
- **区分 Event、Guard、Effect**：不要把操作步骤画成状态。
- **识别原子性边界**：不默认多个数据库写入或远程调用是原子的；无法确认事务/锁/CAS 语义时标为 Unknown。
- **多维度分别建模**：不展开笛卡尔积，必要时用多张关联图表达交互。

## 分析步骤

1. **限定边界**：只追踪目标实体的枚举/字段、读写点、事件/回调入口、重试/超时/取消/清理逻辑。
2. **发现显式与隐式状态**：重点检查多布尔/可空字段组合、时间戳、错误码、锁与租约。
3. **整理转换表**：`From | Event | Guard | To | Effect | Atomicity | Basis (Contract/Observed/Inferred/Unknown + file:line)`。
4. **检查缺口**：初始/终态依据、不可达状态、未处理事件、非法组合、重试/超时边界、重复/迟到事件覆盖、检查与写入竞态。
5. **输出 Mermaid `stateDiagram-v2`**：Overview 展示主路径与关键异常，未知转换不画成事实，图旁说明假设与未覆盖入口。无有意义状态机时报告 `NO_STATE_MACHINE`。

## 按需形式化验证（TLA+ / TLC）

仅在多执行者并发交错、锁/租约或分布式一致性难以人工推演，且用户明确要求或确认价值时使用。优先复用项目已有 TLC，不自动安装；分开检查 Safety 与 Liveness，状态记为 `MODEL_PASS` / `MODEL_FAIL` / `MODEL_INCOMPLETE` / `MODEL_NOT_RUN`，实际代码复现单记 `CODE_REPRODUCED`。
