---
name: start
description: 开始一次工作会话。进 Claude 开始干活前先调用它。
disable-model-invocation: true
---

# 开始会话

读 `../preferences.md`（相对本skill目录），把里面的偏好作为本次会话的默认行为准则，之后整场会话照做，不再重复确认。

- 文件为空/不存在：新建，内容就一行 `# 个人偏好`。
- 文件非空：逐条读入并执行。

**边界**：只在为空时新建；已有偏好只读不改。
