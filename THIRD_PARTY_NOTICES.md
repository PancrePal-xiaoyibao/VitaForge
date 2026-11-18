# Third-Party Notices · 第三方组件声明

本文件记录 VitaForge 收录的第三方开源资产及其许可条款。

VitaForge 自有内容适用 [Business Source License 1.1](./LICENSE)（2030-07-01 转 Apache 2.0）。
下列**收录内容**仍归其原始许可管辖，不受 BSL 约束。

---

## 1. paper-orchestra

| 项 | 内容 |
|---|---|
| 上游 | https://github.com/SEALab-bio/paper-orchestra |
| 许可 | **Apache License 2.0** |
| 收录目录 | `.{claude,codex,gemini}/skills/paper-orchestra/` |
| 收录方式 | 原样收录 + 说明书封装（`SKILL.md` 为本仓库新写），未修改上游代码逻辑 |
| 收录日期 | 2026-11-18 |
| 许可全文 | 见各端 `skills/paper-orchestra/references/LICENSE` |

**保留义务**：Apache 2.0 要求保留版权声明、许可全文与变更说明。本仓库：
- 保留 `references/LICENSE` 原文件
- 在其 `SKILL.md` 与 `references/README.md` 中标注上游来源
- 未修改上游代码逻辑，故无需额外变更声明

**已知安全告警（收录时评估，未修）**：
`utils/paper_banana_utils.py` 的 `exec`（Bandit B102 / CWE-78）用于执行 LLM 生成的 matplotlib 绘图代码，
为该技能出图能力的实现方式。不受信环境建议在容器内运行。

---

## 2. science-skills

| 项 | 内容 |
|---|---|
| 上游 | https://github.com/google-deepmind/science-skills （v1.4.0） |
| 许可 | **Apache License 2.0** |
| 收录目录 | `.{claude,codex,gemini}/skills/` 下 40 个技能（见下） |
| 收录方式 | 原样收录，未修改任何技能内容 |
| 收录日期 | 2026-11-18 |
| 许可全文 | 见仓库根 `LICENSE-science-skills`（若存在）；数据源条款见 `SKILL_LICENSES-science-skills.md` |

### 收录的 40 个技能

**结构生物学与蛋白质（9）**：alphafold-database-fetch-and-analyze、pdb-database、foldseek-structural-search、protein-sequence-msa、protein-sequence-similarity-search、interpro-database、uniprot-database、pymol、string-database

**基因组与变异（10）**：ensembl-database、dbsnp-database、clinvar-database、gnomad-database、ucsc-conservation-and-tfbs、encode-ccres-database、jaspar-database、unibind-database、quickgo-database、reactome-database

**转录组与表达（2）**：gtex-database、human-protein-atlas-database

**化合物与药物（5）**：chembl-database、pubchem-database、opentargets-database、openfda-database、clinical-trials-database

**文献检索（5）**：pubmed-database、literature-search-arxiv、literature-search-biorxiv、literature-search-europepmc、literature-search-openalex

**序列与本体（2）**：ncbi-sequence-fetch、embl-ebi-ols

**前沿模型（4）**：alphagenome-atlas-website-links、alphagenome-single-variant-analysis、alphagenome-variant-impact-score、predictingthepast

**工具类（3）**：credentials、uv、workflow-skill-creator

### 数据源条款提示

**重要**：这 40 个技能分别访问外部数据库（NCBI、Ensembl、UniProt、ChEMBL、PubChem 等）。
各数据源有**独立的使用条款**，与代码许可无关。使用前请核对：
- 上游 `SKILL_LICENSES.md` 列出各数据源的引用与条款链接
- 商业使用某些数据库内容可能需要授权

本仓库只收录访问代码，不转授数据内容的使用权。

---

## 3. 目录重命名说明

science-skills 上游的目录名为下划线形式（如 `chembl_database`），与其 `SKILL.md` 的
`frontmatter name`（连字符 `chembl-database`）不一致。该不一致会导致技能加载器索引混乱
（`[SCHEMA-HIGH] Directory name doesn't match frontmatter name`）。

收录时已把 **36 个目录重命名为 frontmatter 已有的连字符形式**，与三端一致。
此为**目录名规范化**，未改动任何 `SKILL.md` 内容。
