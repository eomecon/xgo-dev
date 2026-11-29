# 官方来源与工具

查语法/框架前优先这些（写答案时带链接，便于用户复核）。

| 用途 | URL |
|------|-----|
| 官网 | https://xgo.dev/ |
| Playground（免安装试跑） | https://play.xgo.dev/ |
| 教程 | https://tutorial.xgo.dev/ |
| 语言仓库 | https://github.com/goplus/xgo |
| 最新 release（对齐 v1.8.0） | https://github.com/goplus/xgo/releases/tag/v1.8.0 |
| Quick Start | https://github.com/goplus/xgo/blob/main/doc/docs.md |
| `for` 语句（1.8 正式） | https://github.com/goplus/xgo/blob/main/doc/for.md → `syntax.md` |
| autoclosure 提案 | https://github.com/goplus/xgo/issues/2818 → `syntax.md` |
| auto lambda 提案 | https://github.com/goplus/xgo/issues/2828 → `classfiles.md` |
| class fields 提案 | https://github.com/goplus/xgo/issues/2514 → `classfiles.md` |
| Mini Spec（日常最佳实践） | https://github.com/goplus/xgo/blob/main/doc/spec-mini.md → 摘要 `references/spec-mini.md` |
| Full Spec（完备面；多 TODO） | https://github.com/goplus/xgo/blob/main/doc/spec.md → 摘要 `references/spec-full.md` |
| yap 等 Web Classfile | https://github.com/goplus/yap |
| README：导入 C/Python | https://github.com/goplus/xgo/blob/main/README.md#importing-cc-and-python-libraries → `llgo-interop.md` |
| README：Classfiles | https://github.com/goplus/xgo/blob/main/README.md#xgo-classfiles → `classfiles.md` |
| LLGo | https://github.com/goplus/llgo |
| Classfile 详解 | https://github.com/goplus/xgo/blob/main/doc/classfile.md |
| Domain Text Literals | https://github.com/goplus/xgo/blob/main/doc/domian-text-lit.md → `domain-text-lit.md` |

## 安装（摘要）

需 Go 1.19+（以官方 docs 为准）。常见方式：

- macOS/Linux：`brew install xgo`
- 源码：clone `goplus/xgo` 后跑 `./all.bash`

CLI 主命令现为 **`xgo`**；旧文可能写 `gop`。

版本提示（2026-11-29）：当前对齐 v1.8.0（2026-11-20 发布）；**v1.7.6 已被 retract**，升级直接到 1.8.0。macOS 可 `brew upgrade xgo`。

## 验证习惯

- 学语法：https://play.xgo.dev/ + `references/playground.md` 关卡
- 单文件：`xgo run hello.xgo`
- 项目目录：`xgo run .`
- 不确定语义：先 playground 再写入用户仓库；Classfile 工程直接本地
