# 使用场景与选型

官方三角：**工程 · STEM 教育 · 数据科学**。愿景：enable everyone to become a builder。  
公式：`XGo := C × Go × Python × JavaScript + Scratch`。

## 场景 → 默认路径

| 场景 | 默认 | 说明 |
|------|------|------|
| HTTP API / 小站 | **yap** | 文件名路由 + json/yap 模板；配 yaptest |
| 子命令工具 | **cobra** | `*_cmd.gox`；flag 用字段 tag |
| 运维小脚本 | **gsh** | `*.gsh`，可直接 `xgo run` |
| STEM / 2D 游戏入门 | **spx** | Scratch 兼容 |
| Agent / MCP 工具 | **mcp** | 多类 `*_tool.gox` 等 |
| 数据科学协作 | Go/XGo +（需时）LLGo/Python | 跨 C/Python：**必须** `-llgo`，见 `llgo-interop.md` |
| 大项目工程 | Mini Spec + 混编 `.go` | 工程底座来自 Go |

## 「发挥 XGo 优势」检查

做 Web/CLI 时自问：

- [ ] 入口是 Classfile 后缀，而非纯 Go 样板注册？
- [ ] 用了命令风格 / 领域指令（`json`、`run`、`short`）？
- [ ] 需要处才混编 `.go`，而不是反过来？

若答案全否，方案可能只是「碰巧能编译的 Go」，未用 SDF。

## 研究方向（输入决策，非承诺）

| 方向 | 含义 |
|------|------|
| Classfile / SDF | 继续领域框架，而非堆 DSL |
| LLGo | 未来默认编译器倾向；C/Python/JS、Wasm、嵌入式等边界 |
| AI-native | MCP Classfile、面向框架的 Copilot 等生态探索 |
| Mini Spec | 保持可掌握的最小图灵完备实践集 |

**边界**：场景与路线是设计目标；不等于已在各行业全面投产。ydb/LLGo 细节需另核。

## 核心张力（保留，不调和）

- 极简日常语法 ↔ 完整 Go 语义仍在  
- Classfile 最佳路径 ↔ 存量 Go Web/CLI 生态  
- LLGo 愿景 ↔ 当前默认仍多为官方 `go`
