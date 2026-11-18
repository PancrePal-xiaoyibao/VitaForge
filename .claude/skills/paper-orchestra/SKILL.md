---
name: paper-orchestra
description: "Draft a research paper from raw materials: outline, literature review, sections, figures, quality rating. Outputs LaTeX, Markdown, or DOCX. Use when writing or rating manuscripts."
license: Apache-2.0
compatibility: Requires Python 3.10+ and an LLM provider key (Gemini or OpenAI). See references/requirements.txt. LaTeX or pandoc only needed at the output stage.
metadata:
  author: paper-orchestra (SEALab-bio) · packaged for Claude_skill_pool
  version: "1.1.0"
  domain: [academic-writing, research]
  tags: [paper-writing, literature-review, autorater, markdown, docx, latex]
  upstream: https://github.com/SEALab-bio/paper-orchestra
---

# paper-orchestra · 科研论文流水线

把原始材料（想法、数据、图表、文献）转成一篇结构完整的论文草稿，并用自动评审器打分。

## Purpose

一个 agent 只需要读这一份说明书，就能驱动整条论文生成流水线：生成大纲 → 写文献综述 → 分节写作 → 内容精修 → 出图 → 自动评审。

**输出格式不限定**：原生支持 LaTeX（内置 CVPR/ICLR 模板），正文内容同时可落 Markdown 或 DOCX。

## When To Use

用于以下场景：

- 要把研究材料（数据、图、笔记）变成完整论文草稿
- 要生成或改进文献综述（literature review）
- 要生成符合期刊格式的稿件：**LaTeX（CVPR/ICLR 模板）、Markdown 或 DOCX**
- 要对草稿做自动质量评审（citation F1、文献综述质量、论文质量）
- 要在投稿前快速检查稿件的结构与引用完整性

**不适用**：不用于数据分析和统计作图（那是别的技能）。

## Output Formats

流水线产出的**正文内容与格式无关**——大纲、综述、分节正文都是纯文本结构。落地成什么载体由输出阶段决定：

| 目标载体 | 怎么做 | 适用场景 |
|---|---|---|
| **LaTeX**（原生） | `--template cvpr2025` 或 `iclr2025`，直接生成 `.tex` | 投 CVPR / ICLR 等会议 |
| **Markdown** | 生成后取正文内容，或 `pandoc template.tex -o paper.md` | 预印本、内部评审、GitHub 仓库 |
| **DOCX** | `pandoc template.tex -o paper.docx`，或按模板结构重排 | **期刊投稿、基金本子、学位论文、技术报告** |

> **DOCX 场景往往比 LaTeX 更多。** 多数期刊与机构收 Word 稿，多数合作者不会编译 LaTeX。
> 不要因为内置模板是 LaTeX 就把输出限制成 LaTeX——模板只是排版参考，不是唯一出路。

### 转 DOCX 的推荐做法

```bash
# 1. 先按最接近的模板生成 LaTeX，拿到完整结构与图注
python paper_writing_cli.py --template cvpr2025 --output ./my-paper

# 2. 转 DOCX（保留章节、公式、图注、参考文献）
pandoc ./my-paper/template.tex -o ./my-paper/paper.docx \
  --reference-doc=my-journal-template.docx    # 换成目标期刊的 Word 模板

# 3. 转 Markdown（便于 diff、评审、再加工）
pandoc ./my-paper/template.tex -o ./my-paper/paper.md
```

若目标期刊有 Word 模板，用 `--reference-doc` 指定它，pandoc 会把样式映射过去（标题层级、字体、页边距）。

## Prerequisites

- Python 3.10+
- 依赖见 `references/requirements.txt`，安装：`pip install -r references/requirements.txt`
- 一个 LLM provider key：`GEMINI_API_KEY` 或 `OPENAI_API_KEY`（导出到环境变量）
- 输出阶段才需要的工具：LaTeX（编 PDF）或 pandoc（转 md/docx）

## 目录结构

