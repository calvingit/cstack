# Agent 角色模型

> 完整角色契约见 [ROLES.md](../plugins/cstack/skills/cstack-core/ROLES.md)，风险分级与收尾规则见 [PRINCIPLES.md](../plugins/cstack/skills/cstack-core/PRINCIPLES.md)。

## 四个核心概念

- **Skill**：工程方法（输入、步骤、停止条件、产出）。
- **Role**：责任契约（谁对这项判断负责）。
- **Agent instance**：一次具体执行（同上下文，或独立子代理实例）。
- **Invocation policy**：自动触发或手动触发策略。

## 可派发的子代理（4 个）

`plugins/cstack/agents/` 提供可直接派发的 4 个核心子代理，与 `ROLES.md` 一一对应：

| Agent | 用途 | 工具边界 |
| --- | --- | --- |
| `cstack-explorer` | 只读调查仓内代码事实与仓外官方资料/版本信息 | 只读工具 + Web + 只读 Bash |
| `cstack-implementer` | 在授权写范围内实现候选并报告自检结果 | 读 + 写 + Bash |
| `cstack-verifier` | 按已确认 `R#`/`AC#` 独立验收，产出 `EVIDENCE` | 只读工具 + Bash |
| `cstack-reviewer` | 审查变更 diff、架构、方案或测试，报告可证实缺陷 | 只读工具 + Bash |

> 说明：只读子代理若因执行测试或只读查询而开放 `Bash`，其只读性依赖角色策略约束，而非操作系统级沙箱隔离。

## 独立性与并行规则

- **默认单 Agent**：只在 L3 高风险（需独立验证/审查）、上下文隔离或 `cstack-orchestrate` 并行切片有实际收益时派发子代理。
- **Implementer 不写 `EVIDENCE`**；**Verifier 与 Reviewer 职责分离**。
- **Orchestrator 由主会话承担**：子代理通常不支持嵌套派发，多切片并行由主会话按 `cstack-orchestrate` 调度 `git worktree` 与独立实例完成。
