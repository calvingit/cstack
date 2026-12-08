# 净室重写与 A/B 候选比较（Second Pass）

> 当第一遍实现（候选 A）已能运行但留下临时补丁或探索性折中，且用户要求从变更前基线独立重写（候选 B）并比较时，由 `cstack-simplify` 读取本指南。

## 强制约束

- **候选 A 必须可恢复**：记录准确的变更前基线 `BASE`（用 merge base，不猜 `HEAD~1`）、候选 A 的提交/分支/工作树快照（覆盖未提交与未跟踪文件）。
- **候选 B 必须从 `BASE` 起步**：使用独立分支/worktree，不得在 A 上打补丁、复制其结构或 cherry-pick。
- **优先隔离上下文**：尽量由新实例实现候选 B，实现阶段不读候选 A 的源码或 diff；无法隔离时须标明“上下文污染”，不称净室重写。
- **交接知识，不交接方案**：只传递经核实的 Learning Handoff（约束、边界情况、失败尝试、临时措施、未知项，每条标 Fact/Inference/Unknown），不传 A 的代码或架构结论。
- 删除 A/B 分支、`git reset --hard`、`git push --force` 或清理 worktree 须单独授权。

## 执行步骤

1. **固定 `BASE` 与候选 A**，确认可安全恢复。
2. **整理行为契约与 Learning Handoff**（依据 `SPEC` / `DECISIONS` / 会话确认，不把 A 或 A 的测试当 oracle）。
3. **在独立上下文从 `BASE` 重建并实现候选 B**，完成开发自检。
4. **A/B 比较**：按 [comparison.md](comparison.md) 在可比环境下运行同一组测试、Differential/Property-based Testing 与维护维度对比（不可比项明确标注）。
5. **推荐与停止**：仅当 B 无未批准行为差异、共同测试无回归、至少在一个关键维护维度有可复核优势且未引入更大风险时才推荐 B；否则保留 A 或报证据不足。选定候选后须重新按风险分级走 `cstack-verify` 与 `cstack-review`。
