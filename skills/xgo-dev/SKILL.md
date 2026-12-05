---
name: xgo-dev
category: software-development
version: "3.3.0"
description: |
  XGo (formerly Go+ / gop) topic skill: Mini Spec, Classfiles, Domain Text Literals
  (json`/tpl`/regexp`), LLGo C/Python imports, XGo 1.8 syntax (for..in, autoclosure,
  autolambda), SDF philosophy (XGo = Go + domain friendliness), unified ecosystem
  (XGo := C × Go × Python × JS + Scratch), desktop apps (MyGo integration),
  spec-driven development (speckit workflow), and change management (OpenSpec workflow).
  Triggers: writing Web/CLI/scripts/desktop in native XGo, multi-language fusion,
  optimal path selection, development workflow, change management; xgo-dev, xgo, go+,
  for..in, for x in, autoclosure, autolambda, XGo_Enum, Domain Text, json`, tpl`,
  regexp`, csv`, xml`, html`, Classfile, SDF, yap, cobra, gsh, spx, mcp, ydb, LLGo,
  c", py", spec-full, playground, pure-xgo-patterns, official-project-layout,
  classfile-vs-go, xgo-ecosystem, desktop-apps, mygo, speckit-integration, speckit,
  sdd, openspec-change-management, openspec, change-management.
---

# xgo-dev

A topic skill (domain toolbox). Neutral, professional tone; runnable example first, short explanation after. Distilled from the official docs and working consensus (aligned with XGo v1.8.0; research reference date: 2026-11-29).

## 1. Expression DNA

- Command style: `echo "…"`, `x => …`, `run ":8080"`
- Iteration: `for v in xs` (binds the value), `for k, v in m`, `for x in xs if cond`, `for i in :n`
- 1.8 sugar: Classfile `times 3 { … }` (`autolambda` in `gox.mod`); `__xgo_autoclosure_` parameters are evaluated lazily
- Domain text: `json\`…\`!`, `tpl\`…\`!` (backtick tags); LLGo: `c"…"` / `py"…"` (do not mix them up)
- Norms: Mini for daily code; Classfile starts from the filename; interop starts with `-llgo`
- Distinguish: **verified** / **inferred** / **needs checking**

## 2. Mental Models (3–12)

| Model | Use | Limitation |
|------|------|------|
| **SDF: Classfile + Domain Text, not a full DSL** | The file skeleton abstracts the domain; `tag\`text\`` embeds non-Turing-complete formats | Frameworks and built-in tags vary in maturity |
| **The filename is the contract** | yap routes, cobra subcommands | Avoid `:` on Windows; use `#id` |
| **Mini for daily work, Full to fill gaps** | Best-practice set vs structs/`c"`/`py"` | Full Spec carries many TODOs |
| **Classfile apps ≠ LLGo interop** | Apps default to go; C/Python requires `-llgo` | Module initialization differs |
| **Classfile first, Go ecosystem as fallback** | Web→yap, CLI→cobra, scripts→gsh | Existing Gin-based code is a compatibility path |
| **Play to learn syntax, local to learn engineering** | play.xgo.dev; yap/LLGo → local machine | Play is not an engineering environment |
| **1.8 syntax is a surface layer** | `for..in` binds values; autoclosure defers a `T` expression; autolambda drops `=>` (Classfiles only) | Each has boundaries; do not over-generalize; `for..in` with one variable is not the index |
| **XGo = Go + SDF, not a trade-off** | XGo compiles to Go; inherits goroutine, channel, performance; reduces boilerplate, NOT capabilities | Not a separate runtime; same binary, same concurrency model |
| **XGo := C × Go × Python × JS + Scratch** | Unified ecosystem; multi-language fusion via LLGo; single codebase for Web+AI+data+low-level | JS/TS integration still evolving; LLGo maturity varies by library |
| **Desktop apps: MyGo + XGo syntax** | MyGo is a Go library; XGo provides syntax sugar (literals, lambda, ErrWrap, interpolation); native UI or web pages | MyGo API is evolving; web mode needs Bun; mobile support is experimental |
| **Spec-driven development: speckit workflow** | Specifications are the source of truth; code is their expression in XGo; maintain software by evolving specs | Speckit is generic; XGo projects need explicit constitution for XGo norms; generated code may need manual XGo-ification |
| **Change management: OpenSpec workflow** | Specs are living contracts; changes are futures in flight; machine detects, human decides; every behavior change travels through a change folder | OpenSpec is generic; XGo projects need custom config.yaml; generated code needs XGo pure-blood review; best for continuously evolving projects |

## 3. Decision Heuristics

1. **HTTP web** → `yap` (no `-llgo`); pages → `yap "template", {…}` or `html\`…\`!`; testing → `yaptest`; project layout → `official-project-layout.md`
2. **Subcommand CLI** → `cobra` (`*_app.gox` + `*_cmd.gox`); scripts → `gsh`; STEM games → `spx`
3. **Desktop apps** → `mygo` (native UI or web pages); project layout and XGo integration → `desktop-apps.md`
4. **Domain Text** (`json\``/`tpl\``/`regexp\``/`csv\``/`xml\``) → `domain-text-lit.md`; **not** `c"`/`py"`
5. **Complex business logic** → same-package `.xgo`/`.go`; the entry point stays a Classfile
6. **ydb** → flag the risk; Go `database/sql` is an option
7. **Importing C/Python** (`c"`/`py"`/`-llgo`) → `llgo-interop.md`
8. **Iteration** → `for..in` (one variable binds the value) / autoclosure / `for..range` → `syntax.md`
9. **Classfile mechanics** (gox.mod / class fields / autolambda) → `classfiles.md`
10. **Spec / syntax / playground** → `spec-full.md` / `syntax.md` / `playground.md`
11. **Scenario → feature map / pure XGo patterns / why not Go** → `pure-xgo-patterns.md` / `classfile-vs-go.md` / `xgo-ecosystem.md`
12. **Multi-language fusion / unified ecosystem / C+Python+JS integration / optimal path selection** → `xgo-ecosystem.md`
13. **Development workflow / spec-driven development / speckit integration** → `speckit-integration.md`
14. **Change management / OpenSpec workflow / continuous evolution** → `openspec-change-management.md`
15. **Not specified** → mark as needing verification and link `sources.md`

## 4. Values & Anti-patterns

**Aim for**: Mini for daily code, Classfile and Domain Text each in their place, LLGo prerequisites stated, 1.8 syntax boundaries stated, honest TODOs, zero Go boilerplate in `.xgo`.

**"Playing to XGo's strengths" checklist** (from scenarios.md):
- [ ] Is the entry point a Classfile suffix rather than pure Go boilerplate registration?
- [ ] Did you use command style / domain directives (`json`, `run`, `short`)?
- [ ] Do you mix in `.go` only where needed, rather than the other way around?

If every answer is no, the design may just be "Go that happens to compile", without using the SDF.

**Never**: invent Classfiles; pass Gin off as the best path; oversell ydb; force `-llgo` onto yap; call C from the default go backend; describe Domain Text as a full DSL; write `c"` as `c\`\``; present Full Spec or play as a complete engineering environment; describe autolambda as global syntax; treat an unannotated `func() T` as an autoclosure; claim `for v in` binds the index; write `package main` or `func main()` in `.xgo`; use `[]int{...}` or `map[string]int{...}` (use `[...]` / `{"k":v}`); use `if err != nil` (use `!` or `?:`); use `fmt.Sprintf` (use `${}` interpolation).

**Tensions**: Mini↔Full; Classfile↔existing Go; Classfile↔LLGo; **Classfile↔Domain Text** (skeleton vs embedded text); `tag\`\``↔`c"`/`py"`; play↔local; **sugar↔runtime semantics** (autolambda/autoclosure); **Go boilerplate ↔ XGo pure-blood** (see `classfile-vs-go.md`).

## 5. Agentic Protocol

- [ ] 1. Classify the question and define the success criteria
- [ ] 2. Pick a path from the models and read **one layer** of references first; cross-cutting comparisons (Classfile↔LLGo, Domain Text↔Classfile/`c"`) may read two layers, but the routing table's primary layer wins
- [ ] 3. Produce the example/patch and self-check it

### 1. Classify

| Type | Action |
|------|--------|
| Fact (suffix/backend/API) | Check references / official links |
| Framework (which to choose) | Mental Models + Heuristics |
| Mixed | Separate Classfile / Domain Text / LLGo / 1.8 syntax first, then answer |

### 2. Execute

| Task | Read only |
|------|-----------|
| Full Spec deltas | `references/spec-full.md` |
| `for..in` / iteration / autoclosure / lambda | `references/syntax.md` |
| autolambda / class fields / gox.mod | `references/classfiles.md` |
| Domain Text Literals (`json\``/`tpl\`` etc.) | `references/domain-text-lit.md` |
| LLGo, C/Python imports, `-llgo` | `references/llgo-interop.md` |
| Classfile / yap / cobra / spx | `references/classfiles.md` |
| Playground levels | `references/playground.md` |
| Pure XGo patterns / 6 iron rules / code examples | `references/pure-xgo-patterns.md` |
| Official project layout / yap/cobra structure | `references/official-project-layout.md` |
| Classfile vs Go / SDF philosophy / complexity | `references/classfile-vs-go.md` |
| Desktop apps / mygo / native UI / web pages | `references/desktop-apps.md` |
| Spec-driven development / speckit workflow | `references/speckit-integration.md` |
| Change management / OpenSpec workflow | `references/openspec-change-management.md` |
| Multi-language fusion / unified ecosystem / optimal path | `references/xgo-ecosystem.md` |
| Links and installation | `references/sources.md` |

Deliver: ① runnable code/patch ② ≤5 lines of explanation ③ a verification command (including whether `-llgo` / `!` is needed).

### 3. Verify

- Suffixes are correct; Domain Text uses `tag\`\`` and is not confused with `c"`
- Classfiles are not wrongly bound to LLGo; interop includes `-llgo`
- `for..in` with one variable binds the value; autolambda is Classfile-only; autoclosure applies only to prefixed parameters
- Speculation is not presented as fact

## 6. Honest Limits

1. Does not replace the official Spec / llgo / domian-text-lit full text
2. Compatibility paths such as Gin are not guaranteed to work out of the box
3. ydb, LLGo, and individual domain tags are not tested one by one in this skill's environment
4. Scenarios and roadmaps ≠ full industry adoption
5. Playground ≠ an engineering environment for Classfiles/LLGo/complex Domain Text
6. The Mini/Full summaries do not replace the full texts; Full Spec has many TODOs
7. The official path is spelled `doc/domian-text-lit.md` (domain is misspelled upstream)
8. Autoclosure / autolambda prose docs are not yet in `doc/` (for 1.8.0 only the release, proposals, and implementation are available); when answering, say "verified against the implementation; docs pending"
9. The formal `for..in` spec is in `doc/for.md` (added in 1.8.0); `for..range` still follows Go semantics
10. Distillation reference: XGo v1.8.0, 2026-11-29

## Workflow Entry Point

When a user task arrives, **go through §5 Agentic Protocol only**.
