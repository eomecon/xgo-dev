# Full Spec distillation (for agents)

Authoritative full text: https://github.com/goplus/xgo/blob/main/doc/spec.md
Current state (fetched 2026-11-29, XGo v1.8.0): the document opens with a **TODO**; many sections say "See spec-mini.md".
**Purpose**: the complete grammar layer — filling in the Go-complete surface that Mini does not cover, plus cross-language literals. **Everyday code still defaults to Mini** (`references/spec-mini.md`).

The EBNF is not reproduced. This distillation records only **deltas from Mini** and **honest gaps**.

## Division of labor with Mini / docs

| Question type | Where to read |
|----------|--------|
| How to write daily code (commands, `=>`, literals) | `spec-mini.md` |
| Struct composite literals, embedded fields, channels, the complete surface | **this file** + the official Full Spec |
| `c"..."` / `py"..."`, C/Python types | this file (largely TODO, needs verification) |
| ErrWrap, comprehensions, `for..in` | `docs.md` / `playground.md`; the formal `for..in` spec is `doc/for.md` (1.8) |
| autoclosure / autolambda | 1.8 syntax; see `syntax.md` / `classfiles.md` (not in Full) |
| Classfile engineering | `classfiles.md` (Classes is still weak in Full) |

## Deltas Full has over Mini (verified)

### 1. Composite literals (struct / classfile)

`TypeName{…}`: the underlying type must be a **struct or classfile**. Keys are field names; fields may be omitted (zero value); you cannot assign to unexported fields from another package.

```xgo
type Point3D struct { x, y, z float64 }
origin := Point3D{}
line := Line{origin, Point3D{y: -4, z: 12.3}}
var pointer *Point3D = &Point3D{y: 1000}
```

If `T{…}` appears after `if`/`for`/`switch`, it can be ambiguous with the block `{` → **add parentheses**: `if x == (T{a,b,c}[i]) { … }`.

### 2. Struct types (same family as Go)

Named fields, embedded fields, tags, promoted fields/methods, recursion limits — the same mental model as Go structs. See "Struct types" in the official Full Spec for details.

### 3. Tuples: brace construction (Full addition)

```xgo
type Point (x int, y int)
p1 := Point{x: 10, y: 20}
p2 := Point{10, 20}
```

At runtime the fields are numbered `X_0`…; structurally identical types with different names need conversion.

### 4. `comparable`

A predeclared constraint interface: the set of strictly comparable types; **mainly for generic constraints**, not normally as a variable/field type.

```xgo
func Find[T comparable](slice []T, value T) int { ... }
```

### 5. Cross-language strings / types (mostly TODO)

```xgo
c"Hello, world!\n"   // C style string literal — Full marks TODO
py"Hello, world!\n"  // Python string literal — Full marks TODO

import "c"
*c.Char              // alias for *int8

import "py"
*py.Object           // TODO: *py.String?
```

When answering: **the syntax intent exists, completeness needs verification**; actually running it depends on LLGo/the toolchain, see scenarios.

## Sections Full explicitly marks TODO or only links back to Mini (do not pretend they are complete)

The opening TODO; Interface (except the builtin/comparable fragment); Channel; Send/Receive; the entire Statements chapter (though 1.8 has a separate `doc/for.md`); some builtins such as Clear/Close; Conversions still carries a TODO despite the back-link; the C/Python string literals section heading is followed by a TODO.

**Strategy**: for these questions → link the official Full Spec + say "the document is unfinished"; anything inferred from Go-family knowledge must be labeled **inferred**, with a recommendation to test it.

## Agent rules

1. "Full Spec / complete spec / spec.md" → this file + the official URL; state up front that Full still has many TODOs and that daily work uses Mini
2. Struct literals / embedding / comparable → use the deltas in this file
3. `c"` / `py"` literals → this section + the TODO; **actually importing** → read only `llgo-interop.md`
4. Everyday business code → do **not** drift away from the Mini recommendation set just because you opened Full
5. Teaching idioms present in docs but absent from Full → cite docs, never claim Full specifies them

## Self-check

- [ ] Full is not described as "a complete replacement for Mini"
- [ ] TODO sections are not presented as settled semantics
- [ ] Delta examples are as short and verifiable as possible
