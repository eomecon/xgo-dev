<p align="center">
  <a href="README.md"><img alt="English (current)" src="https://img.shields.io/badge/English-current-2f81f7?style=for-the-badge"></a>
  <a href="README.zh-CN.md"><img alt="简体中文" src="https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-switch-6e7781?style=for-the-badge"></a>
</p>

<h1 align="center">xgo-dev</h1>

<p align="center">
  An agent skill for writing idiomatic <a href="https://xgo.dev/">XGo</a> (formerly Go+).
</p>

<p align="center">
  <img alt="skill version" src="https://img.shields.io/badge/skill-2.7.0-2ea44f">
  <img alt="XGo" src="https://img.shields.io/badge/XGo-1.8.0-00add8">
  <img alt="agents" src="https://img.shields.io/badge/agents-Claude%20Code%20%7C%20Cursor%20%7C%20Codex-8250df">
</p>

---

`xgo-dev` teaches coding agents the official XGo mental model: Mini Spec first,
Classfiles for applications, Domain Text Literals for embedded formats, LLGo for
C/Python interop, and the syntax added in XGo 1.8.

## Install

### npx (recommended)

The skill follows the open [Agent Skills](https://skills.sh) layout, so the
[`skills`](https://www.npmjs.com/package/skills) CLI can install, update, list,
and remove it.

```bash
# Global install for Claude Code
npx skills add eomecon/xgo-dev -g -a claude-code

# Global install for Cursor
npx skills add eomecon/xgo-dev -g -a cursor

# Project-local install (omit -g)
npx skills add eomecon/xgo-dev -a claude-code
```

Only one skill lives in this repo, so `--skill xgo-dev` is optional. To install
for every detected agent:

```bash
npx skills add eomecon/xgo-dev --skill xgo-dev -g -a '*'
```

Manage the installed skill:

```bash
npx skills list                 # show installed skills
npx skills update xgo-dev       # update to the latest commit / release
npx skills remove xgo-dev       # uninstall
```

> Requires Node.js 22.20+ for the `skills` CLI. Installs are copies, not
> symlinks, unless you choose the symlink mode.

### Manual

```bash
git clone https://github.com/eomecon/xgo-dev.git
mkdir -p ~/.claude/skills
cp -R xgo-dev/skills/xgo-dev ~/.claude/skills/xgo-dev
```

The installed directory must contain `SKILL.md`. For Cursor, use
`~/.cursor/skills/xgo-dev` (or `.cursor/skills/xgo-dev` inside a project).

## What it covers

| Area | Contents |
|------|----------|
| Mini / Full Spec | Recommended daily syntax, gaps and TODO boundaries, Full Spec deltas |
| Classfiles | yap (web), cobra (CLI), gsh (shell), spx (games), mcp, ydb, test |
| Domain Text Literals | `json\`...\``, `tpl\`...\``, `regexp\`...\``, `csv`, `xml`, `html` |
| LLGo interop | `-llgo`, `c"..."`, `py"..."`, C/Python imports |
| XGo 1.8 | `for..in`, autoclosure, auto lambda, class-field rules |
| Workflow | Agentic protocol, decision heuristics, honest limits |

### XGo 1.8 highlights

- **`for..in`** — a single variable binds the **value** (not the index), with an
  optional `if` filter and the `XGo_Enum()` iteration protocol.
- **autoclosure** — a `func() T` parameter annotated with the
  `__xgo_autoclosure_` prefix accepts a `T` expression and is evaluated lazily.
  Unannotated `func() T` parameters no longer convert implicitly.
- **auto lambda** — a Classfile can opt in through `gox.mod`
  (`autolambda times(1), forEver(0), ...`) and write `times 3 { ... }` instead of
  `times 3, => { ... }`.
- **class fields** — field declarations must precede functions, and only one
  ordinary top-level `var` block is allowed; use `.name` static members for
  globals.

## Usage

Once installed, ask your agent normally. Example prompts:

- "Write the smallest native XGo web service for `GET /p/:id` returning JSON."
- "Rewrite this Go `strconv.Atoi` error handling in idiomatic XGo."
- "Explain `for..in`, autoclosure, and auto lambda in XGo 1.8."
- "How should I structure a subcommand CLI with the cobra Classfile?"
- "When do I need `-llgo` versus a normal Classfile project?"

The skill routes each question to one reference file and returns runnable code,
a short explanation, and a verification command.

## Repository layout

```text
skills/xgo-dev/              # the installable skill (npx copies this folder)
  SKILL.md                   # entry point: models, heuristics, agent protocol
  references/
    spec-mini.md             # recommended daily syntax
    spec-full.md             # Full Spec deltas and TODO map
    syntax.md                # shortest Go-to-XGo cheat sheet (incl. 1.8)
    classfiles.md            # SDF, yap, cobra, gsh, spx, autolambda, fields
    domain-text-lit.md       # json` / tpl` / regexp` ...
    llgo-interop.md          # C/Python imports and -llgo
    playground.md            # learning path for play.xgo.dev
    scenarios.md             # engineering / STEM / data-science choices
    sources.md               # official links and install notes
evals/                       # smoke cases for skill evaluation (not installed)
```

## Validate the repository

```bash
python3 - <<'PY'
import yaml, glob, os, re
for f in glob.glob('evals/**/*.yaml', recursive=True):
    yaml.safe_load(open(f))
refs = {os.path.basename(p) for p in glob.glob('skills/xgo-dev/references/*.md')}
skill = open('skills/xgo-dev/SKILL.md').read()
routed = {m for m in re.findall(r'references/([\w\-]+\.md)', skill)}
assert routed == refs, f'SKILL.md routes != references: extra {routed-refs}, missing {refs-routed}'
print('OK: YAML parses; all references exist and are routed')
PY
```

## Sources

- XGo: https://xgo.dev/
- Language repo: https://github.com/goplus/xgo
- XGo 1.8.0 release: https://github.com/goplus/xgo/releases/tag/v1.8.0
- Quick start: https://github.com/goplus/xgo/blob/main/doc/docs.md
- `for` statement: https://github.com/goplus/xgo/blob/main/doc/for.md
- Classfile guide: https://github.com/goplus/xgo/blob/main/doc/classfile.md
- Playground: https://play.xgo.dev/

## Status and limits

- Aligned with **XGo v1.8.0** (released 2026-11-20); distilled on 2026-11-29.
- Autoclosure and auto lambda are verified against the 1.8.0 release, the
  proposals (#2818, #2828), and the implementation. Their prose documentation
  was not yet present in `doc/` at the time of writing.
- This skill is a distilled guide, not a replacement for the official specs.
  Some areas (ydb, LLGo, individual Domain Text tags) are not tested in every
  environment.
