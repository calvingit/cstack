# 创建、审查与精简 AGENTS.md

## 内容标准（根目录参考控制在 ~100 行以内）

- **保留**：影响任务处理的项目定位、非直观工作区边界、经核对的命令与前置条件、先局部后全仓检查顺序、项目架构约束、受保护/生成文件、安全与迁移风险。
- **改写为指针**：长篇示例、目录树、依赖清单、与权威文档重复的正文。
- **删除**：通用口号、过时命令/路径、临时计划、个人偏好、已由工具保证的规则。
- `MUST` / `NEVER` / `ALWAYS` 仅用于安全、数据丢失、外部契约或有证据的反复故障。

## 跨工具与作用域规则

- 仓库级规则放根目录；多包仓库在根目录放子项目表，子目录 `AGENTS.md` 只写局部特有规则，不复制根规则。
- 只维护标准 `AGENTS.md` 与标准 Markdown，不用特定模型 XML 标签。
- 若存在 `CLAUDE.md` / `CLAUDE.local.md`：仅写 `@AGENTS.md` 的建议删除；有实际内容的先报告，确认后再合并。

## 默认结构参考

```markdown
# Agent Instructions

## Repository
- [项目定位与非直观目录导航]

## Commands
| Task | Command |
| --- | --- |
| Focused test | `[已验证命令]` |
| Lint / Typecheck | `[已验证命令]` |

## Working Rules
- [稳定且为本仓特有的约束]

## Verification
- [完成前须运行的检查]

## References
- 任务前：`.agents/profile.md`
- 按需：`[路径]`（[读取条件]）
```
