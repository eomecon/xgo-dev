# OpenSpec Change Management 集成指南

> 蒸馏日 2026-12-05，基于 OpenSpec v2.3.0 和 Spec-Growth v1.6。
> 核心问题：如何用 OpenSpec 的 change 管理流程管理 XGo 项目的演进。

## 1. OpenSpec 是什么

**OpenSpec** 是一个轻量级的规范框架，帮助团队和 AI 编码代理创建、细化和管理软件规范。

**核心理念**：
- 规范是**活的契约**（living contract）
- 变更是**飞行中的未来**（future in flight）
- 机器检测，人类决策（The machine detects, the human decides）

**官方数据**：
- 76.4k GitHub stars
- 每 2 秒创建一个新规范
- 每月 265,000+ 开发者使用

**官方仓库**：https://github.com/Fission-AI/OpenSpec

## 2. OpenSpec 核心工作流

### 2.1 五步流程

```
/openspec-explore     → 探索问题，理解代码库
/openspec-propose     → 起草 proposal.md, specs/, design.md, tasks.md
/openspec-apply-change → 实现规范中的任务
/openspec-verify-change → 检查实现是否匹配规范
/openspec-archive-change → 归档已完成的变更
```

### 2.2 各命令说明

| 命令 | 输入 | 输出 | 说明 |
|------|------|------|------|
| `/openspec-explore` | 自然语言描述 | 理解文档 | 探索问题空间，理解现有代码 |
| `/openspec-propose` | 想法/需求 | `proposal.md` + `specs/` + `design.md` + `tasks.md` | 起草完整变更提案 |
| `/openspec-apply-change` | `tasks.md` | 代码实现 | 按任务列表实现变更 |
| `/openspec-verify-change` | 代码 + 规范 | 验证报告 | 检查实现是否匹配规范 |
| `/openspec-archive-change` | 已验证的变更 | 归档记录 | 归档已完成的变更 |

## 3. Spec-Growth：基于 OpenSpec 的变更管理

**Spec-Growth** 是基于 OpenSpec 构建的规范锚定变更管理系统。

**核心理念**：
> 每个行为变更都通过一个 change 文件夹传递，带有机器可读的元数据，不变量生活在确定性门控中——而不是代理可能忘记的散文。

**官方仓库**：https://github.com/NicolasSchkurko/Spec-Growth

### 3.1 Spec-Growth 命令

| 命令 | 角色 |
|------|------|
| `/spec-add` | 起草变更：proposal、delta spec、元数据、替代方案。**不写代码** |
| `/spec-triage` | Bug 或差异 → 你决定哪边是对的 → 用回归测试修复变更 |
| `/spec-apply` | 在分支上实现一个变更：测试 + 绿色证据 |
| `/spec-verify` | 门控 + 并行每变更语义审计 + 技术简报的教学回述 |
| `/spec-explain` | 用真实的 `file:line` 追踪解释现有行为 |
| `/spec-gate` | 测量和记录——默认静态，`--run-tests` 获取证据。**不修复任何东西** |
| `/spec-deps-graph` | 未归档的内容：声明的依赖图 + 每个活规范和飞行中变更的一行描述 |
| `/spec-resolve` | 遍历等待人类的内容：批准、决策、冲突、豁免 |

### 3.2 Change 文件夹结构

```
.changes/
└── add-user-auth/           # 变更 ID（kebab-case）
    ├── proposal.md          # 为什么做这个变更
    ├── spec.md              # 规范（delta spec）
    ├── design.md            # 技术设计
    ├── tasks.md             # 任务列表
    ├── metadata.yaml        # 机器可读元数据
    │   ├── status: draft|in-progress|review|done|archived
    │   ├── priority: P0|P1|P2|P3
    │   ├── depends-on: [other-change-id]
    │   └── tags: [feature, api, ui]
    └── evidence/            # 验证证据
        ├── tests.log
        └── gate.log
```

### 3.3 状态机

```
draft → in-progress → review → done → archived
         ↓
      blocked (等待依赖)
```

## 4. XGo + OpenSpec 集成

### 4.1 项目初始化

```bash
# 安装 OpenSpec CLI
npm install -g @fission-ai/openspec@latest

# 初始化 XGo 项目
cd my-xgo-app
openspec init

# 配置 OpenSpec（openspec/config.yaml）
cat > openspec/config.yaml << 'EOF'
project:
  name: my-xgo-app
  language: xgo
  framework: yap  # 或 cobra / gsh / spx / mygo
  
rules:
  - name: xgo-pure-blood
    description: 使用 XGo 纯血语法，零 Go 样板
    patterns:
      - no-package-main
      - no-if-err-nil
      - use-literals
      - use-errwrap
      
  - name: classfile-first
    description: Classfile 优先
    patterns:
      - yap-filename-routing
      - cobra-filename-subcommand
      
templates:
  proposal: .openspec/templates/proposal.md
  spec: .openspec/templates/spec.md
  design: .openspec/templates/design.md
  tasks: .openspec/templates/tasks.md
EOF
```

