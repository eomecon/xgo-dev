# XGo 纯血模式：六条铁律与反模式

> 蒸馏日 2026-12-05，对齐 XGo v1.8.0。
> 目标：写 `.xgo` 时**零 Go 样板**，每条铁律落到具体场景。
> 场景→特性映射：见 `references/xgo-ecosystem.md`。

## 1. 六条铁律（速记）

| # | 铁律 | 反模式（禁） | 纯血写法 |
|---|------|------------|---------|
| 1 | 去样板 | `package main` + `func main()` | 顶层直接写逻辑 |
| 2 | 极简字面量 | `[]int{1,2,3}` / `map[string]int{...}` | `[1,2,3]` / `{"k":1}` |
| 3 | 优雅错误 | `if err != nil { return err }` | `v := f()!` 或 `v := f()?:0` |
| 4 | 字符串插值 | `fmt.Sprintf("%s=%d", k, v)` | `"${k}=${v}"` |
| 5 | Lambda | `func(x int) int { return x*2 }` | `x => x*2` |
| 6 | LLGo 融合 | 写 Cgo 包装层 | `import "c"` / `py.std.xxx`（需 `-llgo`） |

## 2. 场景代码示例（纯血，可直接跑）

### 2.1 数据脚本：CSV → JSON 过滤

```xgo
// csv2json.xgo — xgo run csv2json.xgo
import "encoding/csv"
import "os"

f, err := os.Open("data.csv")!
defer f.Close()
rows := csv.NewReader(f).ReadAll()!

// 跳过表头，过滤空行，转 map
result := [{"name": r[0], "age": r[1]} for r in rows[1:] if r[0] != ""]

echo "共 ${len(result)} 条有效记录"
for row in result {
    echo "${row.name} -> ${row.age}"
}
```

**用到了**：字面量 `[{...}]`、`for..in` + `if` 过滤、`!` 错误传播、`${}` 插值、命令式 `echo`。

### 2.2 配置文件：Domain Text 内嵌 JSON

```xgo
// config.xgo
cfg := json`{
    "host": "localhost",
    "port": 8080,
    "debug": true
}`!

echo "启动 ${cfg.host}:${cfg.port}，debug=${cfg.debug}"
```

**用到了**：`json\`\`` Domain Text、`!` 静态校验（编译期保证合法 JSON）。

### 2.3 Web API：yap 最小服务

```xgo
// main.yap
run ":8080"
```

```xgo
// get.yap
json {"status": "ok", "time": "2026-12-05"}
```

```xgo
// get_p_#id.yap
json {
    "id": ${id},
    "msg": "item ${id}"
}
```

**用到了**：yap 文件名路由、`json {...}` 指令、`${id}` 插值。**不需要** `-llgo`。

### 2.4 CLI 工具：cobra 子命令

```gox
// mycli_app.gox
project mycli App github.com/goplus/cobra/xcmd
```

```gox
// run_cmd.gox
short "Run the task"

flag: {
    "name": "n",
    "usage": "task name",
}

run args => {
    echo "Running task: ${args[0]}"
}
```

**用到了**：cobra Classfile、文件名即子命令、`flag:` 字段标签。

### 2.5 运维脚本：gsh

```xgo
// deploy.gsh — xgo run deploy.gsh
echo "Deploying to prod..."
run "git pull origin main"
run "docker build -t app:latest ."
run "docker-compose up -d"
echo "Done."
```

**用到了**：gsh 脚本模式、命令式 `run`。

### 2.6 正则解析：Domain Text regexp

```xgo
// parse.xgo
pattern := regexp`^(\d{4})-(\d{2})-(\d{2})$`!

tests := ["2026-12-05", "invalid", "2025-01-01"]
for s in tests {
    if pattern.matchString(s) {
        echo "✓ ${s}"
    } else {
        echo "✗ ${s}"
    }
}
```

**用到了**：`regexp\`\`` Domain Text、`!` 静态校验、`for..in`。

