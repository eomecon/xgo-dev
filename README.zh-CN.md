<p align="center">
  <a href="README.md"><img alt="English" src="https://img.shields.io/badge/English-switch-6e7781?style=for-the-badge"></a>
  <a href="README.zh-CN.md"><img alt="简体中文（当前）" src="https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-current-2f81f7?style=for-the-badge"></a>
</p>

<h1 align="center">xgo-dev</h1>

<p align="center">
  用于编写地道 <a href="https://xgo.dev/">XGo</a>（原 Go+）的 Agent 技能。
</p>

<p align="center">
  <img alt="技能版本" src="https://img.shields.io/badge/skill-2.6.1-2ea44f">
  <img alt="XGo" src="https://img.shields.io/badge/XGo-1.8.0-00add8">
  <img alt="agents" src="https://img.shields.io/badge/agents-Claude%20Code%20%7C%20Cursor%20%7C%20Codex-8250df">
</p>

---

`xgo-dev` 按官方心智模型指导编码 Agent：日常优先 Mini Spec，应用走 Classfile，
内嵌格式用 Domain Text Literals，C/Python 互通走 LLGo，并覆盖 XGo 1.8 新增语法。

## 安装

### npx（推荐）

本技能遵循开放的 [Agent Skills](https://skills.sh) 目录规范，可用
[`skills`](https://www.npmjs.com/package/skills) CLI 安装、更新、列出和卸载。

```bash
# 全局安装到 Claude Code
npx skills add eomecon/xgo-dev -g -a claude-code

# 全局安装到 Cursor
npx skills add eomecon/xgo-dev -g -a cursor

# 安装到当前项目（去掉 -g）
npx skills add eomecon/xgo-dev -a claude-code
```

仓库内只有一个技能，`--skill xgo-dev` 可省略。安装到所有已检测的 Agent：

```bash
npx skills add eomecon/xgo-dev --skill xgo-dev -g -a '*'
```

日常管理：

```bash
npx skills list                 # 查看已安装技能
npx skills update xgo-dev       # 更新到最新提交 / 发布
npx skills remove xgo-dev       # 卸载
```

> `skills` CLI 需要 Node.js 22.20+。默认是复制安装，也可选择符号链接模式。

### 手动安装

```bash
git clone https://github.com/eomecon/xgo-dev.git
mkdir -p ~/.claude/skills
cp -R xgo-dev/skills/xgo-dev ~/.claude/skills/xgo-dev
```

安装目录内须包含 `SKILL.md`。Cursor 使用 `~/.cursor/skills/xgo-dev`
（或项目内 `.cursor/skills/xgo-dev`）。

## 覆盖范围

| 领域 | 内容 |
|------|------|
| Mini / Full Spec | 日常推荐语法、缺口与 TODO 边界、Full Spec 增量 |
| Classfile | yap（Web）、cobra（CLI）、gsh（脚本）、spx（游戏）、mcp、ydb、test |
| Domain Text Literals | `json\`...\``、`tpl\`...\``、`regexp\`...\``、`csv`、`xml`、`html` |
| LLGo 互通 | `-llgo`、`c"..."`、`py"..."`、导入 C/Python |
| XGo 1.8 | `for..in`、autoclosure、auto lambda、class fields 规则 |
| 工作流 | Agentic Protocol、决策启发式、诚实边界 |

### XGo 1.8 重点

- **`for..in`** — 单变量绑定 **value**（不是 index），支持可选 `if` 过滤与
  `XGo_Enum()` 迭代协议。
- **autoclosure** — 带 `__xgo_autoclosure_` 前缀的 `func() T` 参数可直接接收
  `T` 表达式并延迟求值；未标注的 `func() T` 不再隐式转换。
- **auto lambda** — Classfile 可在 `gox.mod` 中开启
  （`autolambda times(1), forEver(0), ...`），把 `times 3, => { ... }`
  写成 `times 3 { ... }`。
- **class fields** — 字段声明必须在函数之前，且普通顶层 `var` 块只能有一个；
  全局变量用 `.name` static 成员。

## 使用

安装后正常向 Agent 提问即可，例如：

- 「用原生 XGo 写一个 `GET /p/:id` 返回 JSON 的最小 Web 服务。」
- 「把这段 Go 的 `strconv.Atoi` 错误处理改成 XGo 惯用写法。」
- 「XGo 1.8 的 `for..in`、autoclosure、auto lambda 怎么用？」
- 「用 cobra Classfile 写带子命令的 CLI，目录怎么组织？」
- 「什么时候需要 `-llgo`，什么时候普通 Classfile 就够？」

技能会把问题路由到单个 reference，返回可运行代码、简短说明和验证命令。

## 仓库结构

```text
skills/xgo-dev/              # 可安装的技能目录（npx 只复制此目录）
  SKILL.md                   # 入口：模型、启发式、Agent 协议
  references/
    spec-mini.md             # 日常推荐语法
    spec-full.md             # Full Spec 增量与 TODO 地图
    syntax.md                # 最短 Go→XGo 对照（含 1.8）
    classfiles.md            # SDF、yap、cobra、gsh、spx、autolambda、字段
    domain-text-lit.md       # json` / tpl` / regexp` ...
    llgo-interop.md          # C/Python 导入与 -llgo
    playground.md            # play.xgo.dev 学习路径
    scenarios.md             # 工程 / STEM / 数据科学选型
    sources.md               # 官方链接与安装说明
evals/                       # 技能评测冒烟用例（不会安装）
```

## 校验仓库

```bash
python3 - <<'PY'
import yaml, glob, os, re
for f in glob.glob('evals/**/*.yaml', recursive=True):
    yaml.safe_load(open(f))
refs = {os.path.basename(p) for p in glob.glob('skills/xgo-dev/references/*.md')}
skill = open('skills/xgo-dev/SKILL.md').read()
routed = {m for m in re.findall(r'references/([\w\-]+\.md)', skill)}
assert routed == refs, f'SKILL.md 路由与 references 不一致: 多 {routed-refs} 缺 {refs-routed}'
print('通过：YAML 可解析，references 齐全且已全部路由')
PY
```

## 来源

- XGo 官网：https://xgo.dev/
- 语言仓库：https://github.com/goplus/xgo
- XGo 1.8.0 发布：https://github.com/goplus/xgo/releases/tag/v1.8.0
- Quick Start：https://github.com/goplus/xgo/blob/main/doc/docs.md
- `for` 语句：https://github.com/goplus/xgo/blob/main/doc/for.md
- Classfile 指南：https://github.com/goplus/xgo/blob/main/doc/classfile.md
- Playground：https://play.xgo.dev/

## 状态与边界

- 对齐 **XGo v1.8.0**（2026-11-20 发布），蒸馏参考日 2026-11-29。
- autoclosure / auto lambda 依据 1.8.0 release、提案（#2818、#2828）与实现核实；
  撰写时官方 `doc/` 尚无对应 prose 文档。
- 本技能是蒸馏指南，不替代官方 Spec。ydb、LLGo、个别 Domain Text tag
  未在所有环境逐一实测。