### 4.2 创建变更示例

```bash
# 添加新功能
/spec-add "为博客 API 添加分页功能"

# 生成的 change 文件夹
.changes/
└── add-pagination/
    ├── proposal.md
    ├── spec.md
    ├── design.md
    ├── tasks.md
    └── metadata.yaml
```

### 4.3 Proposal 示例（XGo 项目）

```markdown
# Proposal: 为博客 API 添加分页功能

## 为什么
当前 API 返回所有文章，随着文章数量增长，性能会下降。
需要添加分页功能，支持 `?page=1&limit=10` 参数。

## 什么
- GET /posts 支持 `page` 和 `limit` 查询参数
- 默认 page=1, limit=10
- 返回分页元数据：total, page, limit, has_more

## 不做什么
- 不改变现有文章数据结构
- 不添加排序功能（后续变更）
- 不添加过滤功能（后续变更）

## 替代方案
1. **游标分页**：更复杂，适合实时数据流
2. **无限滚动**：前端实现，不适合 API
3. **选择偏移分页**：简单，适合博客场景

## 影响
- 向后兼容：是（默认参数）
- 破坏性变更：否
- 需要迁移：否
```

### 4.4 Spec 示例（XGo 项目）

```markdown
# Spec: 分页功能

## 用户故事

### US-1: 获取第一页
作为用户，我想要获取第一页文章，以便浏览最新内容。

**验收标准**：
- GET /posts?page=1&limit=10 返回前 10 篇文章
- 响应包含 `total`, `page`, `limit`, `has_more`
- `has_more` 为 true（如果还有更多）

### US-2: 获取后续页
作为用户，我想要获取后续页文章，以便浏览更多内容。

**验收标准**：
- GET /posts?page=2&limit=10 返回第 11-20 篇文章
- `has_more` 根据剩余文章数决定

### US-3: 默认参数
作为用户，我不想每次都指定分页参数。

**验收标准**：
- GET /posts 等同于 GET /posts?page=1&limit=10

## 非功能需求
- 响应时间 < 100ms
- 支持最大 limit=100
```

### 4.5 Design 示例（XGo 项目）

```markdown
# Design: 分页功能

## 架构
- 框架：XGo yap Classfile
- 路由：`get_posts.yap`（已存在，需修改）
- 存储：内存 map（已存在）

## 文件变更

### 修改 get_posts.yap
```xgo
// 解析查询参数
page := query.page ?: 1
limit := query.limit ?: 10

// 限制 limit 范围
if limit > 100 {
    limit = 100
}

// 计算偏移
offset := (page - 1) * limit

// 获取文章列表
all_posts := []
for id, post in posts {
    all_posts <- {"id": id, ...post}
}

// 分页
total := len(all_posts)
page_posts := all_posts[offset:offset+limit]
has_more := offset + limit < total

// 返回
json {
    "data": page_posts,
    "pagination": {
        "total": total,
        "page": page,
        "limit": limit,
        "has_more": has_more,
    }
}
```

## XGo 特性使用
- 可选参数：`?:` 提供默认值
- 字面量：`{...}` 构建 JSON
- 切片操作：`all_posts[offset:offset+limit]`
- 字符串插值：不需要（纯 JSON 响应）
```

### 4.6 Tasks 示例（XGo 项目）

```markdown
# Tasks: 分页功能

## Phase 1: 实现
- [ ] 修改 get_posts.yap 解析 page 和 limit 参数
- [ ] 实现分页逻辑（offset/limit）
- [ ] 返回分页元数据

## Phase 2: 测试
- [ ] 测试默认参数（page=1, limit=10）
- [ ] 测试自定义参数（page=2, limit=5）
- [ ] 测试边界情况（limit > 100）
- [ ] 测试空列表

## Phase 3: 文档
- [ ] 更新 API 文档
- [ ] 添加示例请求/响应

## 依赖
- 无外部依赖
- 可并行：Phase 2 和 Phase 3
```

### 4.7 Metadata 示例

```yaml
# metadata.yaml
id: add-pagination
status: in-progress
priority: P1
created: 2026-12-05
updated: 2026-12-05
depends-on: []
tags:
  - feature
  - api
  - pagination
owner: developer
reviewers:
  - team-lead
```

## 5. XGo 项目的 OpenSpec 最佳实践

### 5.1 Proposal 阶段

**必须包含**：
- 为什么做这个变更（动机）
- 做什么（范围）
- 不做什么（排除）
- 替代方案（决策记录）
- 影响评估（向后兼容、破坏性变更）

**XGo 特有考虑**：
- 是否影响 Classfile 结构？
- 是否需要修改 gox.mod？
- 是否涉及 LLGo 互操作？

### 5.2 Spec 阶段

**关注 WHAT，不涉及 HOW**：
- 用户故事（As a..., I want..., so that...）
- 验收标准（Given/When/Then）
- 非功能需求（性能、安全、可用性）

