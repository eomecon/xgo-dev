# Mini Spec distillation (for agents)

Authoritative full text: https://github.com/goplus/xgo/blob/main/doc/spec-mini.md
Stated purpose (official opening): a **recommended best-practice syntax set** — simple, Turing-complete, and able to express business requirements elegantly.
Daily code should follow this file by default; for gaps or EBNF details go back to the full text; the **Full Spec** (`doc/spec.md`) fills in the complete grammar; tutorial examples are in `docs.md` / playground.

Distilled on 2026-11-29 (aligned with XGo v1.8.0). The full EBNF is not reproduced here.

## How it relates to the other docs

| Doc | Purpose |
|------|------|
| **spec-mini** | The source of truth for "how to write it" day to day (this summary) |
| **spec.md** | Complete grammar / anything mini does not cover → see `references/spec-full.md` |
| **doc/for.md** (new in 1.8) | Formal spec for `for`: `for..in`, `if` filtering, `XGo_Enum` |
| **docs.md** + playground | Runnable tutorial; carries teaching idioms such as ErrWrap and comprehensions |
| Classfile | Not covered in the Mini body (the Classes section is a TODO); see `classfiles.md` |

**Honest boundary**: several Mini sections are still **TODO** (e.g. range details, the slice/map literal section headings, Classes/classfile, some builtins). `for..in` has its own formal doc (`doc/for.md`) since 1.8, but the Mini body may not be synced; in that case rely on the docs examples + `doc/for.md` + Full Spec, and mark it "needs checking".

## XGo 1.8 additions (outside Mini but now formal)

### `for..in`

```xgo
for v in xs { … }             // one variable binds the value
for k, v in m { … }           // key/index, value
for x in xs if x > 0 { … }    // optional if filter
for i in :10:2 { … }          // start:end:step
```

`for..range` keeps Go semantics; with one variable, `for..in` binds the **value** and `for..range` binds the **index/key**. See `syntax.md` and `doc/for.md`.

### autoclosure

A `func() T` parameter prefixed with `__xgo_autoclosure_`: the caller passes a `T` expression and it is evaluated lazily; unannotated parameters no longer convert implicitly. See `syntax.md`.

### autolambda

Classfiles only: `autolambda name(n)` in `gox.mod` lets `times 3 { … }` omit `=>`. See `classfiles.md`.

## Lexing and comments (explicit in Mini)

- Source: UTF-8 Unicode
- Comments: `//`, `#` (line), `/* */` (block)
- Semicolon rules are like Go (mostly omittable)

## Predeclared identifiers (Mini excerpt)

Types include: `any`, `bigint`, `bigrat`, `bool`, `byte`, `error`, the numeric family, `rune`, `string`, and more.
Functions include: `append`, `cap`, `clear`, `copy`, `delete`, `echo`, `len`, `make`, `max`, `min`, `new`, `panic`, `print`, `printf`, `println`, `recover`, and more (the doc notes this may keep growing).

`echo` ≡ a `println` alias that emphasizes the command style.

## High-frequency additions over Go

### 1. Command-style calls (recommended)

```xgo
echo "Hello world"       // CommandStmt: no parentheses
echo("Hello world")      // call style, equivalent
fmt.Println "hi"
os.Exit 1
```

Parenthesized calls are available for nested/complex expressions.

### 2. Lambda (`=>`)

```xgo
x => math.Sin(x)
(x, y) => x*x + y*y
(i, j) => {
	return a[i] < a[j]
}
```

Parameter and return types are inferred; lambdas can be closures.

### 3. Optional parameters and kwargs

```xgo
func run(task int, cfg Config?) { ... }   // T? is optional, defaults to the zero value
// Calls may use key=value (kwargs); keyword arguments must match optional parameters
```

### 4. Tuples

Parenthesized types/literals; lightweight multi-value grouping (implemented roughly as an anonymous struct with numbered fields). Used for things like kwargs config. See "Tuple types" in Mini.

### 5. Slice / map literals (examples in Mini; section has TODOs)

```xgo
[]                   // []any
[1, 2, 3]            // []int
["Hi", 100]          // []any
{"Monday": 1}        // map[string]int
{}                   // map[string]any
```

Types can be inferred from context (when passed to a typed parameter).

### 6. Rationals and friends

Mini includes **rational literals** and the predeclared `bigint` / `bigrat` — useful for data-oriented work; general business code can defer this.

## Statement skeleton (same family as Go)

- `if`: no mandatory `()` around the condition, block needs `{}`
- `for`: condition / three-clause / `for..range` / `for..in` (formal in 1.8); single-variable `in` binds the value
- `switch` / `defer` / `go` etc.: per the corresponding Mini section; where the mental model matches Go, it is not re-copied

## Agent rules

1. When the user asks about "Mini Spec / best-practice syntax" → answer from this file and link the official URL
2. Writing everyday `.xgo` → prefer command style, `=>`, `[…]`/`{…}`, optional params/`kwargs`
3. Prefer `for..in` for iteration; use `for..range` when you need the index/key or assignment (see `doc/for.md` / `syntax.md`)
4. For **ErrWrap / comprehensions**, which Mini marks TODO or omits → point to `docs.md`/`playground.md`/`syntax.md`; never claim "it's written in every Mini section"
5. Classfiles → `classfiles.md`; do not pretend Mini fully specifies Classes
6. autoclosure / autolambda are 1.8 syntax → see `syntax.md` / `classfiles.md` respectively; do not present them as Mini body text
7. When mixing with the user's Go code → `.go` stays valid Go; XGo extensions go in `.xgo`

## Self-check

- [ ] Examples can be verified in the playground or with `xgo run` (mark version differences as needing verification)
- [ ] Full-Spec-only details are not presented as "Mini only"
- [ ] The EBNF was not pasted wholesale into the conversation
