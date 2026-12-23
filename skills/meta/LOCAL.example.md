# 本地配置（示例）

复制本文件为 `LOCAL.md`（`LOCAL.md` 已被 gitignore，各自一份、不入库），填上你自己的私有仓库地址：

```
repo: https://github.com/<你的用户名>/vifersy-skills
```

填好后 `/vifersy-skills:update` 就推到这个地址，而不是公共模板。

**建私有库**：`gh repo create vifersy-skills --private --template vifersy/vifersy-skills`，然后 clone 自己那份，重新 `/plugin marketplace add <新目录>` + `/plugin install vifersy-skills@vifersy`。
