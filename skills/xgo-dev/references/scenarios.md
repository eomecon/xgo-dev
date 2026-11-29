# Use cases and selection

The official triangle: **engineering · STEM education · data science**. The vision: enable everyone to become a builder.
The formula: `XGo := C × Go × Python × JavaScript + Scratch`.

## Scenario → default path

| Scenario | Default | Notes |
|------|------|------|
| HTTP API / small site | **yap** | Filename routing + json/yap templates; pair with yaptest |
| Subcommand tool | **cobra** | `*_cmd.gox`; flags via field tags |
| Ops scripts | **gsh** | `*.gsh`, runs directly with `xgo run` |
| STEM / intro 2D games | **spx** | Scratch-compatible |
| Agent / MCP tools | **mcp** | Various `*_tool.gox` etc. |
| Data-science collaboration | Go/XGo + (when needed) LLGo/Python | For C/Python: **requires** `-llgo`, see `llgo-interop.md` |
| Large engineering projects | Mini Spec + mixed `.go` | The engineering foundation comes from Go |

## "Playing to XGo's strengths" checklist

When doing web/CLI work, ask yourself:

- [ ] Is the entry point a Classfile suffix rather than pure Go boilerplate registration?
- [ ] Did you use command style / domain directives (`json`, `run`, `short`)?
- [ ] Do you mix in `.go` only where needed, rather than the other way around?

If every answer is no, the design may just be "Go that happens to compile", without using the SDF.

## Research directions (input to decisions, not commitments)

| Direction | Meaning |
|------|------|
| Classfile / SDF | Keep building domain frameworks rather than piling up DSLs |
| LLGo | The likely future default compiler; boundaries such as C/Python/JS, Wasm, embedded |
| AI-native | Ecosystem exploration such as the MCP Classfile and framework-oriented Copilots |
| Mini Spec | Keep a learnable, minimal Turing-complete practice set |

**Boundary**: scenarios and roadmaps are design goals; they do not mean full production adoption across every industry. ydb/LLGo details need separate verification.

## Core tensions (kept, not reconciled)

- Minimal everyday syntax ↔ full Go semantics are still there
- Classfile best path ↔ the existing Go web/CLI ecosystem
- LLGo vision ↔ the current default is still mostly the official `go`
