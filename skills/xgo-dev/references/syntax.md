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

### `for..in`（XGo 1.8 正式规范）

```xgo
for v in xs { … }             // 单变量绑 value（不是 index）
for k, v in m { … }           // 绑 key/index, value
for x in xs if x > 0 { … }    // 可选 if 过滤
for i in :10:2 { … }          // range 表达式 start:end:step
for v in obj { … }            // obj 有 XGo_Enum() F
```

- **单变量永远绑 value**；这是与 Go `for..range` 的核心区别（range 单变量绑 index/key）。
- 可迭代：`int`、array/slice、string（rune）、map、chan、range 表达式、迭代函数、带 `XGo_Enum() F` 的类型。
- `for k, v in` 用于只产出一个分量的类型（`int`/`chan`/range 表达式/`func(yield func(V) bool)`）是编译错误。
- `for..in` 只声明新变量，无赋值形式；`for..range` 仍按 Go 语义，二者并存。
- 官方：https://github.com/goplus/xgo/blob/main/doc/for.md

## autoclosure（1.8）

声明侧给零参、单返回值的 `func() T` 参数加 `__xgo_autoclosure_` 前缀；调用侧直接传 `T` 表达式，编译器包成闭包并**延迟求值**：

```xgo
func WaitUntil(__xgo_autoclosure_condition func() bool) { … }

waitUntil v.IsMature()        // 传 bool 表达式；等价于 WaitUntil(func() bool { return v.IsMature() })
```

- 限制：无参、非变参、恰好一个返回值；`func()` / `func(int) bool` / `func() (T, error)` 不支持。
- **1.8 行为变化**：未标注的 `func() T` 参数不再做隐式“表达式→闭包”转换。`waitUntil predicate`（方法值）会报错，需写 `predicate()` 或显式 `=> predicate()`。
- 求值次数不保证（0/1/多次），由 API 契约决定。
- 来源：release v1.8.0 + 提案 #2818 + 实现；官方 prose 文档尚未写入，标「已核实于实现」。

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
- [ ] `for..in` 未说成绑 index；autoclosure 只用于带 `__xgo_autoclosure_` 前缀的参数  
- [ ] autolambda 只在 classfile 的 `gox.mod` opt-in 下成立（见 `classfiles.md`）