**XGo 特有考虑**：
- 文件名路由是否需要变更？
- 是否需要新的 Domain Text？
- 错误处理策略（ErrWrap ! / ?:）

### 5.3 Design 阶段

**技术决策**：
- 文件变更列表
- 代码示例（XGo 纯血写法）
- XGo 特性使用

**XGo 特有决策**：
- Classfile 选择（yap/cobra/gsh/spx/MyGo）
- 文件名路由设计
- Domain Text 使用
- Lambda 和 autoclosure 使用

### 5.4 Apply 阶段

**实现原则**：
- 零 Go 样板（无 package main / func main）
- 极简字面量（[1,2,3] / {"k":1}）
- 优雅错误（! / ?:）
- 字符串插值（"${var}"）
- Lambda（x => x*2）

### 5.5 Verify 阶段

**XGo 项目检查清单**：
- [ ] 所有 .xgo 文件遵循 Mini Spec
- [ ] 所有 Classfile 有 gox.mod
- [ ] 所有 LLGo 代码标注 `-llgo`
- [ ] 所有 Domain Text 使用 `tag\`\`` 语法
- [ ] 无 Go 样板代码
- [ ] 使用 XGo 纯血语法
- [ ] 测试通过
- [ ] 文档更新

### 5.6 Archive 阶段

**归档内容**：
- 变更 ID
- 完成日期
- 验证证据（测试日志、门控日志）
- 学到的经验

## 6. 与 XGo 技能的集成

### 6.1 决策流程

```
用户要管理 XGo 项目变更？
├─ 新功能/新变更 → 使用 OpenSpec 完整流程
│   ├─ /spec-add（起草变更）
│   ├─ /spec-apply（实现变更）
│   ├─ /spec-verify（验证变更）
│   └─ 归档
│
├─ Bug 修复 → 使用 /spec-triage
│   ├─ 确定哪边是对的（规范 vs 代码）
│   ├─ 修复变更
│   └─ 添加回归测试
│
├─ 理解现有行为 → 使用 /spec-explain
│   └─ 用 file:line 追踪解释行为
│
└─ 查看依赖 → 使用 /spec-deps-graph
    └─ 查看未归档的变更和依赖关系
```

### 6.2 与 XGo Reference 的映射

| OpenSpec 阶段 | XGo Reference |
|---------------|---------------|
| Proposal | `xgo-ecosystem.md`（场景→路径）<br>`classfile-vs-go.md`（SDF 哲学） |
| Spec | `pure-xgo-patterns.md`（6 条铁律） |
| Design | `official-project-layout.md`（项目结构）<br>`classfiles.md`（Classfile 机制） |
| Apply | `syntax.md`（语法速查）<br>`domain-text-lit.md`（Domain Text）<br>`llgo-interop.md`（LLGo） |
| Verify | `pure-xgo-patterns.md`（反模式对照） |

## 7. OpenSpec vs Speckit

| 维度 | OpenSpec | Speckit |
|------|----------|---------|
| **定位** | 轻量级规范框架 | 规范驱动开发工具 |
| **核心理念** | 规范是活的契约 | 规范是首要工件 |
| **工作流** | 5 步（explore→propose→apply→verify→archive） | 9 步（constitution→specify→clarify→plan→checklist→tasks→analyze→implement→converge） |
| **变更管理** | 内置 change 文件夹 + 状态机 | 无显式变更管理 |
| **适用场景** | 持续演进的项目 | 一次性功能开发 |
| **XGo 集成** | 需要自定义 constitution | 需要自定义 constitution |

**选择建议**：
- **持续演进的项目**（如博客 API、SaaS 平台）→ OpenSpec
- **一次性功能开发**（如新功能、原型）→ Speckit
- **两者结合**：用 OpenSpec 管理变更生命周期，用 Speckit 实现具体功能

## 8. 诚实边界

- OpenSpec 是通用规范框架，不是 XGo 特有的
- XGo 项目使用 OpenSpec 时，需要在 config.yaml 中明确 XGo 规范
- OpenSpec 生成的代码需要人工审查，确保遵循 XGo 纯血语法
- Spec-Growth 是基于 OpenSpec 的扩展，提供了更细粒度的变更管理
- OpenSpec 的 change 管理适合持续演进的项目，不适合一次性脚本

## 9. Agent 规则

1. 用户问"如何用 OpenSpec 管理 XGo 项目" → 给 §4 的集成示例
2. 用户问"OpenSpec 工作流是什么" → 给 §2 的核心工作流
3. 用户问"如何创建变更" → 给 §4.2-4.7 的完整示例
4. 用户问"如何验证变更" → 给 §5.5 的 verify 检查清单
5. 用户问"OpenSpec vs Speckit" → 给 §7 的对比表
6. 涉及 OpenSpec 命令 → 强调查看官方文档 https://openspec.dev/
