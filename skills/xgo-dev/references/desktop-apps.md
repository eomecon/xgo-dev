# 桌面应用开发：MyGo 集成指南

> 蒸馏日 2026-12-05，基于 MyGo v0.x（2026 年热门项目）。
> 核心问题：如何用 XGo 写桌面应用，融合 MyGo 的跨平台能力和 XGo 的语法优势。

## 1. MyGo 是什么

**MyGo** 是用 Go 开发桌面应用的框架，支持两种 UI 模式：

| 模式 | 技术栈 | 适用场景 |
|------|--------|---------|
| **Web 页面** | 系统 WebView（WKWebView/WebKitGTK/WebView2）+ 前端（HTML/CSS/JS） | 富文档、复杂交互、现有 Web 代码 |
| **原生 UI** | 纯 Go（`ui` 包）+ GPU 绘制 | 工具、设置、检查器、实用程序 |

**核心优势**：
- **纯 Go，无 cgo**：单一二进制，几 MB 大小
- **跨平台**：macOS/Linux/Windows + iOS/Android
- **低资源占用**：原生 UI 窗口秒开，内存占用小
- **类型化 IPC**：Go 服务绑定，自动生成 TypeScript 客户端
- **丰富的桌面 API**：窗口、菜单、托盘、对话框、通知、自动更新等

**官方仓库**：https://github.com/egoist/mygo

## 2. XGo + MyGo：语法融合

MyGo 是 Go 库，XGo 可以直接使用（因为 XGo 编译为 Go）。但 XGo 的语法优势可以让 MyGo 代码更简洁。

### 2.1 原生 UI 示例（XGo 纯血写法）

**Go 原版**（~20 行）：
```go
package main

import (
    "fmt"
    "github.com/egoist/mygo"
    "github.com/egoist/mygo/ui"
)

type counter struct{ n int }

func (s *counter) view(c *ui.Context) {
    ui.Column(c).Fill().Center().Gap(12).Children(func() {
        ui.Text(c, fmt.Sprint(s.n)).FontSize(40).Bold()
        if ui.PrimaryButton(c, "Increment").Clicked() {
            s.n++
        }
    })
}

func main() {
    s := &counter{}
    mygo.App.WhenReady(func() {
        mygo.NewWindow(mygo.WindowOptions{
            Title:   "Counter",
            Content: ui.View(s.view),
        })
    })
    if err := mygo.App.Run(); err != nil {
        log.Fatal(err)
    }
}
```

**XGo 纯血写法**（~15 行）：
```xgo
// main.xgo
import "github.com/egoist/mygo"
import "github.com/egoist/mygo/ui"

type counter struct{ n int }

func (s *counter) view(c *ui.Context) {
    ui.Column(c).Fill().Center().Gap(12).Children => {
        ui.Text(c, "${s.n}").FontSize(40).Bold()
        if ui.PrimaryButton(c, "Increment").Clicked() {
            s.n++
        }
    }
}

s := &counter{}
mygo.App.WhenReady => {
    mygo.NewWindow {
        Title:   "Counter",
        Content: ui.View(s.view),
    }
}
mygo.App.Run()!  // ErrWrap，无需 if err != nil
```

**用到的 XGo 特性**：
- ✅ 无 `package main` / `func main()`
- ✅ 字面量 `{Title: "Counter"}` 替代 `mygo.WindowOptions{...}`
- ✅ Lambda `=>` 替代 `func() {...}`
- ✅ 字符串插值 `"${s.n}"` 替代 `fmt.Sprint(s.n)`
- ✅ ErrWrap `!` 替代 `if err != nil { log.Fatal(err) }`

### 2.2 Web 页面示例（XGo + TypeScript）

**Go 后端**（XGo 写法）：
```xgo
// main.xgo
import "github.com/egoist/mygo"

type Greeter struct{}

// Greet returns a greeting.
func (Greeter) Greet(name string) string { return "Hello, ${name}" }

mygo.Bind(Greeter{})
mygo.App.WhenReady => {
    mygo.NewWindow {
        Title: "Hello",
        URL:   "/",
    }
}
mygo.App.Run()!
```

**TypeScript 前端**（自动生成类型）：
```ts
// frontend/src/main.ts
import { Greeter } from "../mygo"; // 自动生成

document.body.textContent = await Greeter.greet("Ada");
```

**项目结构**：
```
my-app/
├── main.xgo           # XGo 后端
├── frontend/          # Web 前端
│   ├── src/
│   │   └── main.ts
│   ├── index.html
│   └── package.json
├── mygo.config.ts     # MyGo 配置
└── go.mod
```

### 2.3 混合模式（Web + 原生 UI）

MyGo 允许同一个应用混合使用两种 UI 模式：

```xgo
// main.xgo
import "github.com/egoist/mygo"
import "github.com/egoist/mygo/ui"

// 窗口 1：Web 页面
mygo.App.WhenReady => {
    mygo.NewWindow {
        Title: "Dashboard",
        URL:   "/dashboard",
    }
    
    // 窗口 2：原生 UI
    mygo.NewWindow {
        Title:   "Settings",
        Content: ui.View(settingsView),
    }
}

func settingsView(c *ui.Context) {
    ui.Column(c).Gap(8).Children => {
        ui.Text(c, "Settings").FontSize(24).Bold()
        // ... 设置项
    }
}

mygo.App.Run()!
```

## 3. 场景→路径选择

