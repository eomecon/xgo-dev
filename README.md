# xgo-dev

XGo（原 Go+）主题技能：按官方心智模型与 Classfile 最佳路径写改代码（Web→yap、CLI→cobra 等）。

## 安装

```bash
cp -R /path/to/xgo-skill ~/.cursor/skills/xgo-dev
```

目录内须含 `SKILL.md`。

## 结构

```
SKILL.md                 # 六层 + Agentic Protocol
references/spec-mini.md  # Mini Spec 蒸馏
references/spec-full.md  # Full Spec 增量（多 TODO）
references/llgo-interop.md # C/Python + LLGo
references/domain-text-lit.md # json` / tpl` / regexp` …
references/syntax.md
references/playground.md
references/classfiles.md # SDF / yap / cobra / spx …
references/scenarios.md
references/sources.md
evals/
```

## 试跑提示

1. 「用原生 XGo 写 Web，要发挥最佳优势，怎么做？」
2. 「按 docs.md 在 playground 里怎么学？」
3. 「用 XGo 写带子命令的 CLI 最小例子」

## 验证结构

可选：用外部校验器（如 `ct-create/scripts/quick_validate.py`）整体校验；本仓库自带结构自检，可直接运行：

```bash
python3 - <<'PY'
import yaml, glob, os, re
for f in glob.glob('evals/**/*.yaml', recursive=True):
    yaml.safe_load(open(f))                 # 所有用例 YAML 可解析
refs = {os.path.basename(p) for p in glob.glob('references/*.md')}
skill = open('SKILL.md').read()
routed = {m for m in re.findall(r'references/([\w\-]+\.md)', skill)}
assert routed == refs, f'SKILL.md 路由表与 references 不一致: 多 {routed-refs} 缺 {refs-routed}'
print('结构自检通过：YAML 可解析，references 齐全且已全部路由')
PY
```
