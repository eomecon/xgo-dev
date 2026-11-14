# Domain Text Literals 蒸馏

权威全文（仓库文件名拼写为 **domian**）：  
https://github.com/goplus/xgo/blob/main/doc/domian-text-lit.md  

蒸馏参考日：2026-11-14。

## 定位

在通用代码里 **内嵌领域文本**（JSON/XML/正则/TPL/自定义格式等）：编译期检查、高亮、工具可理解语义。  
灵感来自 Markdown 代码块，但语法刻意不完全等同 Markdown，以免 XGo 无法嵌进 Markdown。

**术语选择**：叫 Domain Text Literals，**不叫 DSL**——这些格式通常非图灵完备，是对通用语言的 **补充**，不是另造一门完整语言。与 Classfile（SDF）并列支撑「领域友好」，机制不同：

| | Domain Text Literal | Classfile |
|--|---------------------|-----------|
| 形态 | `tag\`content\`` | 专用后缀文件（`.yap` 等） |
| 作用 | 嵌数据/文法/标记文本 | 抽象应用骨架与领域 API |
| 扩展 | 包内全局 `New(string)` | `gox.mod` + 基类 |

另：`c"…"` / `py"…"` 属 **LLGo 互通字符串**（见 `llgo-interop.md` / `spec-full.md`），语法是前缀引号，**不是**本文的 `tag\`…\`` 形态。

## 语法

```xgo
result := domainTag`content`

result := domainTag`> param1, param2
content
`

// 静态且应永真有效 → 加 !（失败则 panic）
config := json`{"port": 8080}`!
```

无 `!` 时按返回值处理 error（与文档一致；动态/`${}` 场景显式处理）。

## 编译模型（已核实）

```text
json`{"key": "value"}`  →  json.New(`{"key": "value"}`)
```

`domainTag` = 包名；该包须有全局 `func New(string) …`（可带 error）。

## 内置格式（官方列举）

| Tag | 用途 | 备注 |
|-----|------|------|
| `tpl` | 文法式文本处理（相对正则更清晰） | 见仓库 `tpl/README.md` |
| `json` | 内联 JSON | 例：`config.port` |
| `xml` | XML 文档 | |
| `csv` | 表格数据 | |
| `html` | HTML 解析 | 需 `golang.org/x/net/html` |
| `regexp` | 正则 | `pattern.matchString(…)` |
| `regexposix` | POSIX 正则 | |

示例（静态 + `!`）：

```xgo
config := json`{
	"server": "localhost",
	"port": 8080
}`!

pattern := regexp`^[a-z]+\[[0-9]+\]$`!
```

```xgo
grammar := tpl`
expr = term % ("+" | "-")
term = INT % ("*" | "/")
`!
```

## 自定义格式

包内实现 `New(string) (T, error)`（或文档允许的返回形），再：

```xgo
import "myproject/sql"
query := sql`
SELECT id, name FROM users WHERE active = true
`!
```

## 最佳实践（官方）

1. 静态字面量用 `!` 尽早失败  
2. 动态/可能失败的显式处理 error  
3. 字面量只承载该领域文本，不混杂无关逻辑  
4. 编辑器开对应高亮；自定义格式写清文档  

工具收益：`xgo fmt`、IDE、静态分析可理解嵌入文本（非普通字符串）。

## Agent 规则

1. 问 domain text / `json\`` / `tpl\`` / `regexp\`` / 领域文本字面量 → **本文件**  
2. 问 yap/spx 框架 → `classfiles.md`，可一句对比「文件骨架 vs 内嵌文本」  
3. 问 `c"`/`py"` → **不是**本机制；转 `llgo-interop.md`  
4. 勿把 Domain Text Literals 说成「又造了一门完整 DSL 语言」  
5. 自定义格式必须提到 `New(string)` 约定  

## 自检

- [ ] 示例用反引号 `tag\`…\``，未与 `c"` 混淆  
- [ ] 静态例优先带 `!` 并说明 panic 语义  
- [ ] 官方文件名拼写 `domian-text-lit.md` 链对  
