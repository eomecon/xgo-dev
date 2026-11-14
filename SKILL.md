---
name: xgo-dev
category: software-development
version: "2.5.1"
description: |
  XGo（原 Go+ / gop）主题技能：Mini Spec、Classfile、Domain Text Literals（json`/`tpl`/`regexp`）、
  LLGo 导入 C/Python。触发：原生 XGo 写 Web/CLI/脚本、发挥 XGo 优势；xgo-dev、xgo、go+、
  Domain Text、json`、tpl`、regexp`、csv`、xml`、html`、Classfile、SDF、yap、cobra、gsh、
  spx、mcp、ydb、LLGo、c"、py"、spec-mini、spec-full、playground。
---

# xgo-dev

主题技能（领域工具箱）。中性专业口吻；先可跑示例，后短说明。蒸馏自官方文档与会话共识（调研参考日：2026-11-14）。

## 1. Expression DNA

- 命令风格：`echo "…"`、`x => …`、`run ":8080"`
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
11. **Classfile / gox.mod** → `classfiles.md`
12. **场景** → `scenarios.md`
13. **未写清** → 标待核对，链 `sources.md`；Domain Text 官方文件名拼写为 `domian-text-lit.md`（勿自行改正）

## 4. Values & Anti-patterns

**追求**：Mini 日常、Classfile 与 Domain Text 各用其位、LLGo 前提写清、TODO 诚实。

**不做**：编造 Classfile；Gin 冒充最佳；吹 ydb；yap 强绑 LLGo；默认 go 调 C；把 Domain Text 说成完整 DSL；把 `c"` 写成 `c\`\``；Full/play 冒充完备工程场。

**张力**：Mini↔Full；Classfile↔存量 Go；Classfile↔LLGo；**Classfile↔Domain Text**（骨架 vs 内嵌文本）；`tag\`\``↔`c"`/`py"`；play↔本机。

## 5. Agentic Protocol

- [ ] 1. 分类问题并定成功标准
- [ ] 2. 按模型选路径，**优先只读一层** reference；跨线对照（Classfile↔LLGo、Domain Text↔Classfile/`c"`）可取两层，仍以路由表主层为准
- [ ] 3. 产出示例/补丁并自检

### 1. 分类

| 类型 | 动作 |
|------|------|
| 事实（后缀/后端/API） | 对照 references / 官方链接 |
| 框架（怎么选） | Mental Models + Heuristics |
| 混合 | 先分清 Classfile / Domain Text / LLGo，再给方案 |

### 2. 执行

| 任务 | 只读 |
|------|------|
| Mini Spec | `references/spec-mini.md` |
| Full Spec 增量 | `references/spec-full.md` |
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
- 未把推测写成事实

## 6. Honest Limits

1. 不替代官方 Spec / llgo / domian-text-lit 全文  
2. Gin 等兼容路径未保证开箱  
3. ydb、LLGo、各 domain tag 未在本技能环境逐一实测  
4. 场景与路线 ≠ 产业全面落地  
5. playground ≠ Classfile/LLGo/复杂 Domain Text 工程场  
6. Mini/Full 摘要不能替代全文；Full 多 TODO  
7. 官方路径拼写为 `doc/domian-text-lit.md`（domain 误拼）  
8. 蒸馏参考：2026-11-14  

## 工作流入口

用户任务进入后 **只走 §5 Agentic Protocol**。
