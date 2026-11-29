# Playground 学习路径

对照官方 Quick Start：[doc/docs.md](https://github.com/goplus/xgo/blob/main/doc/docs.md)。  
入口：https://play.xgo.dev/  
Hello 分享例：https://play.xgo.dev/?p=AAh_gQAKAZR  
章节教程：https://tutorial.xgo.dev/

## 分工（硬边界）

| 适合 playground | 不适合（改本地 `xgo`） |
|-----------------|------------------------|
| 单文件语法、ErrWrap、推导、lambda | 多文件工程 `xgo run .` |
| docs 顺序练习、分享链接 | **yap / cobra / gsh Classfile** |
| 快速验证一段表达式 | 静态资源、模板目录、HTTP 服务 |

用户要「学语法 / 跟 docs 练」→ 给本文件路径 + 可粘贴片段。  
用户要「写 Web/CLI」→ 转 `classfiles.md`，并说明离开 playground。

## 推荐顺序（对齐 docs 目录）

Hello → Variables → Slices/Maps → If/For → Error handling → Functions/Lambda → List comprehension →（余力）hybrid 概念。

节奏：粘贴 → Run → 改一处再跑 → 对照 docs 小节。

## 可粘贴关卡

### 0 Hello

```xgo
echo "Hello world"
```

### 1 变量

```xgo
name := "Bob"
age := 20
echo name, age
```

### 2 列表 / map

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

1.8 起 `for..in` 有正式规范（`doc/for.md`）：单变量绑 **value**，`for..range` 才绑 index/key。play 版本较旧时若报错，标「待核对」。

### 4 ErrWrap

```xgo
import "strconv"

n := strconv.Atoi("12")!
echo n
n = strconv.Atoi("x")?:0
echo n
```

### 5 推导

```xgo
echo [x*x for x in [1, 2, 3]]
echo [x*x for x in [1, 3, 5, 7] if x > 3]
```

某语法在 playground 报错时：以当前 play 版本为准，改用普通 `func` 保守写法；标「待核对」。

## 自测（不看笔记）

1. `[2,4,6,8]` 平方且只要 `>20`  
2. 非法数字用 `?:` 得到 `0`  
3. `for k, v in m` 打印 map  

通过后若目标是 Web：本地 `yap`（见 classfiles），不要继续在 playground 硬写 `.yap`。
