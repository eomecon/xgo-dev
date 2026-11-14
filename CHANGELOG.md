# Changelog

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
