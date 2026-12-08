# 安全变基对齐目标分支指南

## 1. 确认拓扑与目标分支
```bash
git fetch origin
TARGET="origin/release/<版本>"   # 显式确认，不默认 main
git rev-list --count "$TARGET"..HEAD
git rev-list --count HEAD.."$TARGET"
```
列出双方同时修改的高风险文件并做无副作用冲突预检：
```bash
comm -12 \
  <(git diff --name-only $(git merge-base HEAD "$TARGET").."$TARGET" | sort) \
  <(git diff --name-only $(git merge-base HEAD "$TARGET")..HEAD | sort)
git merge-tree --write-tree "$TARGET" HEAD
```

## 2. 变基与冲突处理
变基前先记录 `BEFORE=$(git rev-parse HEAD)`（不依赖易漂移的 `HEAD@{1}`），再 `git rebase "$TARGET"`。
- 冲突时同时读两侧完整意图，绝不静默丢弃目标分支改动；需要产品二选一时 `git rebase --abort` 交回用户。

## 3. 变基后验证与强推
```bash
git diff "$TARGET"...HEAD --stat                          # 确认只剩自身改动
git range-diff "$TARGET".."$BEFORE" "$TARGET"..HEAD       # 检查是否有消失(<)或意外变化(!)
```
运行构建与测试。仅在确认个人分支无他人协作且获授权时使用 `git push --force-with-lease`（若已有评审中 MR，主动提示旧行内评论锚点会失效）。
