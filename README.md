# vifersy-skills

我的个人技能集：生命周期命令 + 自我迭代 + 思考工具。

## 是什么

自维护（meta）：
- `/vifersy-skills:start` —— 会话开始，加载 `preferences.md` 里的偏好。
- `/vifersy-skills:new` —— 主动新建/修改技能。
- `/vifersy-skills:end` —— 会话收尾，复盘对话 → 提议 → 审核 → 落盘。
- `/vifersy-skills:update` —— 把本地已提交的改动推到你自己的私有库（地址记在 `LOCAL.md`）；本地使用不需要。

思考工具（thinking）：
- `/vifersy-skills:grill` —— 拷问：对想法做压力测试（可被自动触发）。
- `/vifersy-skills:grill-me` —— 只拷问，不加载偏好。
- `/vifersy-skills:start-grill` —— 加载偏好 + 拷问。

技能正文用中文，骨架腔调仿照 [mattpocock-skills](https://github.com/mattpocock/skills)；`grill` 的方法改编自它的 grilling（MIT）。

## 安装（每台新机器跑一次）

```bash
git clone <你的远程> <你的目录>
/plugin marketplace add <你的目录>
/plugin install vifersy-skills@vifersy
```

## 日常

进 Claude → `/vifersy-skills:start` → 干活 → 中途有想法就 `/vifersy-skills:new`、想拷问就 `/vifersy-skills:grill-me` → 收尾 `/vifersy-skills:end` → 想同步时 `/vifersy-skills:update`。

## 目录

```
skills\meta\...       # 自维护：start/new/end/update + WRITING-SPEC + preferences
skills\thinking\...   # 思考工具：grill / grill-me / start-grill
```

## 换机器时

无需改任何路径：技能按自身所在目录（base directory）自动定位仓库根。新机器只需 clone 到任意位置，再对那个位置跑一次 `/plugin marketplace add` + `/plugin install`。

## 许可

MIT © 2026 vifersy。`grill` 改编自 [mattpocock-skills](https://github.com/mattpocock/skills) 的 grilling（MIT © Matt Pocock），出处已保留。
