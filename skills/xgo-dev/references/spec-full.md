# Full Spec 蒸馏（Agent 用）

权威全文：https://github.com/goplus/xgo/blob/main/doc/spec.md  
开篇现状（2026-11-29 拉取，XGo v1.8.0）：文首即 **TODO**；大量章节写「See spec-mini.md」。  
**定位**：完整语法层——补 Mini 未覆盖的 Go 完备面与跨语言字面量；**日常写码仍默认 Mini**（`references/spec-mini.md`）。

不整篇粘贴 EBNF。蒸馏只记 **相对 Mini 的增量** 与 **诚实缺口**。

## 与 Mini / docs 分工

| 问题类型 | 读哪里 |
|----------|--------|
| 日常怎么写（命令、`=>`、字面量） | `spec-mini.md` |
| struct 复合字面量、嵌入字段、channel 等完备面 | **本文件** + 官方 Full Spec |
| `c"..."` / `py"..."`、C/Python 类型 | 本文件（多标 TODO，待核对） |
| ErrWrap、推导、`for..in` | `docs.md` / `playground.md`；`for..in` 正式规范见 `doc/for.md`（1.8） |
| autoclosure / autolambda | 1.8 新语法；见 `syntax.md` / `classfiles.md`（Full 未写入） |
| Classfile 工程 | `classfiles.md`（Full 中 Classes 仍弱） |

## Full 相对 Mini 的已写增量（已核实）

### 1. 复合字面量（struct / classfile）

`TypeName{…}`：底层类型须为 **struct 或 classfile**。键为字段名；可省略字段（零值）；不可给外包非导出字段赋值。

```xgo
type Point3D struct { x, y, z float64 }
origin := Point3D{}
line := Line{origin, Point3D{y: -4, z: 12.3}}
var pointer *Point3D = &Point3D{y: 1000}
```

`if`/`for`/`switch` 后若出现 `T{…}`，可能与块 `{` 歧义 → **加括号**：`if x == (T{a,b,c}[i]) { … }`。

### 2. Struct 类型（Go 同族）

命名字段、嵌入字段、tag、提升（promoted）字段/方法、递归限制——与 Go struct 心智接近。细节回官方 Full「Struct types」。

### 3. 元组：花括号构造（Full 补充）

```xgo
type Point (x int, y int)
p1 := Point{x: 10, y: 20}
p2 := Point{10, 20}
```

运行时序数字段 `X_0`…；同构不同名类型需转换。

### 4. `comparable`

预声明约束接口：严格可比较类型集合；**主要用于泛型约束**，一般不作变量/字段类型。

```xgo
func Find[T comparable](slice []T, value T) int { ... }
```

### 5. 跨语言字符串 / 类型（多数 TODO）

```xgo
c"Hello, world!\n"   // C style string literal — Full 标 TODO
py"Hello, world!\n"  // Python string literal — Full 标 TODO

import "c"
*c.Char              // alias for *int8

import "py"
*py.Object           // TODO: *py.String?
```

答用户时：**语法意向存在，完备性待核对**；实跑依赖 LLGo/工具链，见 scenarios。

## Full 中明确 TODO / 仅回链 Mini 的块（勿装完备）

文首 TODO；Interface（除 builtin/comparable 片段）；Channel；Send/Receive；Statements 整章（但 1.8 已有独立 `doc/for.md`）；Clear/Close 等部分 builtin；Conversions 有回链仍附 TODO；C/Python string literals 节标题下 TODO。

**策略**：用户问这些 → 链官方 Full + 说明「文档未写完」；能用 Go 同族知识推断的标 **推断**，并建议实测。

## Agent 执行规则

1. 问「Full Spec / 完整规范 / spec.md」→ 本文件 + 官方 URL；先声明 Full 仍大量 TODO、日常用 Mini  
2. 问 struct 字面量 / 嵌入 / comparable → 用本文件增量  
3. 问 `c"` / `py"` 字面量 → 本节 + TODO；**实跑导入** → 只读 `llgo-interop.md`  
4. 日常业务代码 → **不要**因为打开了 Full 就偏离 Mini 推荐集  
5. Full 未写而 docs 有的教学习惯 → 引 docs，不伪称 Full 已规范

## 自检

- [ ] 未把 Full 说成「已完整替代 Mini」  
- [ ] 未把 TODO 节讲成确定语义  
- [ ] 增量示例尽量短、可验证  
