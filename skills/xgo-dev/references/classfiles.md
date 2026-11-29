# XGo Classfile frameworks

Authoritative: [README § XGo Classfiles](https://github.com/goplus/xgo/blob/main/README.md#xgo-classfiles) · [doc/classfile.md](https://github.com/goplus/xgo/blob/main/doc/classfile.md)

## Philosophy (SDF)

```text
Don't define a language for specific domain.
Abstract domain knowledge for it.
```

Do not build a DSL; use a **classfile + class framework** to abstract domain knowledge (to XGo roughly what `interface` is to Go).
Orthogonal to **LLGo / C·Python interop**: see `llgo-interop.md`. Everyday Classfiles work fine with the **default go backend**.

## Mechanics (summary)

- **project class**: the single root of an application; **work class**: multiple work units
- The framework ships a `gox.mod` registering suffixes / base classes / an optional `ProtocolType`
- The compiler generates the struct, `Main`/`MainEntry`, and the wiring; user files express OOP with top-level var/func
- Suffixes must be dedicated (`.yap` / `*_cmd.gox` etc.); a bare `*.gox` exclusive suffix is not allowed

| Domain | Framework | Suffix | Module |
|------|------|------|------|
| Web | yap | `.yap` | `github.com/goplus/yap` |
| Web testing | yaptest | `_ytest.gox` | same as above |
| Database | ydb | `_ydb.gox` | same as above (often marked TODO) |
| CLI | cobra | `*_app.gox`, `*_cmd.gox` | `github.com/goplus/cobra` |
| Shell | gsh | `.gsh` | built in / `github.com/qiniu/x/gsh` |
| Games | spx | `.spx` | `github.com/goplus/spx` |
| AI | mcp / mcptest | `*_mcp.gox` etc. | `github.com/goplus/mcp` |
| Unit tests | test | `*_test.gox` | built in |

CLI: `xgo get <module>@latest` (older docs write `gop`; same command).

## Class fields (tightened in 1.8)

A top-level `var` in a classfile is compiled into a field of the class struct:

```xgo
var (
	name1 V1      // class field
)

var (
	.name2 V2     // static variable (global)
)
```

Hard rules from 1.8 onward:

- **Field declarations must precede functions**; otherwise it is a compile error.
- **Only one ordinary `var` block is allowed**; multiple ordinary blocks are no longer split into "the first is a field, the rest are package-level variables" — it is an error.
- For globals, use static members: `var ( .name2 V2 )`.
- Source: release v1.8.0 + proposal #2514; defer to `doc/classfile.md` and actual testing.

## autolambda (1.8, Classfile sugar)

A classfile can opt in per command in `gox.mod` to drop the `=>` of a trailing lambda:

```
autolambda times(1), forEver(0), onKey(1)
```

```xgo
times 3 { … }          // equivalent to times 3, => { … }
forEver { … }          // equivalent to forEver => { … }
onKey KeySpace { … }   // equivalent to onKey KeySpace, => { … }
```

- In each `name(n)`, `n` is the **number of non-lambda arguments before the trailing lambda**; the argument count must match exactly, otherwise the call is parsed as an ordinary call and fails with a type/argument error.
- The directive must come after the project definition; explicit `=>` always still works.
- **Pure parser sugar**: compilation, type checking, and closure capture are unchanged; the AST merely carries an `AutoLambda` marker.
- It applies only to Classfile commands that declare `autolambda`; ordinary `.xgo` is unaffected, and it cannot be enabled globally.
- Source: release v1.8.0 + proposal #2828 + the `goplus/mod` v0.22.1 implementation; not yet written into the official `doc/classfile.md`, so label it "verified against the implementation".

## yap (HTTP) — the best web path

The filename is the route: `get.yap` → `GET /`; `get_p_#id.yap` → `GET /p/:id`.

```xgo
// get.yap
html `<html><body>Hello, YAP!</body></html>`
```

```xgo
// get_p_#id.yap
json {
	"id": ${id},
}
```

Prefer templates for pages:

```xgo
yap "article", {
	"id": ${id},
}
```

This maps to `yap/article_yap.html` (`{{.id}}`).

```xgo
// main.yap
static "/foo", FS("public")
static "/"
run ":8080"
```

```sh
xgo mod init hello
xgo get github.com/goplus/yap@latest
xgo mod tidy
xgo run .
```

Suggested layout: `main.yap` + a few handler `.yap` files + `yap/*_yap.html` + `*_ytest.gox`; complex logic in same-package `.xgo`/`.go`.

## yaptest

`mock` or `testServer` plus `get` / `ret` / `json`. In YAP v2 the app type is usually named `AppV2` (defer to the docs).

## cobra (CLI)

```sh
xgo mod init hellocli
xgo get github.com/goplus/cobra@latest
```

The filename is the subcommand, in two kinds (official `doc/classfile.md`):

- `*_app.gox`: the project class, embedding `xcmd.App`
- `*_cmd.gox`: a work class, one subcommand per file, embedding `xcmd.Command`

`gox.mod` registration (`-prefix=Cmd_` prefixes generated types to avoid clashing with common identifiers):

```
project *_app.gox App github.com/goplus/cobra/xcmd
class -prefix=Cmd_ *_cmd.gox Command
```

Layout: `myapp_app.gox` (entry) + `run_cmd.gox` / `build_cmd.gox` (subcommands) → `myapp run`, `myapp build`.
Then `xgo mod tidy && xgo install .`

**Needs verification**: subcommand-body directives (such as `short`, the `flag:` field tag, `run args =>`) do not appear in the official classfile.md body; before giving a concrete snippet, check the `goplus/cobra` repository examples and do not copy old `gop` idioms.

## gsh

When you do not need a full project: write shell-like statements in `example.gsh` and run `xgo run ./example.gsh`.

## spx (STEM / games)

`.spx`; events such as `onStart` / `onMsg` plus `broadcast` drive multi-character dialogue. Details: [goplus/spx](https://github.com/goplus/spx).

Since 1.8, if spx's `gox.mod` declares `autolambda`, you can write `onStart { … }` and `times 5 { … }` without `=>`; the explicit form still works (see the section above).

## Choosing

1. The user names one → that Classfile
2. HTTP without a named framework → **yap** (**no** `-llgo` needed by default)
3. Subcommand CLI → **cobra**; script-like → **gsh**; intro games → **spx**
4. Calling C/Python libraries → switch to `llgo-interop.md`; it can live in the same repo as a Classfile but module initialization differs
5. Existing Go web frameworks → a compatibility path; state that it is not the Classfile best path
6. ydb → flag the risk; data can be accessed from the Go side

## Learning order (read the two README sections together)

1. Classfile: a minimal local `yap` service
2. LLGo only when needed: `xgo mod init -llgo` + chello/pyhello
