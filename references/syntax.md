# XGo 语法要点（相对 Go）

**日常规范真源**：`references/spec-mini.md` ← 官方 [spec-mini.md](https://github.com/goplus/xgo/blob/main/doc/spec-mini.md)  
**完备增量**：`references/spec-full.md` ← 官方 [spec.md](https://github.com/goplus/xgo/blob/main/doc/spec.md)  
教程示例：`doc/docs.md` / `references/playground.md`

本文件给开发时最短对照；细则与边界以 spec-mini 蒸馏为准。

## 命令风格与调用

```xgo
echo "Hello world"          // Mini 推荐
echo("Hello world")         // 等价
fmt.Println "Hello, world"
```

## 变量与字面量

```xgo
name := "Bob"
age := 20
nums := [1, 2, 3]           // slice 字面量（Mini 有例；节内或有 TODO）
m := {"a": 1, "b": 2}
echo m.a, m["a"]            // 字段糖多见于 docs；键访问以官方为准
```

`:=` 声明初始化；`=` 赋值。

## 控制流

```xgo
if a < b {
	echo "a < b"
}
for i := 0; i < 10; i++ {
	echo i
}
```

`for … range` / `for x in`：前者 Mini range 节 TODO；`in`/过滤等多见于 docs——写答时标来源。

## 函数、可选、lambda

```xgo
func add(x int, y int) int {
	return x + y
}
func run(task int, cfg Config?) { ... }  // 可选参数
y := sort.Slice(a, (i, j) => a[i] < a[j])   // lambda 作回调；括号调用与命令式等价（模式对齐 docs 高阶函数）
```

## ErrWrap 与推导

`!` / `?` / `?:`、列表推导：以 **docs.md / playground** 为主；勿断言「均已完整写入 Mini Spec」。见 `playground.md` 关卡。

## 自检

- [ ] 默认不违反 Mini 推荐集（命令风格、`=>`、字面量）  
- [ ] Mini TODO 处不装确定；链 Full Spec 或 docs  