```
paper-orchestra/
├── SKILL.md                      # 本文件
├── paper_writing_cli.py          # 主入口 CLI
├── paper_writing_cli.sh          # 同上（shell 包装）
├── methods/                      # 流水线核心
│   ├── paper_writer.py           # 主编排器
│   ├── paper_writer_with_plotting.py
│   ├── agents/                   # 5 个流水线阶段 agent
│   │   ├── outline_agent.py              # 大纲
│   │   ├── literature_review_agent.py    # 文献综述
│   │   ├── section_writing_agent.py      # 分节写作
│   │   ├── content_refinement_agent.py   # 内容精修
│   │   └── plotting_agent.py             # 出图
│   └── prompts/                  # 各阶段提示词
├── autoraters/                   # 自动评审器（5 个）
│   ├── citation_f1.py            # 引用准确率
│   ├── lit_review_quality.py     # 文献综述质量
│   ├── sxs_lit_review_quality.py # 对照式综述质量
│   ├── sxs_paper_quality.py      # 对照式论文质量
│   ├── agent_review.py           # agent 综合评审
│   └── prompts/                  # 评审提示词
├── templates/                    # 排版模板（起点，非限制）
│   ├── cvpr2025/
│   └── iclr2025/
├── utils/                        # LLM 后端、PDF、搜索、解析工具
├── assets/overview.png
└── references/                   # 上游 README、requirements、LICENSE
```

## 怎么用

### 主入口

```bash
python paper_writing_cli.py --help
```

### 典型流程

```bash
# 1. 准备输入：想法 / 数据描述 / 图表 / 参考文献

# 2. 生成稿件（LaTeX 原生）
python paper_writing_cli.py --template cvpr2025 --output ./my-paper

# 3. 按需转格式
pandoc ./my-paper/template.tex -o ./my-paper/paper.docx --reference-doc=<期刊模板>.docx
pandoc ./my-paper/template.tex -o ./my-paper/paper.md

# 4. 自动评审
python autoraters/citation_f1.py --paper ./my-paper/template.tex
python autoraters/lit_review_quality.py --paper ./my-paper/template.tex
python autoraters/sxs_paper_quality.py --paper ./my-paper/template.tex
```

### 五个评审器各查什么

| 评审器 | 检查什么 | 输出 |
|---|---|---|
| `citation_f1.py` | 引用是否准确对应文献 | F1 分数 |
| `lit_review_quality.py` | 文献综述的覆盖度与深度 | 质量分 |
| `sxs_lit_review_quality.py` | 两个综述的对照评分（side-by-side） | 胜/负/平 |
| `sxs_paper_quality.py` | 两篇论文的对照评分 | 胜/负/平 |
| `agent_review.py` | agent 视角的综合评审 | 评审报告 |

## 关键约定

1. **模板是起点不是限制**：内置 cvpr2025 / iclr2025 提供结构与排版参考。投其他期刊时，用最接近的模板生成，再用 `--reference-doc` 映射目标期刊的 Word 模板。
2. **评审器不做事实核查**：它们评结构、引用、表述质量，不验证实验结论是否成立。
3. **LLM key 不进代码**：只从环境变量读。
4. **图注与编号**：转 DOCX 时 pandoc 会保留图注文本，但交叉引用编号可能需手调；建议转后核对图表编号。

## 来源与许可

- 上游：https://github.com/SEALab-bio/paper-orchestra
- 许可：Apache License 2.0（见 `references/LICENSE`）
- 本技能为原样收录 + 说明书封装，未修改上游代码逻辑

## 已知安全告警（收录时评估，未修）

| 项 | 内容 |
|---|---|
| 位置 | `utils/paper_banana_utils.py:308` |
| 告警 | Bandit B102 `exec_used`（CWE-78，MEDIUM） |
| 实际用途 | 执行 LLM 生成的 matplotlib 绘图代码，实现"论文出图"能力 |
| 风险判断 | 执行的是本地生成的绘图脚本，不接收外部输入；但若 LLM 输出被污染，存在代码执行面 |
| 处置 | 不改上游逻辑（改了会破坏出图功能）。消费端若在不受信环境使用，建议在容器内运行 |

## Troubleshooting

| 症状 | 原因 | 修法 |
|---|---|---|
| `ModuleNotFoundError` | 依赖未装 | `pip install -r references/requirements.txt` |
| `GEMINI_API_KEY not set` | 未导出 provider key | `export GEMINI_API_KEY=...` |
| .tex 编译失败 | 缺 LaTeX 宏包 | 装完整 TeX Live；或只转 md/docx 不编译 |
| pandoc 报缺少转换器 | 未装 pandoc 或 LaTeX 引擎 | `pandoc --version` 确认；转 docx 不需 LaTeX |
| 模板路径找不到 | 未在技能根目录运行 | `cd` 到本技能目录再执行 |
| autoraters 报编码错误 | Windows 默认编码 | 设 `PYTHONUTF8=1` |
