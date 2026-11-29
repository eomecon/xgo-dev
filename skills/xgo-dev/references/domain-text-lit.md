# Domain Text Literals distillation

Authoritative full text (the repository filename is spelled **domian**):
https://github.com/goplus/xgo/blob/main/doc/domian-text-lit.md

Distilled on 2026-11-29.

## Purpose

**Embed domain text** (JSON/XML/regex/TPL/custom formats, etc.) inside general-purpose code: compile-time checking, highlighting, and semantics that tools can understand.
Inspired by Markdown code blocks, but the syntax is deliberately not identical to Markdown, so that XGo can still be embedded in Markdown.

**Terminology**: they are called Domain Text Literals, **not a DSL** — these formats are usually not Turing-complete and are a **supplement** to a general-purpose language, not a separate complete language. Alongside Classfiles (SDF) they support "domain friendliness", but the mechanism differs:

| | Domain Text Literal | Classfile |
|--|---------------------|-----------|
| Form | `tag\`content\`` | Dedicated-suffix files (`.yap` etc.) |
| Role | Embed data/grammar/markup text | Abstract the application skeleton and domain API |
| Extension | Package-level `New(string)` | `gox.mod` + base class |

Also note: `c"…"` / `py"…"` are **LLGo interop strings** (see `llgo-interop.md` / `spec-full.md`); syntactically they are prefixed quotes, **not** the `tag\`…\`` form described here.

## Syntax

```xgo
result := domainTag`content`

result := domainTag`> param1, param2
content
`

// Static and expected to always be valid → add ! (panics on failure)
config := json`{"port": 8080}`!
```

Without `!` the error is handled as a return value (consistent with the docs; handle dynamic/`${}` cases explicitly).

## Compilation model (verified)

```text
json`{"key": "value"}`  →  json.New(`{"key": "value"}`)
```

`domainTag` is the package name; that package must have a global `func New(string) …` (it may return an error).

## Built-in formats (as listed officially)

| Tag | Purpose | Notes |
|-----|------|------|
| `tpl` | Grammar-style text processing (clearer than regex) | see `tpl/README.md` in the repo |
| `json` | Inline JSON | e.g. `config.port` |
| `xml` | XML documents | |
| `csv` | Tabular data | |
| `html` | HTML parsing | requires `golang.org/x/net/html` |
| `regexp` | Regular expressions | `pattern.matchString(…)` |
| `regexposix` | POSIX regular expressions | |

Examples (static + `!`):

```xgo
config := json`{
	"server": "localhost",
	"port": 8080
}`!

pattern := regexp`^[a-z]+\[[0-9]+\]$`!
```

```xgo
grammar := tpl`
expr = term % ("+" | "-")
term = INT % ("*" | "/")
`!
```

## Custom formats

Implement `New(string) (T, error)` in the package (or the return shape the docs allow), then:

```xgo
import "myproject/sql"
query := sql`
SELECT id, name FROM users WHERE active = true
`!
```

## Best practices (official)

1. Use `!` for static literals so failures surface early
2. Handle errors explicitly for dynamic or failure-prone content
3. Keep the literal to that domain's text only; do not mix in unrelated logic
4. Enable the matching editor highlighting; document custom formats clearly

Tooling benefit: `xgo fmt`, IDEs, and static analysis can understand the embedded text (it is not an ordinary string).

## Agent rules

1. Questions about domain text / `json\`` / `tpl\`` / `regexp\`` / domain text literals → **this file**
2. Questions about yap/spx frameworks → `classfiles.md`, with a one-line contrast of "file skeleton vs embedded text"
3. `c"`/`py"` → **not** this mechanism; switch to `llgo-interop.md`
4. Never describe Domain Text Literals as "yet another complete DSL language"
5. Always mention the `New(string)` convention for custom formats

## Self-check

- [ ] Examples use backtick `tag\`…\`` and are not confused with `c"`
- [ ] Static examples prefer `!`, with the panic semantics explained
- [ ] The official filename is linked with its upstream spelling `domian-text-lit.md`
