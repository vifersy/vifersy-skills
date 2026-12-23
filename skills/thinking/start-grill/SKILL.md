---
name: start-grill
description: 先加载个人偏好、再启动拷问。想带着偏好开拷时用。
disable-model-invocation: true
argument-hint: "想拷问什么？"
---

先读 `../../meta/preferences.md`（相对本技能目录，调起时会给你 base directory），把里面的偏好作为本次会话默认行为准则；再调用 Skill 工具，名字为 `grill`，把用户带进来的主题（若有）作为参数传给它。
