# 建立与更新项目工程档案（PROFILE）

## 6 个固定字段（一行一位，不预建空目录或空文件）

```markdown
# 工程档案

- 术语表 / 领域模型位置：`docs/glossary.md`（无则留空）
- 验证入口：`docs/runbook.md`；冒烟命令 `make smoke`
- 需求权威来源：外部工单系统或仓库内路径
- 既有架构决策（ADR）位置：`docs/adr/`
- 任务文档存放约定：`docs/tasks/<yyyy-mm-dd>-<slug>.md`
- 界面设计系统位置：`DESIGN.md`（无则留空）
```

## 执行步骤

1. 核对项目指令、README、现有文档与 Git 状态；验证已有链接是否失效，将候选标为 `confirmed` / `inferred` / `missing` / `conflicting`。
2. 位置优先顺序：项目指令已链接路径 → 已有档案位置 → `.agents/profile.md`。
3. 展示检测依据、拟写差异及 `AGENTS.md` 指针行（`- 工程档案：.agents/profile.md（做需求、设计、验证前先读）`），确认后写入。
4. 重复执行应幂等；迁移旧内嵌配置时移除旧副本，不留双份。
