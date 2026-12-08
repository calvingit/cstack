# CStack

CStack 是一套面向 AI Coding Agent 的精简工程方法 Skills，覆盖需求澄清、方案设计、实现、验收、审查与交付。它不强制每次任务走完整流水线，而是按风险级别（L1 / L2 / L3）决定验证与审查深度，让验证证据、审查结论和交付决策都绑定到明确的代码候选、环境与授权范围。

[设计思想](docs/design.md) · [Skill 参考](docs/skills.md) · [Agent 角色](docs/roles.md) · [GitLab 插件](docs/gitlab.md) · [报告问题](https://github.com/calvingit/cstack/issues)

## 快速开始

在 Claude Code 中添加插件市场并安装：

```text
/plugin marketplace add calvingit/cstack
/plugin install cstack@cstack
```

安装后直接描述任务即可；标为手动触发的 Skill 需要显式调用。GitLab 插件独立于工程方法，按需安装：

```text
/plugin install gitlab@cstack
```

### 用 skills CLI 批量安装

`skills` CLI 直接读仓库子目录（`plugins/cstack/skills/`、`plugins/gitlab/skills/`），共识别 **25 个 Skill**（`cstack` 20 个、`gitlab` 5 个）：

```bash
# 装到当前项目（<project>/.agents/skills）
npx skills add calvingit/cstack --all

# 装到用户级（~/.agents/skills），所有项目可用
npx skills add calvingit/cstack --all -g
```

需要 Node.js 22.20 以上。按需选择范围可用 `-l` 查看清单、`-s <skill>` 指定 Skill、`-a <agent>` 指定宿主。

### 手动安装

```bash
git clone --depth 1 https://github.com/calvingit/cstack.git /tmp/cstack
mkdir -p ~/.agents/skills

cp -R /tmp/cstack/plugins/cstack/skills/* ~/.agents/skills/
cp -R /tmp/cstack/plugins/gitlab/skills/* ~/.agents/skills/
```

`cstack-core` 是 `cstack` 插件的共享内核（单一事实源），建议随 `cstack` 技能一并安装；`gitlab-core` 同理。

## 包含什么

### 六阶段地图

```mermaid
flowchart LR
    DEFINE["DEFINE · 明确需求<br/>cstack-clarify · cstack-specify"] --> PLAN["PLAN · 规划方案<br/>cstack-design · cstack-slice"]
    PLAN --> BUILD["BUILD · 实现与诊断<br/>cstack-implement · cstack-diagnose"]
    BUILD --> VERIFY["VERIFY · 验收<br/>cstack-verify"]
    VERIFY --> REVIEW["REVIEW · 审查<br/>cstack-review"]
    REVIEW --> SHIP["SHIP · 交付<br/>cstack-ship"]
    VERIFY -. 发现问题 .-> BUILD
    REVIEW -. 需要修改 .-> BUILD
```

六阶段是地图，不是必经流水线。验证与审查深度按 **L1 / L2 / L3 风险分级**决定：

- **L1 低风险**（单文件局部微调、文案/样式/配置修改、已有检查直接覆盖）：实现者自检即可收尾。
- **L2 中风险**（新功能、跨文件逻辑、复杂缺陷）：声明完成前须实际运行 `cstack-verify` 与 `cstack-review`（可同上下文顺序执行）。
- **L3 高风险**（权限/安全、数据迁移、破坏性公共契约、并发敏感）：须派发独立 `cstack-verifier` 与 `cstack-reviewer` 子代理实例。

### 两个插件

| 插件 | 定位 | Skill 数 | 子代理数 |
| --- | --- | --- | --- |
| `cstack` | 工程方法：六阶段、共享产物链、L1/L2/L3 风险分级与 4 个核心子代理 | 20 | 4 |
| `gitlab` | 平台操作：自部署 GitLab 实例上的提交/分支流、MR 描述、MR 评审与 CI 流水线 | 5 | 0 |

两个插件职责独立、无依赖，可只装其一。完整 Skill 清单见 [Skill 参考](docs/skills.md)。

## 其他宿主安装

### Codex

```bash
codex plugin marketplace add calvingit/cstack
```

然后在 Codex 的 Plugins Directory 中选择并安装 `cstack` 或 `gitlab`。

### Devin CLI

仓库根目录不是插件，安装时必须指向插件子目录：

```bash
devin plugins install calvingit/cstack#plugins/cstack
devin plugins install calvingit/cstack#plugins/gitlab
```

### 多宿主清单

每个插件目录均为完整的 Agent Plugins 包，并包含对应宿主清单：Claude Code（`.claude-plugin/plugin.json`）、Devin CLI（`.devin-plugin/plugin.json`）、Codex（`plugin.json`、`.codex-plugin/plugin.json`）、Cursor（`plugin.json`、`.cursor-plugin/plugin.json`）、GitHub Copilot（`.github/plugin/plugin.json`）、Grok Build（`.grok-plugin/plugin.json`）、Gemini CLI（`gemini-extension.json`）、Kimi Code（`kimi.plugin.json`）。

## 文档

| 文档 | 内容 |
| --- | --- |
| [设计思想](docs/design.md) | 定位、六阶段边界、L1/L2/L3 风险分级、证据绑定、6 类权威产物与角色模型 |
| [Skill 参考](docs/skills.md) | 全部 25 个 Skill 的职责与自动/手动触发清单 |
| [Agent 角色](docs/roles.md) | 4 个核心子代理与独立性规则 |
| [GitLab 插件](docs/gitlab.md) | 5 个 GitLab 技能分工、glab 陷阱、CE 16.11 能力矩阵与写操作安全 |
