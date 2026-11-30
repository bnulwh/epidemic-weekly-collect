# AGENTS.md — 本仓库编码代理指引

本仓库是一个 WorkBuddy Skill（技能包），核心资产是面向 AI 代理的结构化指令文档，不是可执行代码。修改时请遵守以下约定。

## 仓库结构

- `SKILL.md` — 技能主文件。YAML frontmatter 必须包含 `name` 与 `description` 两个字段，缺一不可；`description` 决定技能的自动触发，修改时须保持第三人称、写明触发场景。
- `references/sources.md` — 13 个数据源的清单与逐渠道采集方法。
- `assets/report-template.md` — 周报输出模板，含占位符 `{{...}}`。

## 修改约定

1. **SKILL.md 保持精炼**：正文控制在 5k 词以内，只放流程与纪律；渠道细节一律放 `references/sources.md`，两者不要重复同一信息。
2. **来源信息变更需双处核对**：URL 或指标口径变更时，检查 `references/sources.md`（渠道表 + 逐渠道方法）与 `assets/report-template.md`（参考资料编号 [1]~[13]）是否一致，编号顺序不可打乱。
3. **指令风格**：SKILL.md 与模板使用祈使句/动词开头的客观指令式写法，不用第二人称，面向 AI 代理而非人类读者。
4. **模板占位符**：`{{...}}` 为运行时替换点，新增指标时同步在模板对应区域添加占位行，并保持"新冠指标 / 流感指标 / 变异株 / 其他"的四段结构。
5. **不引入可执行脚本**：当前技能无 `scripts/` 目录；如确需脚本，先确认目标环境（WorkBuddy 沙箱）能运行该解释器，并在 SKILL.md 中说明超时与失败降级策略。
6. **编码**：全部文件使用 UTF-8，中文路径 URL 保留百分号编码形式。

## 验证

修改完成后使用 WorkBuddy skill-creator 的打包脚本验证结构：

```bash
python <skill-creator>/scripts/package_skill.py . <output-dir>
```

验证失败时按报错修复（常见问题：frontmatter 缺字段、description 过短、资源引用路径不存在），不要跳过验证直接发布。

## 内容红线

- 不编造数据源或指标口径；渠道增删必须附官方 URL。
- 不移除"禁止编造数值""失败如实标注"等纪律性条款——这是技能可靠性的核心。
- 周次对齐、口径区分（阳性率/人次/人定点/污水）两节为易错关键点，改动前先确认改动的正确性。
