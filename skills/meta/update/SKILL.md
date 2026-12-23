---
name: update
description: 把 vifersy-skills 本地已提交的改动推送到远程仓库。想同步到别的机器时调用。
disable-model-invocation: true
---

# 同步（推送）

把 `D:/claude_workspace/vifersy-skills` 本地已提交的改动推到远程。

1. `git -C D:/claude_workspace/vifersy-skills fetch`，看远程有没有新提交。
2. 有分歧先 `git -C D:/claude_workspace/vifersy-skills pull --rebase`；冲突就停下交给我，不擅自解。
3. `git -C D:/claude_workspace/vifersy-skills push`。
4. 报告结果：推了几个提交、到哪个分支。

**边界**：只做 git 同步，不改任何技能内容。
