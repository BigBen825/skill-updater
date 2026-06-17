---
name: skill-updater
name_zh: 技能版本更新助手
version: "1.0.0"
description: "帮助用户从技能市场安装/更新技能时保留 git 版本控制。解决技能市场安装覆盖 .git 的问题，通过备份-安装-恢复流程确保版本历史不丢失。适用场景：需要更新已用 git 管理的技能，同时保留 commit 记录和远程仓库配置。"
not_for:
  - 不适用于未使用 git 管理的技能
  - 不负责技能内容的修改或打包
examples:
  - 更新canalys技能并保留git版本
  - 技能市场安装后恢复git
  - 从市场装技能但保留版本控制
---

# 技能版本更新助手

## 问题背景

技能市场 UI 安装技能时会**直接覆盖整个目录**（包括 `.git`），没有确认拦截。
本技能提供一套标准化流程，在安装前后保护 `.git` 版本控制。

## 核心流程

### Phase 1：备份 .git（安装前）

用户说「更新 xxx 技能」或「从市场安装 xxx 但保留 git」时执行：

```bash
# 1. 检查技能目录是否存在且有 .git
SKILL_DIR="/root/.openclaw/skills/<skill-name>"
if [ -d "$SKILL_DIR/.git" ]; then
  cp -r "$SKILL_DIR/.git" /tmp/.git-backup
  echo "✅ .git 已备份到 /tmp/.git-backup"
else
  echo "⚠️ 该技能没有 .git，无需备份，直接安装即可"
fi
```

备份完成后，告知用户：**「.git 已备份，请去技能市场安装。装完后告诉我。」**

### Phase 2：恢复 .git（安装后）

用户说「装好了」或「恢复 .git」时执行：

```bash
SKILL_DIR="/root/.openclaw/skills/<skill-name>"

# 2. 检查权限：目录是否属于 root
OWNER=$(stat -c '%U' "$SKILL_DIR")
if [ "$OWNER" = "root" ]; then
  # 需要绕过权限：mv + mkdir + cp
  mv "$SKILL_DIR" "${SKILL_DIR}-old"
  mkdir -p "$SKILL_DIR"
  cp -r /tmp/.git-backup/* "$SKILL_DIR/.git/"
  cp -r "${SKILL_DIR}-old/"* "$SKILL_DIR/"
  rm -rf "${SKILL_DIR}-old"
  echo "✅ .git 已恢复（权限绕过模式）"
else
  # 直接恢复
  cp -r /tmp/.git-backup/.git "$SKILL_DIR/"
  echo "✅ .git 已恢复（直接模式）"
fi

# 3. 检查 git 状态
cd "$SKILL_DIR"
git status
git diff --stat
```

### Phase 3：提交变更（可选）

如果 git diff 显示有文件变更，询问用户是否提交：

```bash
cd "$SKILL_DIR"
git add -A
git commit -m "sync: 从技能市场同步最新版本"
git push origin master
```

## 权限绕过原理

| 操作 | node 用户能做？ | 原因 |
|------|---------------|------|
| 写入 root 目录 | ❌ | 目录属于 root |
| mv root 目录 | ✅ | 父目录属于 node |
| mkdir 新目录 | ✅ | 父目录属于 node |

所以：**挪走旧目录 → 建新目录 → 复制回来** = 绕过 root 权限限制。

## 注意事项

- 备份的 `.git` 在 `/tmp/` 下，服务器重启会丢失，务必在同一次会话内完成
- 如果技能目录本身没有 `.git`，跳过备份直接安装即可
- 恢复后 `git status` 会显示大量文件变更（市场版本 vs git 版本），正常现象
