# XGo 官方代码组织参考

> 蒸馏日 2026-12-05，基于 yap v2 和 cobra xcmd 官方仓库。
> 目的：看官方怎么组织纯血 XGo 项目，明天照着写。

## 1. yap 官方项目结构（HTTP Web）

### 1.1 最小博客示例

```
myblog/
├── main.yap              # 入口：run ":8888"
├── get.yap               # GET / → 首页
├── get_p_#id.yap         # GET /p/:id → 文章详情
├── yap/                  # 模板目录
│   └── article_yap.html  # 文章模板
└── xgo_autogen.go        # 编译器自动生成（不要手动改）
```

### 1.2 各文件内容

**main.yap**（入口）：
```xgo
run ":8888"
```

**get.yap**（首页）：
```xgo
html `<html><body>Hello, <a href="/p/123">YAP</a>!</body></html>`
```

**get_p_#id.yap**（文章详情）：
```xgo
yap "article", {
	"id": ${id},
}
```

**yap/article_yap.html**（模板）：
```html
<html>
<head><meta charset="utf-8"/></head>
<body>Article {{.id}}</body>
</html>
```

### 1.3 文件名路由规则

| 文件名 | 路由 | 说明 |
|--------|------|------|
| `get.yap` | `GET /` | 首页 |
| `get_p_#id.yap` | `GET /p/:id` | 参数用 `#` 而非 `:`（Windows 兼容） |
| `post_user.yap` | `POST /user` | POST 方法 |
| `main.yap` | 特殊 | 项目入口，配置 `run` / `static` |

### 1.4 yap 的 gox.mod（框架侧）

```
xgo 1.6

project .yap AppV2 github.com/goplus/yap
class .yap Handler

project _yap.gox App github.com/goplus/yap
project _yapt.gox App github.com/goplus/yap/ytest github.com/qiniu/x/test
class _yapt.gox Case

project _ytest.gox MainApp github.com/goplus/yap/ytest github.com/qiniu/x/test
class _ytest.gox CaseApp

project _ydb.gox AppGen github.com/goplus/yap/ydb github.com/qiniu/x/test
class _ydb.gox Class
```

**关键**：
- `.yap` 后缀 → AppV2 项目类 + Handler 工作类
- `_ytest.gox` → 测试框架
- `_ydb.gox` → 数据库框架（TODO）

### 1.5 yaptest 测试示例

**foo/get_p_#id.yap**（被测服务）：
```xgo
json {
	"id": ${id},
}
```

**foo/foo_ytest.gox**（测试代码）：
```xgo
mock "foo.com", new(AppV2)

id := "123"
get "http://foo.com/p/${id}"
ret 200
json {
	"id": id,
}
```

**指令说明**：
- `mock "host", new(AppV2)` → 创建 mock HTTP 服务器
- `get "url"` → 发送 GET 请求
- `ret 200` → 断言状态码
- `json {...}` → 断言响应 JSON

## 2. cobra 官方项目结构（CLI 工具）

### 2.1 最小 CLI 示例

```
mycli/
├── mycli_app.gox      # 项目类（入口）
├── run_cmd.gox        # "run" 子命令
├── build_cmd.gox      # "build" 子命令
├── go.mod
├── gox.mod            # 框架配置
└── xgo_autogen.go     # 编译器自动生成
```

### 2.2 gox.mod 配置

```
xgo 1.7

project *_app.gox App github.com/goplus/cobra/xcmd
class -prefix=Cmd_ *_cmd.gox Command
```

**关键**：
- `*_app.gox` → 项目类，嵌入 `xcmd.App`
- `*_cmd.gox` → 工作类，嵌入 `xcmd.Command`
- `-prefix=Cmd_` → 生成类型名加前缀（避免冲突）

### 2.3 各文件内容

**mycli_app.gox**（项目入口）：
```xgo
// 空文件即可，或配置全局 flag
```

**run_cmd.gox**（run 子命令）：
```xgo
short "Run the task"

flag: {
    "name": "n",
    "usage": "task name",
}

run args => {
    echo "Running: ${args[0]}"
}
```

**build_cmd.gox**（build 子命令）：
```xgo
short "Build the project"

run args => {
    echo "Building..."
}
```

### 2.4 编译器生成的结构

编译器会把上述文件生成：

