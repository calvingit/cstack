# 建立与更新界面设计系统文档（DESIGN.md）

## 格式规范

- **固定 8 节**（按顺序，不改标题不加第 9 节）：`1. Overview`、`2. Colors`、`3. Typography`、`4. Layout`、`5. Elevation & Depth`、`6. Shapes`、`7. Components`、`8. Do's and Don'ts`。
- **YAML token 仅限 5 组**：`colors`、`typography`、`rounded`、`spacing`（均须带单位如 `px`/`rem`）、`components`（属性仅用 `backgroundColor`/`textColor`/`typography`/`rounded`/`padding`/`size`/`height`/`width`，悬停/禁用等写为独立条目如 `button-primary-hover`）。
- 阴影、动效、深色主题与取舍理由写进对应正文节，不新开 YAML 顶层组。
- **证据门槛**：仅当某值在两处以上复用或已有具名 token 时才写入 YAML，一次性字面值与未解决的冲突项均不写入。

## 两种模式

1. **扫描模式（已有界面）**：按优先级读 CSS 变量 → Tailwind/主题配置 → CSS-in-JS → token 文件 → 组件库主题；只问代码读不到的气质与禁令（每轮 ≤3 题）。
2. **种子模式（从零起步）**：短访谈（受众、气质、品牌色/避坑）→ 先出草案（未定值标 `[实现时再定]`）→ 确认后再写。

## 写入与校验

- 更新前保留副本，用户确认写入策略（新建 / 刷新 / 覆盖）。
- 校验顺序：优先项目已有命令；无则运行 `npx --yes @google/design.md lint <路径>`（更新时再跑 `diff`；Tailwind 项目可抽查 `export`）。命令无法运行则人工核对并明确标「未验证」。
- 需要时同步更新 `PROFILE` 的「界面设计系统位置」。
