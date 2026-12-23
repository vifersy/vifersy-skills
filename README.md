# vifersy-skills

我的个人技能集：生命周期命令 + 自我迭代。

## 是什么

- `/vifersy-skills:start` —— 会话开始，加载 `preferences.md` 里的偏好（初始为空）。
- `/vifersy-skills:new` —— 主动新建/修改技能：你带着念头来，它帮你按写作规范落地。
- `/vifersy-skills:end` —— 会话收尾，通读对话，提议「新技能 / 改技能 / 加偏好」，经审核后落盘 + 本地 commit。
- `/vifersy-skills:update` —— 把本地已提交的改动推送到远程，同步到别的机器。

技能正文用中文，骨架腔调仿照 [mattpocock-skills](https://github.com/mattpocock/skills)。

## 安装（每台新机器跑一次）

```bash
git clone <你的远程> <你的目录>
/plugin marketplace add <你的目录>
/plugin install vifersy-skills@vifersy
```

## 日常

进 Claude → `/vifersy-skills:start` → 干活 → 中途有想法就 `/vifersy-skills:new` → 收尾 `/vifersy-skills:end` 复盘 → 批准改动 → 想同步时 `/vifersy-skills:update`。

## 目录

```
skills\meta\start\SKILL.md
skills\meta\new\SKILL.md
skills\meta\end\SKILL.md
skills\meta\update\SKILL.md
skills\meta\WRITING-SPEC.md  # 写作规范（end/new 共用）
skills\meta\preferences.md   # 个人偏好
```

## 换机器时

无需改任何路径：技能按自身所在目录（base directory）自动定位仓库根。新机器只需 clone 到任意位置，再对那个位置跑一次 `/plugin marketplace add` + `/plugin install`。
