# Official sources and tools

Prefer these before checking syntax or frameworks (include links in answers so the user can verify).

| Purpose | URL |
|------|-----|
| Homepage | https://xgo.dev/ |
| Playground (run without installing) | https://play.xgo.dev/ |
| Tutorials | https://tutorial.xgo.dev/ |
| Language repo | https://github.com/goplus/xgo |
| Latest release (aligned with v1.8.0) | https://github.com/goplus/xgo/releases/tag/v1.8.0 |
| Quick Start | https://github.com/goplus/xgo/blob/main/doc/docs.md |
| `for` statement (formal in 1.8) | https://github.com/goplus/xgo/blob/main/doc/for.md → `syntax.md` |
| autoclosure proposal | https://github.com/goplus/xgo/issues/2818 → `syntax.md` |
| auto lambda proposal | https://github.com/goplus/xgo/issues/2828 → `classfiles.md` |
| class fields proposal | https://github.com/goplus/xgo/issues/2514 → `classfiles.md` |
| Mini Spec (daily best practices) | https://github.com/goplus/xgo/blob/main/doc/spec-mini.md → summary `references/spec-mini.md` |
| Full Spec (complete surface; many TODOs) | https://github.com/goplus/xgo/blob/main/doc/spec.md → summary `references/spec-full.md` |
| Web Classfiles such as yap | https://github.com/goplus/yap |
| README: importing C/Python | https://github.com/goplus/xgo/blob/main/README.md#importing-cc-and-python-libraries → `llgo-interop.md` |
| README: Classfiles | https://github.com/goplus/xgo/blob/main/README.md#xgo-classfiles → `classfiles.md` |
| LLGo | https://github.com/goplus/llgo |
| Classfile guide | https://github.com/goplus/xgo/blob/main/doc/classfile.md |
| Domain Text Literals | https://github.com/goplus/xgo/blob/main/doc/domian-text-lit.md → `domain-text-lit.md` |

## Installation (summary)

Requires Go 1.19+ (defer to the official docs). Common options:

- macOS/Linux: `brew install xgo`
- From source: clone `goplus/xgo` and run `./all.bash`

The CLI command is now **`xgo`**; older material may say `gop`.

Version note (2026-11-29): aligned with v1.8.0 (released 2026-11-20); **v1.7.6 has been retracted**, so upgrade straight to 1.8.0. On macOS, `brew upgrade xgo`.

## Verification habits

- Learning syntax: https://play.xgo.dev/ + the levels in `references/playground.md`
- Single file: `xgo run hello.xgo`
- Project directory: `xgo run .`
- Unsure about semantics: try the playground first, then write to the user's repo; Classfile projects go straight to local
