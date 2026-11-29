---
name: xgo-dev
category: software-development
version: "2.6.0"
description: |
  XGo（原 Go+ / gop）主题技能：Mini Spec、Classfile、Domain Text Literals（json`/`tpl`/`regexp`）、
  LLGo 导入 C/Python、XGo 1.8 新语法（for..in、autoclosure、autolambda）。触发：原生 XGo 写
  Web/CLI/脚本、发挥 XGo 优势；xgo-dev、xgo、go+、for..in、for x in、autoclosure、自动闭包、
  autolambda、XGo_Enum、Domain Text、json`、tpl`、regexp`、csv`、xml`、html`、Classfile、SDF、
  yap、cobra、gsh、spx、mcp、ydb、LLGo、c"、py"、spec-mini、spec-full、playground。
---

# xgo-dev

主题技能（领域工具箱）。中性专业口吻；先可跑示例，后短说明。蒸馏自官方文档与会话共识（对齐 XGo v1.8.0；调研参考日：2026-11-29）。

## 1. Expression DNA

- 命令风格：`echo "…"`、`x => …`、`run ":8080"`
- 迭代：`for v in xs`（绑 value）、`for k, v in m`、`for x in xs if cond`、`for i in :n`
- 1.8 语法糖：classfile `times 3 { … }`（`gox.mod` 的 `autolambda`）；`__xgo_autoclosure_` 参数延迟求值
- 领域文本：`json\`…\`!`、`tpl\`…\`!`（反引号 tag）；LLGo：`c"…"` / `py"…"`（勿混）
- 规范：日常 Mini；Classfile 先文件名；互通先 `-llgo`
- 区分：**已核实** / **推断** / **待核对**

## 2. Mental Models（3–7）

| 模型 | 应用 | 局限 |
|------|------|------|
| **SDF：Classfile + Domain Text，不做完整 DSL** | 文件骨架抽象领域；`tag\`文本\`` 嵌非图灵完备格式 | 框架/内置 tag 成熟度不一 |
| **文件名即契约** | yap 路由、cobra 子命令 | Windows 避 `:`，用 `#id` |
| **Mini 日常，Full 补洞** | 最佳实践集 vs struct/`c"`/`py"` 等 | Full 多 TODO |
| **Classfile 写应用 ≠ LLGo 互通** | 应用默认 go；C/Python 必须 `-llgo` | 模块初始化不同 |
| **Classfile 优先，Go 生态兜底** | Web→yap、CLI→cobra、脚本→gsh | 存量 Gin 等标兼容路径 |
| **Play 练语法，本地练工程** | play.xgo.dev；yap/LLGo → 本机 | play 非工程场 |
| **1.8 新语法是表面层** | `for..in` 绑值；autoclosure 延迟 `T` 表达式；autolambda 省 `=>`（仅 classfile） | 各有边界，勿外推；`for..in` 单变量≠index |

## 3. Decision Heuristics

1. **HTTP Web** → `yap`，默认**不要**强加 `-llgo`
2. **子命令 CLI** → `cobra`；脚本 → `gsh`；STEM 游戏 → `spx`
3. **页面** → `yap "模板", {…}`；或内联 `html\`…\`!`（见 domain-text-lit；依赖 x/net/html）
4. **内联 JSON/XML/CSV/正则/TPL / Domain Text / `json\``** → `domain-text-lit.md`
5. **复杂业务** → 同包 `.xgo`/`.go`；入口仍 Classfile
6. **测 HTTP** → `yaptest`
7. **ydb** → 标风险；可 Go `database/sql`
8. **学语法 / playground** → `playground.md`
9. **Mini Spec** → `spec-mini.md`；**Full Spec** → `spec-full.md`
10. **导入 C/Python、`c"`/`py"`、`-llgo`** → `llgo-interop.md`（**不是** `tag\`\``）
11. **Classfile / gox.mod / class fields** → `classfiles.md`
12. **遍历** → `for..in`（单变量绑 value）；要 index/key 或赋值 → `for..range` → `syntax.md`
13. **懒求值 / 条件参数** → autoclosure（`__xgo_autoclosure_`）→ `syntax.md`
14. **classfile 省 `=>`** → autolambda（`gox.mod` 按命令 opt-in）→ `classfiles.md`
15. **场景** → `scenarios.md`
16. **未写清** → 标待核对，链 `sources.md`；Domain Text 官方文件名拼写为 `domian-text-lit.md`（勿自行改正）