### 2.7 LLGo：调 C 库（sqlite）

```sh
xgo mod init -llgo myapp
xgo mod tidy
```

```xgo
// sqlite_demo.xgo
import "c"

c.printf c"Connecting to SQLite...\n"
// 实际调 sqlite3_open 等 C API
```

**用到了**：`-llgo` 模块、`c"..."` C 字符串、`import "c"`。**必须** `-llgo`。

### 2.8 LLGo：调 Python（numpy）

```xgo
// py_demo.xgo
import "py/std"
import "py/numpy"

arr := numpy.array py"[1, 2, 3, 4, 5]"
mean := numpy.mean(arr)
std.print py"Mean: ${mean}"
```

**用到了**：`py"..."` Python 字符串、`import "py/..."`。**必须** `-llgo`。

### 2.9 autoclosure（1.8）：惰性条件

```xgo
// wait.xgo
func waitUntil(__xgo_autoclosure_cond func() bool) {
    for !cond() {
        // 等待
    }
}

ready := false
go func() {
    sleep 2
    ready = true
}()

waitUntil ready  // 传 bool 表达式，自动包成 closure
echo "Ready!"
```

**用到了**：`__xgo_autoclosure_` 前缀、惰性求值。

### 2.10 autolambda（1.8）：DSL 风格

```gox
// gox.mod（spx 项目）
project spx_game App github.com/goplus/spx
autolambda times(1), onStart(0)
```

```xgo
// game.spx
onStart {
    echo "Game started!"
}

times 5 {
    echo "Loop"
}
```

**用到了**：autolambda 省略 `=>`、Classfile only。

## 3. 反模式对照（禁 vs 推荐）

| 禁 ❌ | 推荐 ✅ |
|------|--------|
| `package main` + `func main()` | 顶层直接写 |
| `[]int{1, 2, 3}` | `[1, 2, 3]` |
| `map[string]int{"a": 1}` | `{"a": 1}` |
| `if err != nil { return err }` | `v := f()!` |
| `fmt.Sprintf("x=%d", x)` | `"x=${x}"` |
| `func(x int) int { return x*2 }` | `x => x*2` |
| 写 Cgo 包装层 | `import "c"` + `-llgo` |
| yap 项目加 `-llgo` | yap 用默认 go 后端 |

## 4. 决策流程（明天写代码前过一遍）

```
要写什么？
├─ 数据脚本 / 配置解析 → 单文件 .xgo + 字面量 + ErrWrap + Domain Text
├─ Web API → yap Classfile（.yap）
├─ CLI 工具 → cobra Classfile（*_app.gox + *_cmd.gox）
├─ 运维脚本 → gsh（.gsh）
├─ 游戏 → spx（.spx）
├─ 调 C/Python → LLGo（xgo mod init -llgo）
└─ 不确定 → 先问：需要文件名路由吗？需要子命令吗？需要 C/Python 吗？
```

## 5. 诚实边界

- `${expr}` 插值在**双引号和反引号字符串**里都支持（官方 `goodbye-printf.md`）
- `for..in` 单变量绑定**值**，不是索引（1.8 正式 spec 在 `doc/for.md`）
- autoclosure / autolambda 官方 prose 文档尚未写入 `doc/`，依据 1.8.0 release + 提案核实
- LLGo 路径（`c"` / `py"`）**必须** `-llgo`，不要和 Domain Text `tag\`\`` 混淆
- yap / cobra / gsh **不需要** `-llgo`，默认 go 后端即可

## 6. Agent 规则

1. 用户问"明天用什么特性" → 给 `xgo-ecosystem.md` 的场景→特性对照表
2. 用户给具体场景 → 从 §2 挑对应代码示例
3. 用户写 Go 样板 → 用 §3 反模式对照纠正
4. 涉及 C/Python → 强调 `-llgo`，不要误用 Domain Text 语法
5. 涉及 yap/cobra/gsh → 走 Classfile 路径，不要加 `-llgo`
