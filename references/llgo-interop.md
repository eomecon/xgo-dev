# 导入 C/C++ 与 Python（LLGo 互通）

权威：[goplus/xgo README § Importing C/C++ and Python libraries](https://github.com/goplus/xgo/blob/main/README.md#importing-cc-and-python-libraries)  
深读：[llgo](https://github.com/goplus/llgo) · 字面量规范增量见 `spec-full.md`（多 TODO）

蒸馏参考日：2026-11-14。

## 与 Classfile 分工（硬边界）

| 能力 | 路径 | 编译后端 |
|------|------|----------|
| Web/CLI/游戏等领域应用 | Classfile（`classfiles.md`） | **默认 `go` 即可** |
| 调 C/C++、Python 库 | 本文件 | **必须 LLGo**（`xgo mod init -llgo`） |

先 Classfile 写应用；需要 torch/raylib/sqlite 等再开 LLGo。两条线不要混成「写 yap 必须 -llgo」。

## 编译器选择（已核实）

| 后端 | 角色 |
|------|------|
| **go** | 当前 XGo **默认** |
| **llgo** | XGo 团队；LLVM；接 C 生态（含 Python/JS）；**未来默认倾向** |
| **tinygo** | 小资源场景 |

LLGo 叙事边界：游戏、AI/数据科学、WebAssembly、嵌入式等。

## 开模块

```sh
xgo mod init -llgo YourModulePath
cd YourModulePath
xgo mod tidy
xgo run .
```

生成的 `go.mod` 会含 `go 1.21 // llgo …` 与 `require github.com/goplus/lib …`（版本随本机变化）。

## 最小示例

```xgo
import "c"
c.printf c"Hello world\n"   // c"…" = 以 NUL 结尾的 C 字符串
```

```xgo
import "py/std"
std.print py"Hello world"   // py"…" = Python 字符串
```

仓库 demo：`demo/_llgo/chello`、`pyhello`；更多：`pytensor`（py/torch）、`tetris`（c/raylib）、`sqlitedemo`（c/sqlite）。

## Agent 规则

1. 用户要 `import "c"` / `py/…` / `c"` / `py"` / torch/raylib → 本文件；强调 `-llgo`  
2. 仅问字面量语法存不存在 → 可短答 + 链 `spec-full.md`，实跑仍要 LLGo  
3. 默认模块（无 `-llgo`）不要假装能随意调 C/Python  
4. playground 一般不练 LLGo 互通；指向本地 demo  
5. 成熟度未在本技能环境实测 → 标待核对，引导 llgo 主页与官方 demo

## 自检

- [ ] 未要求「普通 yap 项目」必须 `-llgo`  
- [ ] 示例含 `xgo mod init -llgo` 或明确前提  
- [ ] Full Spec TODO 未当成完备 ABI 文档  
