# Spec-Driven Development (SDD) 集成指南

> 蒸馏日 2026-12-05，基于 GitHub Spec Kit。
> 核心问题：如何将 speckit 开发设计流程引入 XGo 项目，实现规范驱动开发。

## 1. Spec-Driven Development 是什么

**Spec-Driven Development (SDD)** 是 GitHub 提出的开发方法论，核心思想：

> **规范是首要工件，代码是其在特定语言和框架中的表达。维护软件意味着演进规范。**

传统开发：代码为王，规范是脚手架，用完即弃  
SDD：规范为王，代码是规范的表达，规范持续演进

**官方文档**：https://github.github.io/spec-kit/

## 2. Speckit 核心流程

### 2.1 完整流程（9 步）

```
1. /speckit.constitution  → 定义项目原则（一次性）
2. /speckit.specify       → 写功能规范（WHAT/WHY）
3. /speckit.clarify       → 解决规范中的歧义（可选质量门）
4. /speckit.plan          → 创建技术实现计划（HOW）
5. /speckit.checklist     → 生成质量检查清单（可选质量门）
6. /speckit.tasks         → 生成依赖排序的任务列表
7. /speckit.analyze       → 跨工件一致性检查（可选质量门）
8. /speckit.implement     → 执行实现
9. /speckit.converge      → 评估实现与规范的差距
```

### 2.2 简化流程（5 步，适合小功能）

```
1. /speckit.specify       → 写功能规范
2. /speckit.plan          → 创建技术计划
3. /speckit.tasks         → 生成任务列表
4. /speckit.implement     → 执行实现
5. /speckit.converge      → 评估差距
```

### 2.3 各命令说明

| 命令 | 输入 | 输出 | 说明 |
|------|------|------|------|
| `/speckit.constitution` | 项目原则 | `constitution.md` | 定义架构原则、技术约束、质量标准 |
| `/speckit.specify` | 自然语言描述 | `spec.md` | 定义 WHAT/WHY，不涉及技术栈 |
| `/speckit.clarify` | `spec.md` | 更新 `spec.md` | 问 5 个针对性问题，解决歧义 |
| `/speckit.plan` | `spec.md` | `plan.md` + 设计工件 | 定义 HOW，包含技术栈、架构、数据模型 |
| `/speckit.checklist` | `spec.md` | `checklist.md` | 生成"需求单元测试"清单 |
| `/speckit.tasks` | `plan.md` | `tasks.md` | 生成依赖排序的任务列表，标记可并行任务 |
| `/speckit.analyze` | 所有工件 | 一致性报告 | 检查工件间的一致性 |
| `/speckit.implement` | `tasks.md` | 代码 | 按依赖顺序执行任务 |
| `/speckit.converge` | 代码 + 工件 | 差距报告 | 评估实现与规范的差距，追加剩余任务 |

## 3. XGo + Speckit 集成

### 3.1 项目初始化

```bash
# 安装 speckit
uv tool install specify-cli

# 初始化 XGo 项目
specify init my-xgo-app --integration copilot
cd my-xgo-app

# 定义项目原则
/speckit-constitution 使用 XGo 纯血语法，零 Go 样板代码。
优先使用 Classfile（yap/cobra/gsh/spx）。
Web 用 yap，CLI 用 cobra，桌面应用用 MyGo。
遵循 Mini Spec 最佳实践，使用 for..in、lambda、ErrWrap。
```

### 3.2 Constitution 示例（XGo 项目）

