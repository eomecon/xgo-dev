# Importing C/C++ and Python (LLGo interop)

Authoritative: [goplus/xgo README § Importing C/C++ and Python libraries](https://github.com/goplus/xgo/blob/main/README.md#importing-cc-and-python-libraries)
Deep dive: [llgo](https://github.com/goplus/llgo) · literal-spec deltas in `spec-full.md` (largely TODO)

Distilled on 2026-11-29.

## Division of labor with Classfiles (hard boundary)

| Capability | Path | Compiler backend |
|------|------|----------|
| Domain applications: web/CLI/games | Classfile (`classfiles.md`) | **the default `go` is enough** |
| Calling C/C++ or Python libraries | this file | **LLGo required** (`xgo mod init -llgo`) |

Write the application as a Classfile first; switch on LLGo when you need torch/raylib/sqlite etc. Do not conflate the two paths into "writing yap requires -llgo".

## Compiler choice (verified)

| Backend | Role |
|------|------|
| **go** | the current XGo **default** |
| **llgo** | from the XGo team; LLVM; reaches the C ecosystem (including Python/JS); **the likely future default** |
| **tinygo** | small-footprint scenarios |

LLGo's stated scope: games, AI/data science, WebAssembly, embedded, and similar.

## Creating a module

```sh
xgo mod init -llgo YourModulePath
cd YourModulePath
xgo mod tidy
xgo run .
```

The generated `go.mod` contains `go 1.21 // llgo …` and `require github.com/goplus/lib …` (versions vary by machine).

## Minimal examples

```xgo
import "c"
c.printf c"Hello world\n"   // c"…" = a NUL-terminated C string
```

```xgo
import "py/std"
std.print py"Hello world"   // py"…" = a Python string
```

Repository demos: `demo/_llgo/chello`, `pyhello`; more: `pytensor` (py/torch), `tetris` (c/raylib), `sqlitedemo` (c/sqlite).

## Agent rules

1. `import "c"` / `py/…` / `c"` / `py"` / torch / raylib → this file; emphasize `-llgo`
2. If only asking whether the literal syntax exists → a short answer + link `spec-full.md` is fine, but running it still needs LLGo
3. Do not pretend the default module (no `-llgo`) can call C/Python freely
4. The playground generally does not exercise LLGo interop; point to the local demos
5. Maturity is not verified in this skill's environment → mark it as needing verification and point to the llgo homepage and official demos

## Self-check

- [ ] A "normal yap project" is never required to use `-llgo`
- [ ] Examples include `xgo mod init -llgo` or state the prerequisite explicitly
- [ ] Full Spec TODOs are not treated as a complete ABI document
