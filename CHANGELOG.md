# Changelog

## [2.7.0] - 2026-11-29

### Changed

- 技能正文全部改为英文：`SKILL.md` 与 `references/` 下 9 个文件（术语、代码、路由、链接与边界说明均保留原意）
- `SKILL.md` 的 `description` 触发词同步英文（保留 `xgo`、`for..in`、`json\``、`yap` 等字面触发词）
- 仓库内除 `README.zh-CN.md` 与历史 CHANGELOG 条目外，不再有中文文本

## [2.6.1] - 2026-11-29

### Changed

- 技能目录改为 `skills/xgo-dev/`（标准 Agent Skills 布局）：`npx skills add` 只安装 `SKILL.md` + `references/`，不再把 `evals/` 等开发资产带进技能目录
- README 手动安装路径与校验脚本同步新布局

## [2.6.0] - 2026-11-29

### Added

- 对齐 XGo v1.8.0（2026-11-20）：`for..in` 正式规范（单变量绑 value、`if` 过滤、`XGo_Enum`、range 表达式）、autoclosure、autolambda、classfile 字段规则
- `syntax.md`：新增 `for..in` 与 `for..range` 对照、autoclosure 用法与 1.8 行为变化
- `classfiles.md`：新增 autolambda（`gox.mod` 按命令 opt-in）与 class fields（单 var 块、字段须在函数前）
- evals：`for-in`、`autoclosure`、`autolambda`、`classfile-fields`
- 发布支持：英文默认 `README.md` + 中文 `README.zh-CN.md`（顶部切换）；兼容 `npx skills add eomecon/xgo-dev`

### Changed

- `spec-mini.md` / `spec-full.md` / `playground.md` / `sources.md` 更新 1.8 路由、来源与诚实边界
- `SKILL.md` 升 2.6.0：新增「1.8 新语法是表面层」模型、遍历/autoclosure/autolambda 路由与反模式

### Notes

- autoclosure / autolambda 的官方 prose 文档尚未写入 `doc/`；内容依据 release notes、提案与 v1.8.0 实现核实，答用户时标「已核实于实现，文档待补」

## [2.5.1] - 2026-11-14

### Fixed

- `classfiles.md` cobra 示例改为官方 `doc/classfile.md` 已核实结构（`*_app.gox`/`*_cmd.gox`、`xcmd.App`/`xcmd.Command`、`-prefix=Cmd_` `gox.mod`）；移除未见于官方文档的 `short`/`flag:`/`run args =>` 片段并标待核对
- `syntax.md` `sort.Slice` lambda 示例改为已核实写法，并标注与 docs 高阶函数模式对齐

### Changed

- `SKILL.md` description 补充「原生 XGo 写 Web/CLI/脚本、发挥 XGo 优势」触发场景

## [2.5.0] - 2026-11-14

### Added

- `references/domain-text-lit.md`：Domain Text Literals（`tag\`\``、内置 json/tpl/regexp…、`New`、与 Classfile/`c"` 区分）
- evals：`domain-text-lit`；SDF 模型并入 Domain Text

## [2.4.0] - 2026-11-14

### Added

- `references/llgo-interop.md`：README 导入 C/Python（`-llgo`、`c"`/`py"`、demo）
- Classfile 补 SDF/`gox.mod`/spx 与「默认 go、与 LLGo 正交」
- evals：`llgo-vs-classfile`；模型「Classfile 写应用 ≠ LLGo 互通」

## [2.3.0] - 2026-11-14

### Added

- `references/spec-full.md`：Full Spec 增量蒸馏（struct 字面量、comparable、`c"`/`py"`、TODO 地图）
- evals：`spec-full`；模型改为「Mini 日常，Full 补洞」

## [2.2.0] - 2026-11-14

### Added

- `references/spec-mini.md`：官方 Mini Spec 蒸馏（推荐集、增量语法、TODO 边界）
- evals：`spec-mini`；心智模型改为「Mini Spec = 日常最佳实践集」

### Changed

- `syntax.md` 改为短对照并回链 Mini 蒸馏；Agentic 路由优先 spec-mini

## [2.1.0] - 2026-11-14

### Added

- `references/playground.md`：docs.md 对齐的 playground 关卡与分工边界
- 心智模型「Play 练语法，本地练 Classfile」；启发式与 evals `playground-learn`

### Changed

- description / Agentic 路由支持「跟文档练语法」触发

## [2.0.0] - 2026-11-14

### Changed

- 按 Nuwa 主题蒸馏重构：六层（Expression / Models / Heuristics / Values / Protocol / Limits）
- Agentic Protocol 成为唯一执行入口；场景与「Web/CLI 最佳路径」写入 references

### Added

- `references/scenarios.md`（工程/STEM/数据科学、研究方向、张力）
- classfiles 补齐 cobra / yap 模板与静态资源 / gsh
- evals：`web-best-path`（应推荐 yap 而非 Gin 当最佳原生路径）

## [1.0.0] - 2026-11-14

### Added

- 初版语法辅助、Classfile 路由、官方来源与冒烟 evals
