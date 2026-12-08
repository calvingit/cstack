---
name: gitlab-mr-review
description: 当要评审一个已创建的 GitLab MR、整理 MR 合并风险或向 GitLab MR 发布草稿/行内评审评论时使用。
---

# gitlab-mr-review · GitLab MR 评审

## 目标

面向自部署 GitLab 实例评审 MR：先一屏讲清改动是什么，再给有证据的评审意见与合并风险；需要公开评论时先攒草稿、确认后再一次发布。本地代码/分支自查请使用 `cstack-review`（如已安装）。

命令陷阱、实例能力矩阵与写操作安全约束见 `gitlab-core`（`CLI-TRAPS.md`、`SERVER-MATRIX.md`、`SAFETY.md`）。

## 强制约束

- **默认只读**：不发评论、不批准、不解决讨论、不改标签。攒草稿仅本人可见，**`publish` 会一次发出该 MR 上你所有的草稿**，发布前必须逐条核对并获明确授权，发布后回读核对。
- 只评审本次 MR 新增内容（diff 里 `+` 行是作者已写内容）；每条意见须有 `file:line`、可达场景与实际后果，断言前先读周边代码。
- 评审结论不构成合并许可，也不替代逐条验收。

## 流程

### 1. 读取 MR 与改动规模
```bash
glab mr view <iid>
glab mr diff <iid>
git log --oneline <target>..<source>
```
大 MR 按文件统计增删规模（`glab mr diff --raw` 在 CE 16.11 不可用，`diffs` 端点不返回行数）：
```bash
glab api "projects/<encoded-path>/merge_requests/<iid>/diffs?per_page=100" \
  | jq -r '.[] | "\(.new_path)  +\([.diff | split("\n")[] | select(startswith("+") and (startswith("+++")|not))] | length)  -\([.diff | split("\n")[] | select(startswith("-") and (startswith("---")|not))] | length)"'
```

### 2. 一屏意图概括
按五点说明：**问题**、**改动**、**机制**、**具体例子（前后对比/走查）**、**范围**。讲不清或与 MR 描述/需求文档不一致本身即为一条评审意见。

### 3. 逐项检查与分级
按影响排序检查：能否编译/运行、正确性与错误路径（边界/并发/静默回退）、回归与兼容、安全、配置与迁移、性能、测试与端到端/profile 证据、架构契合、调试残留、描述与改动一致。

每条意见格式：`[P0/P1/P2/P3] 标题` + `path/to/file.ext:42 — 问题、触发条件、影响`。
- `P0`：会导致故障、数据错误或安全问题，合并前必须修复。
- `P1`：高概率引发故障，建议合并前修复。
- `P2`：值得改进，可安排在后续处理。
- `P3`：可选建议，作者可自行取舍。

### 4. 五维合并风险评估（⚠️ 高 / 👀 存疑 / ✅ 低 → 总评 `low / medium / high`）
- **对齐**（描述与改动一致）、**影响面**（触及认证/权限/支付/PII/迁移/基础设施即抬高风险）、**验证**（测试与运行证据）、**回滚成本**（单向门 vs 双向门）、**故障可发现性**（监控/告警/静默吞错）。总评以影响面和验证为主导。

### 5. 草稿与发布（需授权）
正文含反引号或 `$` 必须先写临时文件再 `$(cat "$DRAFT")`：
```bash
DRAFT=$(mktemp)
cat > "$DRAFT" << 'EOF'
**[P1] 标题**

说明触发条件与后果。
EOF
glab mr note draft create <iid> --file path/to/file.ext --line 42 -m "$(cat "$DRAFT")"
```
发布前先 `glab mr note draft list <iid> -F json` 列出全部草稿逐条确认，授权后 `glab mr note draft publish <iid> -m "评审意见见上方逐条评论。" --yes`，并调用 `/discussions` 回读核对。

## 输出格式

输出包含：`意图概括`、`评审意见`、`合并风险`、`结论（可以合并 / 需要修改后再看，标明有无阻塞项）`与`未验证范围`。未发现实质问题时直接说明，不为凑数而提意见。
