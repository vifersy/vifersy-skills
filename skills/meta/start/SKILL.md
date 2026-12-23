---
name: start
description: 开始一次工作会话，加载你的个人偏好。进 Claude 开始干活前先调用它。
disable-model-invocation: true
---

# 开始会话

读 `D:/claude_workspace/vifersy-skills/skills/meta/preferences.md`，把里面的偏好作为本次会话的默认行为准则，之后整场会话照做，不再重复确认。

- 文件为空：一句话说明「还没有记录偏好，正常干活即可」。
- 文件非空：逐条读入并执行。

**边界**：只读 `preferences.md`，不改它——记偏好归 `end` 管。