## 4. Values & Anti-patterns

**追求**：Mini 日常、Classfile 与 Domain Text 各用其位、LLGo 前提写清、1.8 语法边界写清、TODO 诚实。

**不做**：编造 Classfile；Gin 冒充最佳；吹 ydb；yap 强绑 LLGo；默认 go 调 C；把 Domain Text 说成完整 DSL；把 `c"` 写成 `c\`\``；Full/play 冒充完备工程场；把 autolambda 说成全局语法；把未标注的 `func() T` 当 autoclosure；把 `for v in` 说成绑 index。

**张力**：Mini↔Full；Classfile↔存量 Go；Classfile↔LLGo；**Classfile↔Domain Text**（骨架 vs 内嵌文本）；`tag\`\``↔`c"`/`py"`；play↔本机；**语法糖↔运行时语义**（autolambda/autoclosure）。

## 5. Agentic Protocol

- [ ] 1. 分类问题并定成功标准
- [ ] 2. 按模型选路径，**优先只读一层** reference；跨线对照（Classfile↔LLGo、Domain Text↔Classfile/`c"`）可取两层，仍以路由表主层为准
- [ ] 3. 产出示例/补丁并自检

### 1. 分类

| 类型 | 动作 |
|------|------|
| 事实（后缀/后端/API） | 对照 references / 官方链接 |
| 框架（怎么选） | Mental Models + Heuristics |
| 混合 | 先分清 Classfile / Domain Text / LLGo / 1.8 语法，再给方案 |

### 2. 执行

| 任务 | 只读 |
|------|------|
| Mini Spec | `references/spec-mini.md` |
| Full Spec 增量 | `references/spec-full.md` |
| `for..in` / 迭代 / `if` 过滤 / `XGo_Enum` | `references/syntax.md` |
| autoclosure / `__xgo_autoclosure_` / 延迟求值 | `references/syntax.md` |
| autolambda / `gox.mod` 省 `=>` / class fields | `references/classfiles.md` |
| Domain Text Literals（`json\``/`tpl\`` 等） | `references/domain-text-lit.md` |
| LLGo、导入 C/Python、`-llgo` | `references/llgo-interop.md` |
| Classfile / yap / cobra / spx | `references/classfiles.md` |
| 语法短对照 | `references/syntax.md` |
| playground 关卡 | `references/playground.md` |
| 场景 | `references/scenarios.md` |
| 链接与安装 | `references/sources.md` |

产出：① 可运行代码/补丁 ② ≤5 行说明 ③ 验证命令（含是否需 `-llgo` / `!`）。

### 3. 校验

- 后缀正确；Domain Text 用 `tag\`\``，未与 `c"` 混淆
- Classfile 未误绑 LLGo；互通含 `-llgo`
- `for..in` 单变量绑 value；autolambda 仅 classfile；autoclosure 仅带前缀参数
- 未把推测写成事实

## 6. Honest Limits

1. 不替代官方 Spec / llgo / domian-text-lit 全文  
2. Gin 等兼容路径未保证开箱  
3. ydb、LLGo、各 domain tag 未在本技能环境逐一实测  
4. 场景与路线 ≠ 产业全面落地  
5. playground ≠ Classfile/LLGo/复杂 Domain Text 工程场  
6. Mini/Full 摘要不能替代全文；Full 多 TODO  
7. 官方路径拼写为 `doc/domian-text-lit.md`（domain 误拼）  
8. autoclosure / autolambda 的官方 prose 文档尚未写入 `doc/`（1.8.0 仅 release + 提案 + 实现可查），答用户时标「已核实于实现，文档待补」  
9. `for..in` 正式规范见 `doc/for.md`（1.8.0 新增）；`for..range` 仍按 Go 语义  
10. 蒸馏参考：XGo v1.8.0，2026-11-29  

## 工作流入口

用户任务进入后 **只走 §5 Agentic Protocol**。
