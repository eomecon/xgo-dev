# XGo Classfile 框架

权威：[README § XGo Classfiles](https://github.com/goplus/xgo/blob/main/README.md#xgo-classfiles) · [doc/classfile.md](https://github.com/goplus/xgo/blob/main/doc/classfile.md)

## 理念（SDF）

```text
Don't define a language for specific domain.
Abstract domain knowledge for it.
```

不做 DSL；用 **classfile + class framework** 抽象领域知识（对 XGo ≈ `interface` 对 Go）。  
与 **LLGo/C·Python 互通** 正交：见 `llgo-interop.md`。日常 Classfile **默认 go 后端即可**。

## 机制（摘要）

- **project class**：应用唯一根；**work class**：多个工作单元  
- 框架自带 `gox.mod` 注册后缀 / 基类 / 可选 `ProtocolType`  
- 编译器生成 struct、`Main`/`MainEntry`、接线；用户文件用顶层 var/func 表达 OOP  
- 后缀须专用（`.yap` / `*_cmd.gox` 等），禁止独占裸 `*.gox`

| 领域 | 框架 | 后缀 | 模块 |
|------|------|------|------|
| Web | yap | `.yap` | `github.com/goplus/yap` |
| Web 测 | yaptest | `_ytest.gox` | 同上 |
| 数据库 | ydb | `_ydb.gox` | 同上（常标 TODO） |
| CLI | cobra | `*_app.gox`、`*_cmd.gox` | `github.com/goplus/cobra` |
| Shell | gsh | `.gsh` | 内置 / `github.com/qiniu/x/gsh` |
| 游戏 | spx | `.spx` | `github.com/goplus/spx` |
| AI | mcp / mcptest | `*_mcp.gox` 等 | `github.com/goplus/mcp` |
| 单测 | test | `*_test.gox` | 内置 |

CLI：`xgo get <模块>@latest`（旧文档 `gop` 同义）。

## Class fields（1.8 收紧）

classfile 顶层的 `var` 会被编译成 class 的 struct 字段：

```xgo
var (
	name1 V1      // class field
)

var (
	.name2 V2     // static variable（全局）
)
```

1.8 起的硬规则：

- **字段声明必须在函数之前**；否则编译错误。
- **普通 `var` 块只能有一个**；多个普通块不再被拆成“第一个是字段、其余是包级变量”，而是报错。
- 需要全局变量用 static 成员：`var ( .name2 V2 )`。
- 来源：release v1.8.0 + 提案 #2514；以 `doc/classfile.md` 与实测为准。

## autolambda（1.8，classfile 语法糖）

classfile 可在 `gox.mod` 中按命令 opt-in，省掉尾随 lambda 的 `=>`：

```
autolambda times(1), forEver(0), onKey(1)
```

```xgo
times 3 { … }          // 等价于 times 3, => { … }
forEver { … }          // 等价于 forEver => { … }
onKey KeySpace { … }   // 等价于 onKey KeySpace, => { … }
```

- 每条 `name(n)` 的 `n` 是**尾随 lambda 之前的非 lambda 参数个数**；实参个数必须完全匹配，否则按普通调用解析并报类型/参数错误。
- 指令须写在 project 定义之后；显式 `=>` 始终仍可用。
- **纯 parser 语法糖**：编译、类型检查、闭包捕获都不变；AST 仅多 `AutoLambda` 标记。
- 只对声明了 `autolambda` 的 classfile 命令生效；普通 `.xgo` 不受影响，不能全局开启。
- 来源：release v1.8.0 + 提案 #2828 + `goplus/mod` v0.22.1 实现；官方 `doc/classfile.md` 尚未写入，标「已核实于实现」。

## yap（HTTP）— Web 最佳路径

文件名即路由：`get.yap` → `GET /`；`get_p_#id.yap` → `GET /p/:id`。

```xgo
// get.yap
html `<html><body>Hello, YAP!</body></html>`
```

```xgo
// get_p_#id.yap
json {
	"id": ${id},
}
```

页面优先模板：

```xgo
yap "article", {
	"id": ${id},
}
```

对应 `yap/article_yap.html`（`{{.id}}`）。

```xgo
// main.yap
static "/foo", FS("public")
static "/"
run ":8080"
```

```sh
xgo mod init hello
xgo get github.com/goplus/yap@latest
xgo mod tidy
xgo run .
```

建议结构：`main.yap` + 若干 handler `.yap` + `yap/*_yap.html` + `*_ytest.gox`；复杂逻辑同包 `.xgo`/`.go`。

## yaptest

`mock` 或 `testServer` + `get` / `ret` / `json`。YAP v2 应用类型名多为 `AppV2`（以文档为准）。

## cobra（CLI）

```sh
xgo mod init hellocli
xgo get github.com/goplus/cobra@latest
```

文件名即子命令，分两类（官方 `doc/classfile.md`）：

- `*_app.gox`：项目类（project class），嵌入 `xcmd.App`
- `*_cmd.gox`：工作类（work class），每个文件一个子命令，嵌入 `xcmd.Command`

`gox.mod` 注册（`-prefix=Cmd_` 为生成类型加前缀，避免与常见标识符冲突）：

```
project *_app.gox App github.com/goplus/cobra/xcmd
class -prefix=Cmd_ *_cmd.gox Command
```

布局：`myapp_app.gox`（入口）+ `run_cmd.gox` / `build_cmd.gox`（子命令）→ `myapp run`、`myapp build`。  
`xgo mod tidy && xgo install .`

**待核对**：子命令体内的指令（如 `short`、字段 `flag:` tag、`run args =>`）未见于官方 classfile.md 正文；给具体片段前先对照 `goplus/cobra` 仓库示例，勿照搬旧 `gop` 写法。

## gsh

无需完整工程时：`example.gsh` 内写 shell 向语句，`xgo run ./example.gsh`。

## spx（STEM / 游戏）

`.spx`；事件如 `onStart` / `onMsg` + `broadcast` 做多角色对话。细节：[goplus/spx](https://github.com/goplus/spx)。

1.8 起若 spx 的 `gox.mod` 声明了 `autolambda`，可写 `onStart { … }`、`times 5 { … }` 省掉 `=>`；显式写法仍有效（见上节）。

## 选用

1. 用户点名 → 该 Classfile  
2. HTTP 未点名 → **yap**（默认 **不必** `-llgo`）  
3. 子命令 CLI → **cobra**；脚本感 → **gsh**；入门游戏 → **spx**  
4. 要调 C/Python 库 → 转 `llgo-interop.md`，与 Classfile 可同仓但模块初始化不同  
5. Go Web 框架存量 → 兼容路径，并说明非 Classfile 最佳路径  
6. ydb → 标风险，可 Go 侧访问数据  

## 学习顺序（README 两节合读）

1. Classfile：本地 `yap` 最小服务  
2. 需要再 LLGo：`xgo mod init -llgo` + chello/pyhello  

