# Mini Spec 蒸馏（Agent 用）

权威全文：https://github.com/goplus/xgo/blob/main/doc/spec-mini.md  
定位（官方开篇）：**推荐最佳实践语法集**——简单、图灵完备，可优雅实现业务需求。  
日常写码默认遵守本文件；缺口或 EBNF 细节回全文；**Full Spec**（`doc/spec.md`）补完整语法；教学示例见 `docs.md` / playground。

蒸馏参考日：2026-11-29（对齐 XGo v1.8.0）。不复制整份 EBNF。

## 与其它文档分工

| 文档 | 用途 |
|------|------|
| **spec-mini** | 日常「该怎么写」的规范真源（本摘要） |
| **spec.md** | 完整语法 / mini 未覆盖处 → 摘要 `references/spec-full.md` |
| **doc/for.md**（1.8 新增） | `for` 语句正式规范：`for..in`、`if` 过滤、`XGo_Enum` |
| **docs.md** + playground | 可跑教程；含 ErrWrap、推导等教学习惯 |
| Classfile | 不在 Mini 正文展开（Classes 节标 TODO）；见 `classfiles.md` |

**诚实边界**：Mini 中若干节仍为 **TODO**（如 range 细节、slice/map 字面量节标题、Classes/classfile、部分 builtin）。`for..in` 在 1.8 已有独立正式文档 `doc/for.md`，但 Mini 正文未必同步；此时以 docs 示例 + `doc/for.md` + Full Spec 为准，并标「待核对」。

## XGo 1.8 增量（Mini 之外但已正式化）

### `for..in`

```xgo
for v in xs { … }             // 单变量绑 value
for k, v in m { … }           // key/index, value
for x in xs if x > 0 { … }    // 可选 if 过滤
for i in :10:2 { … }          // start:end:step
```

`for..range` 保持 Go 语义；单变量在 `for..in` 绑 **value**，在 `for..range` 绑 **index/key**。详见 `syntax.md` 与 `doc/for.md`。

### autoclosure

`__xgo_autoclosure_` 前缀标注的 `func() T` 参数：调用侧传 `T` 表达式，延迟求值；未标注参数不再隐式转换。详见 `syntax.md`。

### autolambda

仅 classfile：`gox.mod` 的 `autolambda name(n)` 允许 `times 3 { … }` 省略 `=>`。详见 `classfiles.md`。

## 词法与注释（Mini 明确）

- 源码：UTF-8 Unicode  
- 注释：`//`、`#`（行）、`/* */`（块）  
- 分号规则类似 Go（多数可省略）

## 预声明（Mini 摘录）

类型含：`any`、`bigint`、`bigrat`、`bool`、`byte`、`error`、数值族、`rune`、`string` 等。  
函数含：`append`、`cap`、`clear`、`copy`、`delete`、`echo`、`len`、`make`、`max`、`min`、`new`、`panic`、`print`、`printf`、`println`、`recover` 等（注释称可能继续扩充）。

`echo` ≡ 强调命令风格的 `println` 别名。

## Mini 相对 Go 的高频增量

### 1. 命令式调用（推荐）

```xgo
echo "Hello world"       // CommandStmt：无括号
echo("Hello world")      // 调用风格，等价
fmt.Println "hi"
os.Exit 1
```

嵌套/复杂表达式可用括号调用。

### 2. Lambda（`=>`）

```xgo
x => math.Sin(x)
(x, y) => x*x + y*y
(i, j) => {
	return a[i] < a[j]
}
```

参数与返回类型靠推断；可作闭包。

### 3. 可选参数与 kwargs

```xgo
func run(task int, cfg Config?) { ... }   // T? 可选，默认零值
// 调用可用 key=value（kwargs）；关键字参数须对应可选参数
```

### 4. 元组（tuple）

括号类型/字面量；轻量多值分组（实现上接近匿名结构体序数字段）。用于 kwargs 配置等。细节见 Mini「Tuple types」。

### 5. Slice / map 字面量（示例在 Mini；节内有 TODO）

```xgo
[]                   // []any
[1, 2, 3]            // []int
["Hi", 100]          // []any
{"Monday": 1}        // map[string]int
{}                   // map[string]any
```

类型可由上下文推断（传入形参类型时）。

### 6. 有理数等

Mini 含 **rational literals**、预声明 `bigint` / `bigrat`——数据向场景可用；一般业务可后读。

## 语句骨架（与 Go 同族）

- `if`：条件无强制 `()`，块要 `{}`  
- `for`：条件 / 三句式 / `for..range` / `for..in`（1.8 正式）；单变量 `in` 绑 value  
- `switch` / `defer` / `go` 等：按 Mini 对应节；与 Go 心智接近处不重复抄

## Agent 执行规则

1. 用户问「Mini Spec / 最佳实践语法」→ 以本文件回答，并链官方 URL  
2. 写日常 `.xgo` → 优先命令风格、`=>`、`[…]`/`{…}`、可选/`kwargs`  
3. 遍历优先 `for..in`；需要 index/key 或赋值用 `for..range`（见 `doc/for.md` / `syntax.md`）  
4. Mini 标 TODO 或未出现的 **ErrWrap / 推导** → 引用 `docs.md`/`playground.md`/`syntax.md`，勿谎称「已写在 Mini 每一节」  
5. Classfile → `classfiles.md`，不假装 Mini 已规范完 Classes  
6. autoclosure / autolambda 属 1.8 新语法 → 分别见 `syntax.md` / `classfiles.md`，勿写成 Mini 正文  
7. 与用户 Go 代码混编 → `.go` 保持合法 Go；XGo 扩展放 `.xgo`

## 自检

- [ ] 示例能在 playground 或 `xgo run` 验证（版本差标待核对）  
- [ ] 未把 Full Spec 专有细节说成「仅 Mini」  
- [ ] 未整篇粘贴 EBNF 进对话  
