# 大改动拆分为 MR 链指南

## 1. 固定基准与切分边界
工作区须干净，先记下原 HEAD：`git rev-parse HEAD > /tmp/stack-original-head`。
按“可独立描述、单向依赖、每层独立编译测试通过”切分（常见顺序：配置/迁移 → 无行为变化重构 → 功能实现 → 测试与文档）。

## 2. 建链与逐层验证
优先检查 `glab stack --help` 是否可用；不可用或需精确控制时手动建链（不随意执行 `glab stack sync`）：
```bash
git checkout -b feature/part-1 origin/HEAD
git checkout -b feature/part-2 feature/part-1
```
每层完成后立即运行构建与测试；全部拆完后核对链尾与原分支零差异：
```bash
git diff $(cat /tmp/stack-original-head) feature/last-part --stat
```

## 3. 按序建 MR 链（需授权）
正文含反引号或 `$` 时先写临时文件再 `$(cat "$MSG")`：
```bash
glab mr create --push \
  --source-branch feature/part-2 --target-branch feature/part-1 \
  --title "第 2 层：<做什么>" --description "$(cat "$MSG")"
```
同仓建链不要误用 `-H`/`--head`（那是 fork 源仓库参数）。先建第 1 层再依次建后续层。
