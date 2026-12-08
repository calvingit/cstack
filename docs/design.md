# CStack 设计思想

> 本文说明这套 Skills 的工作流与设计取舍。安装方式见 [README](../README.md)，方法清单见 [Skill 参考](skills.md)；唯一共享事实源见 [cstack-core](../plugins/cstack/skills/cstack-core/SKILL.md)。

## 1. 定位

CStack 是面向 AI Coding Agent 的工程方法 Skills，Markdown-first，跨 Runtime 使用。核心目标是：**让验证证据、审查结论和交付决策都绑定到明确的代码候选、环境与授权范围；相关条件变化后，只重判受影响的证据。**

明确不做的事：

- 不开发 Runtime 或工单状态机；
- 不强制每次修改都走完六阶段；
- 不以代码行数、固定测试比例或模型投票数替代事实证据；
- 不因一句口头指令自动提升提交、推送、合并或部署权限。

## 2. 六阶段地图与 L1/L2/L3 风险分级

`DEFINE → PLAN → BUILD → VERIFY → REVIEW → SHIP` 是理解工程工作的地图，不是固定流水线。上游阶段和中间产物可按问题跳过或返回。

验证与审查深度按风险分级（详见 [PRINCIPLES.md](../plugins/cstack/skills/cstack-core/PRINCIPLES.md)）：

- **L1 低风险**：单文件/局部微调、无公共契约变化且已有检查直接覆盖 → 实现者自检即可收尾，不强制走完整独立验收与审查。
- **L2 中风险**：新功能、跨文件逻辑、复杂缺陷修复 → 声明完成前须实际运行 `cstack-verify` 与 `cstack-review`（可同上下文顺序执行，预期先行）。
- **L3 高风险**：权限/安全、数据迁移、破坏性公共契约、并发敏感 → 必须派发独立 `cstack-verifier` 与 `cstack-reviewer` 实例。
- 简化（`cstack-simplify`）始终可选，不定义任务完成，也不能替代验收或审查。

## 3. 证据：候选绑定与失效

每条验证结论必须绑定五个要素：观察对象（HEAD/提交范围 + 工作树未提交/未跟踪状态）、环境、执行者、覆盖范围与未覆盖限制。

- 逐条 `AC#` 使用 `PASS` / `FAIL` / `NOT VERIFIED`；证据不足写 `NOT VERIFIED`，环境失败不写成产品失败，实现者自检不算独立 `EVIDENCE`。
- 代码、测试、配置、依赖、基线或环境变化后，仅重判受影响的证据。
- 安全与风险结论使用 [CRITERIA.md](../plugins/cstack/skills/cstack-core/CRITERIA.md) 的 5 级证明层级。

## 4. 6 类权威产物与单一事实源

| 层 | 产物 | 唯一写入者 | 主要消费方 |
| --- | --- | --- | --- |
| 项目基座 | `PROFILE` | `cstack-project-setup` | 所有 Skill |
| 需求契约 | `DECISIONS` | `cstack-clarify` | `cstack-specify` |
| 需求契约 | `SPEC` | `cstack-specify` | `cstack-design` / `cstack-slice` / `cstack-implement` / `cstack-verify` / `cstack-review` |
| 交付计划 | `TECH` | `cstack-design` | `cstack-slice` / `cstack-implement` / `cstack-verify` / `cstack-review` |
| 交付计划 | `SLICES` | `cstack-slice`（`cstack-orchestrate` 仅追加修正切片） | `cstack-implement` / `cstack-verify` / `cstack-orchestrate` |
| 结果 | `EVIDENCE` | `cstack-verify` | `cstack-review` / `cstack-ship` |

一类事实只有一个权威产物，下游按 ID（`C#`/`R#`/`AC#`/`D#`/`S#`）引用；产物可按需省略，但省略不等于凭空假设。`cstack-core` 是全套 Skill 的唯一共享事实源，各 Skill 不再复制公共规则样板。

## 5. 权限分组与角色模型

- 权限按 **Inspect（只读）→ Prepare（授权写范围内实现与核验）→ Merge / Deploy（各自单独授权）** 分组；就绪、授权与实际执行结果分开报告。
- 角色契约精简为 4 个核心角色（Explorer、Implementer、Verifier、Reviewer）与主会话承担的 Orchestrator；详见 [Agent 角色](roles.md) 与 [ROLES.md](../plugins/cstack/skills/cstack-core/ROLES.md)。