```go
type App struct {
    xcmd.Command
}

type Cmd_run struct {
    xcmd.Command
    *App
}

type Cmd_build struct {
    xcmd.Command
    *App
}

func XGot_App_Main(app iAppProto, cmds ...iCommandProto) {
    // 注册所有子命令到 cobra
    // 执行 root.Execute()
}
```

### 2.5 运行方式

```sh
xgo mod init mycli
xgo get github.com/goplus/cobra@latest
xgo mod tidy
xgo run . run mytask    # 执行 run 子命令
xgo run . build         # 执行 build 子命令
```

## 3. 官方组织原则（蒸馏）

### 3.1 文件名即契约

| 框架 | 文件名规则 | 含义 |
|------|-----------|------|
| yap | `get.yap` / `post_user.yap` | HTTP 方法 + 路由 |
| yap | `main.yap` | 项目入口 |
| cobra | `*_app.gox` | 项目类（唯一） |
| cobra | `*_cmd.gox` | 子命令（一个文件一个） |
| yaptest | `*_ytest.gox` | 测试文件 |

### 3.2 目录结构原则

1. **入口文件在根目录**：`main.yap` / `*_app.gox`
2. **路由/命令文件在根目录**：`get.yap` / `run_cmd.gox`
3. **模板放子目录**：`yap/*.html`
4. **复杂逻辑放同包 `.xgo` / `.go`**：业务代码不要塞进 Classfile
5. **测试文件同目录**：`*_ytest.gox` 和 `.yap` 放一起

### 3.3 Classfile 内代码风格

**推荐**：
```xgo
// 简洁的指令式
json {"status": "ok"}
yap "article", {"id": ${id}}
run args => { echo "done" }
```

**不推荐**：
```xgo
// 不要写 Go 样板
package main
func main() {
    // ...
}
```

### 3.4 编译器自动生成

- `xgo_autogen.go` → 编译器生成，**不要手动修改**
- 包含：struct 定义、`Main` / `MainEntry` 方法、`XGot_*` 入口函数
- 每次 `xgo run` / `xgo build` 自动重新生成

## 4. 官方建议的项目模板

### 4.1 yap Web 项目

```sh
# 初始化
xgo mod init myweb
xgo get github.com/goplus/yap@latest

# 创建文件
cat > main.yap << 'EOF'
run ":8080"
EOF

cat > get.yap << 'EOF'
json {"message": "Hello YAP"}
EOF

# 运行
xgo mod tidy
xgo run .
```

### 4.2 cobra CLI 项目

```sh
# 初始化
xgo mod init mycli
xgo get github.com/goplus/cobra@latest

# 创建 gox.mod（或让框架提供）
cat > gox.mod << 'EOF'
xgo 1.7
project *_app.gox App github.com/goplus/cobra/xcmd
class -prefix=Cmd_ *_cmd.gox Command
EOF

# 创建项目类
touch mycli_app.gox

# 创建子命令
cat > run_cmd.gox << 'EOF'
short "Run task"
run args => {
    echo "Running: ${args[0]}"
}
EOF

# 运行
xgo mod tidy
xgo run . run mytask
```

## 5. 反模式（官方不推荐）

| 反模式 ❌ | 推荐 ✅ |
|----------|--------|
| 在 `.yap` 里写 `package main` | 直接写指令 |
| 在 `.yap` 里写 `func main()` | 用 `main.yap` 配置 `run` |
| 把所有路由写在一个文件 | 一个路由一个文件 |
| 在 Classfile 里写复杂业务逻辑 | 业务逻辑放同包 `.xgo` / `.go` |
| 手动改 `xgo_autogen.go` | 让编译器自动生成 |
| yap 项目加 `-llgo` | yap 用默认 go 后端 |

## 6. 官方仓库链接

- yap: https://github.com/goplus/yap
- yap demo: https://github.com/goplus/yap/tree/main/demo
- cobra: https://github.com/goplus/cobra
- cobra xcmd: https://pkg.go.dev/github.com/goplus/cobra/xcmd
- Classfile 文档: https://github.com/goplus/xgo/blob/main/doc/classfile.md

## 7. Agent 规则

1. 用户问"官方怎么组织" → 给 §1（yap）或 §2（cobra）的结构图
2. 用户要创建新项目 → 给 §4 的初始化命令
3. 用户写 Go 样板 → 用 §5 反模式纠正
4. 用户问文件名规则 → 给 §3.1 表格
5. 用户问 `xgo_autogen.go` → 强调"不要手动改"
