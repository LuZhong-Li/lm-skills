# lm-skills · 灵梦墨官方 Skill 源

灵梦墨AI管家「Skills → 添加仓库」读取的**精选源清单**。本仓不托管技能正文，只做官方背书的来源索引：
`source.type=repo` 指向原仓库，客户端沿用现有 clone/安装流程，一键安装。

- 入口：`catalog.json`
- 条目：`items/<owner>-<repo>.json`
- 本仓自有技能包用 `source.type=zip` + `payload/<id>.zip`（zip 内根目录需含 `SKILL.md`）

## 收录标准
- 仓库公开、许可证明确、至少 3 个 `SKILL.md`；
- 近 12 个月有提交；
- 不收含密钥、收账号、要求执行不明脚本的仓库。

## 提交约定
新增来源＝新增一个 `items/<id>.json` + 重算 `catalog.json` 的 `sha256`；下架＝从 catalog 移除并删条目文件。
