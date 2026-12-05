# XGo syntax essentials (relative to Go)

**Daily source of truth**: Mini Spec ← official [spec-mini.md](https://github.com/goplus/xgo/blob/main/doc/spec-mini.md)
**Complete deltas**: `references/spec-full.md` ← official [spec.md](https://github.com/goplus/xgo/blob/main/doc/spec.md)
Tutorial examples: `doc/docs.md` / `references/playground.md`

This file is the shortest cheat sheet to keep at hand while developing; rules and boundaries defer to the Mini Spec.

## Mini Spec overview

**Stated purpose**: a **recommended best-practice syntax set** — simple, Turing-complete, and able to express business requirements elegantly. Daily code should follow Mini Spec by default; for gaps or EBNF details go back to the full text.

**Honest boundary**: several Mini sections are still **TODO** (e.g. range details, the slice/map literal section headings, Classes/classfile, some builtins). `for..in` has its own formal doc (`doc/for.md`) since 1.8, but the Mini body may not be synced; in that case rely on the docs examples + `doc/for.md` + Full Spec, and mark it "needs checking".

**Predeclared identifiers** (Mini excerpt):
- Types: `any`, `bigint`, `bigrat`, `bool`, `byte`, `error`, the numeric family, `rune`, `string`, and more.
- Functions: `append`, `cap`, `clear`, `copy`, `delete`, `echo`, `len`, `make`, `max`, `min`, `new`, `panic`, `print`, `printf`, `println`, `recover`, and more.
- `echo` ≡ a `println` alias that emphasizes the command style.

**Lexing and comments**:
- Source: UTF-8 Unicode
- Comments: `//`, `#` (line), `/* */` (block)
- Semicolon rules are like Go (mostly omittable)

## Command style and calls

```xgo
echo "Hello world"          // Mini recommended
echo("Hello world")         // equivalent
fmt.Println "Hello, world"
```

## Variables and literals

```xgo
name := "Bob"
age := 20
nums := [1, 2, 3]           // slice literal (Mini has examples; the section may have TODOs)
m := {"a": 1, "b": 2}
echo m.a, m["a"]            // field sugar appears mostly in docs; key access follows the official spec
```

`:=` declares and initializes; `=` assigns.

**Slice / map literals** (examples in Mini; section has TODOs):

```xgo
[]                   // []any
[1, 2, 3]            // []int
["Hi", 100]          // []any
{"Monday": 1}        // map[string]int
{}                   // map[string]any
```

Types can be inferred from context (when passed to a typed parameter).

**Rationals and friends**: Mini includes **rational literals** and the predeclared `bigint` / `bigrat` — useful for data-oriented work; general business code can defer this.

## Control flow

```xgo
if a < b {
	echo "a < b"
}
for i := 0; i < 10; i++ {
	echo i
}
```

### `for..in` (formal spec in XGo 1.8)

```xgo
for v in xs { … }             // one variable binds the value (not the index)
for k, v in m { … }           // binds key/index, value
for x in xs if x > 0 { … }    // optional if filter
for i in :10:2 { … }          // range expression start:end:step
for v in obj { … }            // obj has XGo_Enum() F
```

- **A single variable always binds the value**; this is the core difference from Go's `for..range` (where a single variable binds the index/key).
- Iterable: `int`, array/slice, string (runes), map, chan, range expressions, iterator functions, and types with `XGo_Enum() F`.
- Using `for k, v in` on a type that yields only one component (`int`/`chan`/range expression/`func(yield func(V) bool)`) is a compile error.
- `for..in` only declares new variables; it has no assignment form. `for..range` still follows Go semantics; both coexist.
- Official: https://github.com/goplus/xgo/blob/main/doc/for.md

## autoclosure (1.8)

On the declaration side, prefix a zero-argument, single-return `func() T` parameter with `__xgo_autoclosure_`; on the call side, pass a `T` expression directly and the compiler wraps it in a closure that is **evaluated lazily**:

```xgo
func WaitUntil(__xgo_autoclosure_condition func() bool) { … }

waitUntil v.IsMature()        // pass a bool expression; equivalent to WaitUntil(func() bool { return v.IsMature() })
```

- Limits: no parameters, not variadic, exactly one return value; `func()` / `func(int) bool` / `func() (T, error)` are not supported.
- **Behavior change in 1.8**: unannotated `func() T` parameters no longer get the implicit "expression→closure" conversion. `waitUntil predicate` (a method value) now errors; write `predicate()` or `=> predicate()` explicitly.
- The number of evaluations is not guaranteed (0, 1, or many); that is up to the API contract.
- Source: release v1.8.0 + proposal #2818 + implementation; the official prose doc is not yet written, so label it "verified against the implementation".

## Functions, optional parameters, lambdas

```xgo
func add(x int, y int) int {
	return x + y
}
func run(task int, cfg Config?) { ... }  // optional parameter
y := sort.Slice(a, (i, j) => a[i] < a[j])   // lambda as a callback; parenthesized and command calls are equivalent (pattern matches the docs' higher-order functions)
```

**Optional parameters and kwargs**:

```xgo
func run(task int, cfg Config?) { ... }   // T? is optional, defaults to the zero value
// Calls may use key=value (kwargs); keyword arguments must match optional parameters
```

**Tuples**: Parenthesized types/literals; lightweight multi-value grouping (implemented roughly as an anonymous struct with numbered fields). Used for things like kwargs config. See "Tuple types" in Mini.

## ErrWrap and comprehensions

`!` / `?` / `?:` and list comprehensions: primarily covered by **docs.md / playground**; never assert that "they are all fully written into the Mini Spec". See the levels in `playground.md`.

## Self-check

- [ ] By default the Mini recommendation set is not violated (command style, `=>`, literals)
- [ ] Mini TODOs are not presented as settled; link the Full Spec or docs
- [ ] `for..in` is not described as binding the index; autoclosure applies only to parameters prefixed with `__xgo_autoclosure_`
- [ ] autolambda holds only under a Classfile `gox.mod` opt-in (see `classfiles.md`)
