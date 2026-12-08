# Skill 参考

> 本文件是全仓 25 个 Skill 的唯一索引。设计思想见 [设计思想](design.md)，GitLab 实测细节见 [GitLab 插件](gitlab.md)。

## `cstack` 插件（20 个）

### 核心工作流（8 个，均自动触发）

| 阶段 | Skill | 用途 |
| --- | --- | --- |
| **DEFINE** | [cstack-clarify](../plugins/cstack/skills/cstack-clarify/SKILL.md) | 澄清会改变结果的未决选择，产出 `DECISIONS`（含跨会话地图模式） |
| **DEFINE** | [cstack-specify](../plugins/cstack/skills/cstack-specify/SKILL.md) | 固化带 `R#`/`AC#` 的 `SPEC` 并对齐业务术语 |
| **PLAN** | [cstack-design](../plugins/cstack/skills/cstack-design/SKILL.md) | 共享技术方案（`TECH`）、单模块深模块/Seam 设计与实体状态图 |
| **PLAN** | [cstack-slice](../plugins/cstack/skills/cstack-slice/SKILL.md) | 拆分为端到端可验证纵向切片与真实依赖（`SLICES`） |
| **BUILD** | [cstack-implement](../plugins/cstack/skills/cstack-implement/SKILL.md) | 在授权范围内实现（含测试先行战术），按 L1/L2/L3 分级收尾 |
| **VERIFY** | [cstack-verify](../plugins/cstack/skills/cstack-verify/SKILL.md) | 预期先行，逐条 `AC#` 独立核验并产出 `EVIDENCE` |
| **REVIEW** | [cstack-review](../plugins/cstack/skills/cstack-review/SKILL.md) | 综合审查：代码 diff/PR、变更影响半径、现有架构、技术方案对抗与测试有效性审计 |
| **SHIP** | [cstack-ship](../plugins/cstack/skills/cstack-ship/SKILL.md) | 区分内容/合并/发布就绪与授权范围，执行交付并回读核对 |

### 专项工程与辅助（10 个）

| Skill | 触发 | 用途 |
| --- | --- | --- |
| [cstack-diagnose](../plugins/cstack/skills/cstack-diagnose/SKILL.md) | 自动 | 先建能变红的反馈回路，再假设与定位故障根因 |
| [cstack-simplify](../plugins/cstack/skills/cstack-simplify/SKILL.md) | 自动 | 审查/移除多余复杂度、把功能并回原设计，或从基线净室重写对比（Second Pass） |
| [cstack-prototype](../plugins/cstack/skills/cstack-prototype/SKILL.md) | 自动 | 在独立分支用一次性原型与证伪判据验证并决定未定方案 |
| [cstack-performance](../plugins/cstack/skills/cstack-performance/SKILL.md) | 自动 | 在可比条件下测量性能基线、定位热点并按授权优化 |
| [cstack-ui-review](../plugins/cstack/skills/cstack-ui-review/SKILL.md) | 自动 | 基于真实渲染与交互检查界面视觉、适配与无障碍 |
| [cstack-chinese-writing-style](../plugins/cstack/skills/cstack-chinese-writing-style/SKILL.md) | 自动 | 消除 AI 生成中文文档中的翻译腔与套话 |
| [cstack-handoff](../plugins/cstack/skills/cstack-handoff/SKILL.md) | 自动 | 生成简明、可核查的 Agent 间交接状态 |
| [cstack-visual-explain](../plugins/cstack/skills/cstack-visual-explain/SKILL.md) | 自动 | 用 Mermaid 或图形讲清概念、调用流、架构或变更 |
| [cstack-bro](../plugins/cstack/skills/cstack-bro/SKILL.md) | 手动 | 用户看不懂晦涩术语时，补齐前提换人话重讲 |
| [cstack-orchestrate](../plugins/cstack/skills/cstack-orchestrate/SKILL.md) | 手动 | 用 `git worktree` 并行实现互不阻塞切片并按 T1/T2 轮次收口 |

### 基础与项目维护（2 个，均手动触发）

| Skill | 触发 | 用途 |
| --- | --- | --- |
| [cstack-core](../plugins/cstack/skills/cstack-core/SKILL.md) | 手动 | 唯一共享事实源：不变量、L1/L2/L3 风险分级、产物字段、证明层级与角色契约 |
| [cstack-project-setup](../plugins/cstack/skills/cstack-project-setup/SKILL.md) | 手动 | 统一建立与更新 `PROFILE`、`AGENTS.md`、项目验证方法与 `DESIGN.md` |

## `gitlab` 插件（5 个）

| Skill | 触发 | 用途 |
| --- | --- | --- |
| [gitlab-core](../plugins/gitlab/skills/gitlab-core/SKILL.md) | 手动 | 共享知识索引：`glab` 陷阱手册、CE 16.11 实例能力矩阵与写操作安全 |
| [gitlab-mr-review](../plugins/gitlab/skills/gitlab-mr-review/SKILL.md) | 自动 | 评审已创建的 GitLab MR、评估合并风险并攒草稿评论（确认后发布） |
| [gitlab-mr-describe](../plugins/gitlab/skills/gitlab-mr-describe/SKILL.md) | 自动 | 从实际 diff 生成或更新结构化 MR 描述 |
| [gitlab-git-flow](../plugins/gitlab/skills/gitlab-git-flow/SKILL.md) | 自动 | 原子提交信息、安全变基对齐目标分支、大改动拆小 MR 链 |
| [gitlab-pipeline](../plugins/gitlab/skills/gitlab-pipeline/SKILL.md) | 自动 | 编写、诊断与优化 GitLab CI 配置，按三级静态校验报告状态 |

## 触发一致性

每个 Skill 在 `SKILL.md` 的 `disable-model-invocation` 与同目录 `agents/openai.yaml` 的 `policy.allow_implicit_invocation` 保持严格对应：手动触发为 `true` / `false`，自动触发为缺省 / `true`。
