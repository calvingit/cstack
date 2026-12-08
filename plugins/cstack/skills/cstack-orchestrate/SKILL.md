---
name: cstack-orchestrate
description: 仅当用户手动触发，要求用 git worktree 并行实现多个互不阻塞的切片时使用。
disable-model-invocation: true
---

# cstack-orchestrate · 并行实现切片

## 目标

在授权范围内用 `git worktree` 并行实现互不阻塞的切片，按顺序合并为单一候选提交链，并在固定轮次内由独立 `cstack-verifier` 与 `cstack-reviewer` 完成收口。

共享不变量与角色契约见 `cstack-core`。

## 强制约束

- **主会话承担 Orchestrator**：只负责派发、合并协调、状态追踪与收尾，不直接编辑业务代码，不代写验证或审查结论。
- **隔离载体固定为 `git worktree` + `git merge --no-ff`**：每个 `cstack-implementer` 独占一个基于当前批次基线创建的 worktree；切片通过 T1 门禁后由该 Implementer 提交并以 `--no-ff` 合并，保留原始 SHA。
- **严格轮次上限**：切片级门禁 T1 ≤ 2 轮，候选级收口 T2 ≤ 3 轮；到上限仍未收敛立即停止并交回根因，不无限重试。
- **并行不改变完成判据**：`N` 个切片各自通过不等于整体通过；候选级 `EVIDENCE` 仅由 T2 的独立 `cstack-verifier` 产出。切片提交属于实现机制，不等于推送/建 PR/合并授权。

## 并行准入条件（不满足则退回 `cstack-implement` 串行）

1. 存在 `SLICES`，且至少 2 个切片的 `blocked-by` 已满足、无未定共享契约。
2. Runtime 支持派发独立子代理且可用 `git worktree`。
3. 派发前确认各切片拟触及的文件/契约无重叠；**单批并行上限 4**，超出按 `SLICES` 顺序分批。

## 执行与两层门禁

### 1. 切片实现与 T1 门禁（切片级）
- 为 ready set 切片创建 worktree 并并行派发 `cstack-implementer`。
- 切片完成后并行派发独立 `cstack-verifier`（判 `S#-AC#`）与 `cstack-reviewer`（审切片 diff）。
- T1 未清不合并；**上限 2 轮**。超限区分是 `AC#` 判不清（退回 `cstack-specify`）还是实现未到位（停止交回）。
- T1 通过后提交并以 `git merge --no-ff` 并入当前基线，该切片**冻结**（后续批次以新基线启动）。

### 2. 候选收口与 T2 门禁（候选级）
- 全部切片合并为单一提交链后，并行派发独立 `cstack-verifier`（逐条判全候选 `AC#` 并写 `EVIDENCE`）与 `cstack-reviewer`（审全候选 + 跨切片重复/契约漂移）；问题须标注所属 `S#` 或 `跨切片`。
- **上限 3 轮**（最多修复 2 次；第 3 轮仍有未解决项直接交回，避免改完无轮次复验）。
- **已冻结切片需修正时**：不回改、不 revert；追加带 `fixes: S#` 的修正切片（仅追加 `SLICES`，不改既有条目），由原 Implementer 在新基线上修复并过 T1 后合并。修正切片自身未过 T1 时停止，不再二次派生。
- 修复若牵动已合并的共享契约或需求定义，立即停止并交回 `cstack-design` 或 `cstack-specify`。

## 失败降级与清理

- 跨切片合并冲突：不手工强行解冲突，先将后完成的切片在新基线上重放并重新通过 T1；若仍冲突则退回串行执行。
- 越界写入或改上游产物：该切片按失败处理，不并入候选；对应 `AC#` 记 `NOT VERIFIED`。
- 收口结束后只清理本次创建的 worktree，并如实报告清理结果、提交链、T1/T2 轮次及原始验证/审查结论。
