---
name: new
description: 主动新建或修改skill
disable-model-invocation: true
argument-hint: "要新建或修改什么skill？"
---

# 主动建/改skill

和 `end` 的分工：`end` 从对话里被动挖，`new` 是用户主动带着念头来。用户是驱动方，只负责把用户说的落地。

仓库根 = 本skill目录（base directory）往上三级（`../../../`）。

## 流程

### 1. 问清要什么

没带参数就先问清：新建还是改、skill名（英文 kebab）、它干什么、什么时候用。缺什么补问，不替用户拍板。

### 2. 起草

先读 `../WRITING-SPEC.md`（写作规范）。新建默认放 `skills/meta/<名字>/SKILL.md`；若要新分类目录，先改 `plugin.json` 的 `skills` 数组加上那个目录，再建文件。

### 3. 用户审

把草稿完整列出来（改skill则说清改了什么、为什么），等用户点头或修改。没点头，不写文件。

### 4. 落盘 + 本地提交

批准后写文件 + `git add` + `git commit`，然后提醒：同一会话内 `/reload-plugins`、或开新对话生效。

## 边界

只改 vifersy-skills 仓库内的文件。不 push、不碰别的项目。