```markdown
# Project Constitution

## 技术栈
- 语言：XGo (v1.8.0+)
- Web 框架：yap（Classfile）
- CLI 框架：cobra（Classfile）
- 桌面应用：MyGo（Go 库 + XGo 语法糖）
- 数据库：ydb 或 Go database/sql

## 代码规范
- 零 Go 样板：无 `package main` / `func main()`
- 极简字面量：`[1,2,3]` / `{"k":1}`
- 优雅错误：`v := f()!` 或 `v := f()?:0`
- 字符串插值：`"${var}"` 替代 `fmt.Sprintf`
- Lambda：`x => x*2` 替代 `func(x int) int { return x*2 }`

## 架构原则
- 文件名即契约（yap 路由、cobra 子命令）
- Classfile 优先，Go 生态作为后备
- 领域驱动：SDF（Specific Domain Friendliness）
- 统一生态：XGo := C × Go × Python × JS + Scratch

## 质量标准
- 所有 .xgo 文件必须遵循 Mini Spec
- 所有 Classfile 必须有 gox.mod
- 所有 LLGo 代码必须明确标注 `-llgo`
- 所有 Domain Text 必须使用 `tag\`\`` 语法
```

### 3.3 Specify 示例（XGo Web API）

```bash
/speckit-specify 开发一个博客 API，支持：
- 文章列表（GET /posts）
- 文章详情（GET /posts/:id）
- 创建文章（POST /posts）
- 更新文章（PUT /posts/:id）
- 删除文章（DELETE /posts/:id）
使用 XGo yap Classfile，JSON 格式，内存存储。
```

生成的 `spec.md`：

```markdown
# Feature Specification: Blog API

## Overview
A RESTful blog API built with XGo yap Classfile.

## User Stories

### US-1: List Posts
As a user, I want to see all blog posts so that I can browse content.

**Acceptance Criteria:**
- GET /posts returns JSON array of posts
- Each post has id, title, content, created_at
- Empty list returns []

### US-2: Get Post Detail
As a user, I want to see a specific post so that I can read it.

**Acceptance Criteria:**
- GET /posts/:id returns post JSON
- Non-existent id returns 404
- Response matches list item format

### US-3: Create Post
As an admin, I want to create a post so that I can publish content.

**Acceptance Criteria:**
- POST /posts with title and content creates post
- Returns created post with generated id
- Missing title/content returns 400

### US-4: Update Post
As an admin, I want to update a post so that I can edit content.

**Acceptance Criteria:**
- PUT /posts/:id updates post
- Returns updated post
- Non-existent id returns 404

### US-5: Delete Post
As an admin, I want to delete a post so that I can remove content.

**Acceptance Criteria:**
- DELETE /posts/:id deletes post
- Returns 204 No Content
- Non-existent id returns 404

## Non-Functional Requirements
- Response time < 100ms
- JSON format for all responses
- In-memory storage (no database)
```

### 3.4 Plan 示例（XGo 技术实现）

```bash
/speckit-plan 使用 XGo yap Classfile，文件名路由。
内存存储用 map[string]Post。
错误处理用 ErrWrap !。
```

生成的 `plan.md`：

```markdown
# Technical Plan: Blog API

## Architecture
- Framework: XGo yap Classfile
- Routing: Filename-based (get_posts.yap, post_posts.yap, etc.)
- Storage: In-memory map[string]Post
- Error Handling: XGo ErrWrap (!)

## File Structure
```
blog-api/
├── main.yap              # run ":8080"
├── get_posts.yap         # GET /posts
├── get_posts_#id.yap     # GET /posts/:id
├── post_posts.yap        # POST /posts
├── put_posts_#id.yap     # PUT /posts/:id
├── delete_posts_#id.yap  # DELETE /posts/:id
├── models.xgo            # Post struct + storage
└── gox.mod               # yap Classfile config
```

## Data Model
```xgo
// models.xgo
type Post struct {
    ID        string
    Title     string
    Content   string
    CreatedAt string
}

var posts = map[string]*Post
```

## API Contracts

### GET /posts
Response: `[{id, title, content, created_at}, ...]`

### GET /posts/:id
Response: `{id, title, content, created_at}`
Error: 404 `{error: "not found"}`

### POST /posts
Request: `{title, content}`
Response: `{id, title, content, created_at}`
Error: 400 `{error: "missing fields"}`

### PUT /posts/:id
Request: `{title?, content?}`
Response: `{id, title, content, created_at}`
Error: 404 `{error: "not found"}`

