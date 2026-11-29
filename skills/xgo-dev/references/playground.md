# Playground learning path

Cross-check against the official Quick Start: [doc/docs.md](https://github.com/goplus/xgo/blob/main/doc/docs.md).
Entry: https://play.xgo.dev/
Hello share example: https://play.xgo.dev/?p=AAh_gQAKAZR
Chapter tutorials: https://tutorial.xgo.dev/

## Division of labor (hard boundary)

| Good for the playground | Not suitable (switch to a local `xgo`) |
|-----------------|------------------------|
| Single-file syntax, ErrWrap, comprehensions, lambdas | Multi-file projects with `xgo run .` |
| Working through the docs in order, sharing links | **yap / cobra / gsh Classfiles** |
| Quickly checking an expression | Static assets, template directories, HTTP servers |

If the user wants to "learn syntax / follow the docs" → give them this file's path plus a pasteable snippet.
If the user wants to "write a web/CLI app" → route to `classfiles.md` and say they are leaving the playground.

## Recommended order (aligned with the docs table of contents)

Hello → Variables → Slices/Maps → If/For → Error handling → Functions/Lambda → List comprehension → (if there is capacity) hybrid concepts.

Rhythm: paste → Run → change one thing and run again → compare with the docs section.

## Pasteable levels

### 0 Hello

```xgo
echo "Hello world"
```

### 1 Variables

```xgo
name := "Bob"
age := 20
echo name, age
```

### 2 Lists / maps

```xgo
nums := [1, 2, 3]
nums <- 4
echo nums, nums.len
m := {"a": 1, "b": 2}
echo m.a, m["b"]
```

### 3 if / for

```xgo
for x in [1, 3, 5] {
	echo x
}
for i in 1:5 {
	echo i
}
for n in [1, 2, 3, 4, 5] if n%2 == 1 {
	echo n
}
```

Since 1.8, `for..in` has a formal spec (`doc/for.md`): a single variable binds the **value**, while `for..range` binds the index/key. If an older play version reports an error, mark it "needs checking".

### 4 ErrWrap

```xgo
import "strconv"

n := strconv.Atoi("12")!
echo n
n = strconv.Atoi("x")?:0
echo n
```

### 5 Comprehensions

```xgo
echo [x*x for x in [1, 2, 3]]
echo [x*x for x in [1, 3, 5, 7] if x > 3]
```

If a construct errors in the playground: treat the current play version as authoritative, fall back to a conservative plain `func` form, and mark it "needs checking".

## Self-test (without notes)

1. Square `[2,4,6,8]` and keep only values `>20`
2. Turn an invalid number into `0` with `?:`
3. Print a map with `for k, v in m`

Once you pass these, if the goal is web work: use `yap` locally (see classfiles); do not keep forcing `.yap` in the playground.