| 场景 | 推荐模式 | 为什么 |
|------|---------|--------|
| **数据可视化工具** | 原生 UI | 快速启动，低内存，GPU 绘制图表 |
| **文档编辑器** | Web 页面 | 富文本编辑、复杂布局、现有 Web 代码 |
| **系统工具/设置** | 原生 UI | 秒开、低资源、系统风格一致 |
| **仪表盘/监控** | Web 页面 | 复杂图表、实时更新、Web 生态 |
| **IDE/编辑器** | 混合 | 原生 UI 做侧边栏，Web 做编辑器 |
| **游戏工具** | 原生 UI + Game 插件 | 游戏循环、输入处理、GPU 绘制 |

## 4. XGo 特性在 MyGo 中的应用

### 4.1 Domain Text：内嵌配置

```xgo
// config.xgo
cfg := json`{
    "window": {
        "title": "My App",
        "width": 800,
        "height": 600
    },
    "theme": "dark"
}`!

mygo.App.WhenReady => {
    mygo.NewWindow {
        Title:  cfg.window.title,
        Width:  cfg.window.width,
        Height: cfg.window.height,
    }
}
```

**用到的 XGo 特性**：
- ✅ `json\`\`` Domain Text：编译期校验 JSON
- ✅ `!` 静态校验：编译期保证合法 JSON
- ✅ 字段访问：`cfg.window.title`

### 4.2 字面量：简化结构体

```xgo
// Go 写法
mygo.NewWindow(mygo.WindowOptions{
    Title:   "Hello",
    Width:   800,
    Height:  600,
    Content: ui.View(view),
})

// XGo 写法
mygo.NewWindow {
    Title:   "Hello",
    Width:   800,
    Height:  600,
    Content: ui.View(view),
}
```

### 4.3 Lambda：简化回调

```xgo
// Go 写法
mygo.App.WhenReady(func() {
    // ...
})

button.OnClick(func() {
    // ...
})

// XGo 写法
mygo.App.WhenReady => {
    // ...
}

button.OnClick => {
    // ...
}
```

### 4.4 ErrWrap：简化错误处理

```xgo
// Go 写法
if err := mygo.App.Run(); err != nil {
    log.Fatal(err)
}

// XGo 写法
mygo.App.Run()!
```

## 5. 项目结构建议

### 5.1 原生 UI 项目

```
my-app/
├── main.xgo           # 入口
├── views/             # UI 视图
│   ├── home.xgo
│   └── settings.xgo
├── models/            # 数据模型
│   └── counter.xgo
├── go.mod
└── mygo.json          # MyGo 配置
```

### 5.2 Web 页面项目

```
my-app/
├── main.xgo           # Go 后端
├── services/          # Go 服务
│   └── greeter.xgo
├── frontend/          # Web 前端
│   ├── src/
│   │   ├── main.ts
│   │   └── App.tsx
│   ├── index.html
│   └── package.json
├── go.mod
└── mygo.config.ts
```

### 5.3 混合项目

```
my-app/
├── main.xgo           # 入口
├── native/            # 原生 UI
│   ├── toolbar.xgo
│   └── sidebar.xgo
├── web/               # Web 页面
│   ├── dashboard.xgo  # Go 服务
│   └── frontend/      # Web 前端
├── shared/            # 共享代码
│   └── models.xgo
├── go.mod
└── mygo.config.ts
```

## 6. 与其他 XGo 特性的融合

### 6.1 Classfile + MyGo

虽然 MyGo 不是 Classfile 框架，但可以用 XGo 的 Classfile 思维组织代码：

```xgo
// app.xgo（项目类）
var (
    title = "My App"
)

func init() {
    mygo.App.WhenReady => {
        mygo.NewWindow {
            Title:   title,
            Content: ui.View(homeView),
        }
    }
}
```

### 6.2 for..in + 原生 UI

```xgo
func listView(c *ui.Context) {
    items := ["Apple", "Banana", "Cherry"]
    
    ui.Column(c).Children => {
        for item in items {
            ui.Text(c, item)
        }
    }
}
```

### 6.3 autoclosure + 条件渲染

```xgo
func conditionalView(c *ui.Context) {
    ui.Column(c).Children => {
        if showHeader {
            ui.Text(c, "Header").Bold()
        }
        
        for item in items {
            ui.Text(c, item)
        }
    }
}
```

## 7. 决策流程

```
要写桌面应用？
├─ 需要复杂交互/富文本/现有 Web 代码 → Web 页面模式
├─ 需要快速启动/低资源/工具类 → 原生 UI 模式
├─ 两者都需要 → 混合模式
└─ 不确定 → 先用原生 UI，需要时加 Web 页面
```

## 8. 诚实边界

- MyGo 是 Go 库，不是 XGo 特有的。XGo 只是提供语法糖
- MyGo 的原生 UI 工具包还在快速迭代，API 可能变化
- Web 页面模式需要 Bun（前端工具链）
- 移动端支持（iOS/Android）是实验性的
- MyGo 不使用 cgo，但某些插件（如 SQLite）可能有原生依赖

## 9. Agent 规则

1. 用户问"写桌面应用" → 给 §2 的代码示例 + §3 的场景选择
2. 用户问"MyGo 怎么用" → 给 §1 的介绍 + §2 的 XGo 写法
3. 用户问"原生 UI vs Web" → 给 §3 的场景→路径表
4. 用户问"XGo 特性怎么用" → 给 §4 的特性应用示例
5. 用户问"项目结构" → 给 §5 的结构建议
6. 涉及 MyGo API → 强调查看官方文档 https://github.com/egoist/mygo