### DELETE /posts/:id
Response: 204 No Content
Error: 404 `{error: "not found"}`

## XGo Features Used
- Filename routing: `get_posts_#id.yap` → `GET /posts/:id`
- Domain Text: `json\`...\`` for inline JSON
- ErrWrap: `!` for error propagation
- String interpolation: `"${id}"` for dynamic values
- Lambda: `=>` for callbacks
```

### 3.5 Tasks 示例

生成的 `tasks.md`：

```markdown
# Tasks: Blog API

## Phase 1: Setup
- [ ] Initialize XGo project: `xgo mod init blog-api`
- [ ] Add yap dependency: `xgo get github.com/goplus/yap@latest`
- [ ] Create gox.mod with yap Classfile config

## Phase 2: Data Model
- [ ] Create models.xgo with Post struct
- [ ] Initialize in-memory storage map

## Phase 3: List Posts (US-1)
- [ ] Create get_posts.yap
- [ ] Return JSON array of all posts
- [ ] Test: empty list returns []

## Phase 4: Get Post Detail (US-2)
- [ ] Create get_posts_#id.yap
- [ ] Return post JSON or 404
- [ ] Test: existing post returns JSON
- [ ] Test: non-existent post returns 404

## Phase 5: Create Post (US-3)
- [ ] Create post_posts.yap
- [ ] Parse request body
- [ ] Generate ID, store post
- [ ] Return created post or 400
- [ ] Test: valid request creates post
- [ ] Test: missing fields returns 400

## Phase 6: Update Post (US-4)
- [ ] Create put_posts_#id.yap
- [ ] Update post fields
- [ ] Return updated post or 404
- [ ] Test: existing post updates
- [ ] Test: non-existent post returns 404

## Phase 7: Delete Post (US-5)
- [ ] Create delete_posts_#id.yap
- [ ] Delete post from storage
- [ ] Return 204 or 404
- [ ] Test: existing post deletes
- [ ] Test: non-existent post returns 404

## Phase 8: Polish
- [ ] Add main.yap with `run ":8080"`
- [ ] Test all endpoints with curl
- [ ] Add error handling for invalid JSON
```

### 3.6 Implement 示例

```bash
/speckit-implement
```

生成的代码：

```xgo
// main.yap
run ":8080"
```

```xgo
// models.xgo
type Post struct {
    ID        string
    Title     string
    Content   string
    CreatedAt string
}

var posts = map[string]*Post{}
```

```xgo
// get_posts.yap
result := []
for id, post in posts {
    result <- {
        "id": id,
        "title": post.Title,
        "content": post.Content,
        "created_at": post.CreatedAt,
    }
}
json result
```

```xgo
// get_posts_#id.yap
post := posts[${id}]
if post == nil {
    status 404
    json {"error": "not found"}
} else {
    json {
        "id": ${id},
        "title": post.Title,
        "content": post.Content,
        "created_at": post.CreatedAt,
    }
}
```

## 4. XGo 项目的 SDD 最佳实践

### 4.1 Constitution 阶段

**必须包含**：
- XGo 版本（v1.8.0+）
- Classfile 选择（yap/cobra/gsh/spx/MyGo）
- 代码规范（6 条铁律）
- 架构原则（SDF、文件名即契约）

**可选包含**：
- LLGo 使用场景（C/Python 互操作）
- Domain Text 使用规范
- 测试策略（yaptest）

### 4.2 Specify 阶段

**关注 WHAT/WHY，不涉及技术栈**：
- 用户故事（As a..., I want..., so that...）
- 验收标准（Given/When/Then）
- 非功能需求（性能、安全、可用性）

**XGo 特有考虑**：
- 是否需要文件名路由？
- 是否需要 Classfile？
- 是否需要 LLGo（C/Python 互操作）？

### 4.3 Plan 阶段

**技术决策**：
- 选择 Classfile（yap/cobra/gsh/spx）或纯 .xgo
- 选择存储方案（内存/文件/数据库）
- 选择错误处理策略（ErrWrap ! / ?: / or）

**XGo 特有决策**：
- 文件名路由设计（get_posts_#id.yap）
- Domain Text 使用（json\`\` / regexp\`\`）
- Lambda 和 autoclosure 使用

### 4.4 Tasks 阶段

**XGo 项目任务特点**：
- 文件即路由，任务按文件组织
- Classfile 任务包括 gox.mod 配置
- LLGo 任务包括 `-llgo` 模块初始化
- Domain Text 任务包括编译期校验

### 4.5 Implement 阶段

**XGo 代码生成原则**：
- 零 Go 样板（无 package main / func main）
- 极简字面量（[1,2,3] / {"k":1}）
- 优雅错误（! / ?:）
- 字符串插值（"${var}"）
- Lambda（x => x*2）

### 4.6 Converge 阶段

**XGo 项目检查清单**：
- [ ] 所有 .xgo 文件遵循 Mini Spec
- [ ] 所有 Classfile 有 gox.mod
- [ ] 所有 LLGo 代码标注 `-llgo`
- [ ] 所有 Domain Text 使用 `tag\`\`` 语法
- [ ] 无 Go 样板代码
- [ ] 使用 XGo 纯血语法

