# GitLab 插件

> 面向日常使用自部署 GitLab 实例的协作场景，覆盖提交/分支流、MR 描述、MR 评审与 CI 流水线。工程方法本身见 [Skill 参考](skills.md)。

## 适用与不适用

| 适用 | 不适用 |
| --- | --- |
| 自部署 GitLab 实例上的日常开发 | 给 gitlab.com 上游项目贡献代码 |
| 用 `glab` 完成提交、变基、MR 链、评审与 CI 校验 | 依赖 GitLab 内部系统或 Premium 以上订阅的功能（Epic、复杂审批规则） |

## 五个技能的分工

| Skill | 用途 | 触发 |
| --- | --- | --- |
| [gitlab-core](../plugins/gitlab/skills/gitlab-core/SKILL.md) | 共享知识索引：`glab` 陷阱手册、实例能力矩阵、写操作安全约束 | 手动 |
| [gitlab-mr-review](../plugins/gitlab/skills/gitlab-mr-review/SKILL.md) | 评审已创建的 GitLab MR：一屏意图概括、分级评审意见、五维合并风险与草稿发布 | 自动 |
| [gitlab-mr-describe](../plugins/gitlab/skills/gitlab-mr-describe/SKILL.md) | 从实际 diff 生成或更新结构化 MR 描述（优先复用项目模板） | 自动 |
| [gitlab-git-flow](../plugins/gitlab/skills/gitlab-git-flow/SKILL.md) | 原子提交信息、安全变基对齐 `release`/主干分支、大改动拆小 MR 链 | 自动 |
| [gitlab-pipeline](../plugins/gitlab/skills/gitlab-pipeline/SKILL.md) | 编写、诊断与优化 CI 配置，按三级静态校验报告结论 | 自动 |

> 本地分支/工作树的代码自查由 `cstack-review` 负责（如已安装）；`gitlab-mr-review` 专注已创建的 GitLab MR 评审与平台草稿交互。

## 三条硬规则

1. **评论正文含反引号或 `$` 时，先写文件再 `$(cat)`。** 内联会被 shell 当命令执行，正文静默截断。
2. **`glab api` 传字段值用 `-f` 不用 `-F`。** `-F` 做类型推断，会把看起来像数字的值送错类型。
3. **写操作后回读核对。** 退出码 0 不代表内容正确。

完整陷阱清单见 [CLI-TRAPS.md](../plugins/gitlab/skills/gitlab-core/references/CLI-TRAPS.md)，实例能力矩阵（GitLab CE 16.11 + glab 1.124 实测）见 [SERVER-MATRIX.md](../plugins/gitlab/skills/gitlab-core/references/SERVER-MATRIX.md)，写操作安全与恢复见 [SAFETY.md](../plugins/gitlab/skills/gitlab-core/references/SAFETY.md)。

## 安装

```text
/plugin marketplace add calvingit/cstack
/plugin install gitlab@cstack
```

与 `cstack` 插件没有依赖关系，可单独安装。
