---
name: update
description: 把本地已提交的改动推送到自己的私有仓库。
disable-model-invocation: true
---

# 同步

把本地已提交的改动推到**自己的私有仓库**。

仓库根 = 本skill目录（base directory）往上三级（`../../../`）。

## 流程

### 1. 读私有库地址

读 `<仓库根>/skills/meta/LOCAL.md` 里的 `repo:`。

- 有地址 → 第 2 步。
- 没有（或文件不存在）→ 读LOCAL.example.md。

### 2. 推送到私有库

`git -C <仓库根> push <repo> main`。被拒（非快进）就先 `git -C <仓库根> pull --rebase <repo> main` 再推；冲突解不了就停下，交用户处理。

### 3. 报告

推了几个提交、到哪个地址。

**边界**：只推到 `LOCAL.md` 记录的私有库，绝不推公共模板；不改skill内容。