## 5. 与 XGo 技能的集成

### 5.1 决策流程

```
用户要开发 XGo 项目？
├─ 新功能/新项目 → 使用 speckit 完整流程
│   ├─ /speckit-constitution（定义 XGo 原则）
│   ├─ /speckit-specify（定义 WHAT/WHY）
│   ├─ /speckit-plan（定义 HOW，选择 Classfile）
│   ├─ /speckit-tasks（生成任务列表）
│   ├─ /speckit-implement（生成 XGo 代码）
│   └─ /speckit-converge（检查 XGo 规范）
│
├─ 小功能/快速原型 → 使用简化流程
│   ├─ /speckit-specify
│   ├─ /speckit-plan
│   ├─ /speckit-tasks
│   └─ /speckit-implement
│
└─ 已有项目 → 使用 speckit 增量开发
    ├─ /speckit-constitution（捕获现有原则）
    ├─ /speckit-specify（新功能规范）
    └─ 继续流程
```

### 5.2 与 XGo Reference 的映射

| Speckit 阶段 | XGo Reference |
|--------------|---------------|
| Constitution | `pure-xgo-patterns.md`（6 条铁律）<br>`classfile-vs-go.md`（SDF 哲学） |
| Specify | `xgo-ecosystem.md`（场景→路径） |
| Plan | `official-project-layout.md`（项目结构）<br>`classfiles.md`（Classfile 机制） |
| Tasks | `pure-xgo-patterns.md`（代码示例） |
| Implement | `syntax.md`（语法速查）<br>`domain-text-lit.md`（Domain Text）<br>`llgo-interop.md`（LLGo） |
| Converge | `pure-xgo-patterns.md`（反模式对照） |

## 6. 诚实边界

- Speckit 是通用开发流程，不是 XGo 特有的
- XGo 项目使用 speckit 时，需要在 constitution 中明确 XGo 规范
- Speckit 生成的代码需要人工审查，确保遵循 XGo 纯血语法
- Speckit 的 `/speckit-implement` 生成的代码可能包含 Go 样板，需要手动改为 XGo 纯血写法
- Speckit 的 `/speckit-converge` 需要人工检查 XGo 特有规范（Classfile、Domain Text、LLGo）

## 7. Agent 规则

1. 用户问"如何用 speckit 开发 XGo 项目" → 给 §3 的集成示例
2. 用户问"speckit 流程是什么" → 给 §2 的核心流程
3. 用户问"constitution 怎么写" → 给 §3.2 的 XGo constitution 示例
4. 用户问"如何生成 XGo 代码" → 给 §3.6 的 implement 示例
5. 用户问"如何检查 XGo 规范" → 给 §4.6 的 converge 检查清单
6. 涉及 speckit 命令 → 强调查看官方文档 https://github.github.io/spec-kit/
