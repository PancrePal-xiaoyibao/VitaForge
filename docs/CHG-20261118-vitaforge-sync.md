---
change_id: CHG-20261118-vitaforge-sync
version: 1
status: approved
date: 2026-11-18
program_ref: PROGRAM-20261118
upstream_change: CHG-20261118-research-intake（csp 侧）
approved_by: PI（2026-11-18 会话批准）
approved_at: 2026-11-18
---

# SPEC · VitaForge 科研资产同步

## 1. 背景与目标

### 1.1 背景

csp 已完成科研资产收录（`CHG-20261118-research-intake`，csp `f6a5940`）：新增 `paper-orchestra` 单技能与 `science-skills` 40 技能集合。VitaForge 是 csp 派生的**医学/生命科学品牌包**（BSL 1.1），需同步这些科研资产。

### 1.2 目标

| # | 目标 | 判据 |
|---|---|---|
| O1 | 把 `paper-orchestra` 与 `science-skills` 40 技能同步进 VitaForge 三端 | 三端技能数各增加 41 |
| O2 | **许可证合规**：Apache 2.0 内容进入 BSL 1.1 项目须保留原始声明 | 新增 `THIRD_PARTY_NOTICES.md` 并逐项列明 |
| O3 | `vitaforge-orchestrator` 能感知新增能力（但不硬编码跨包路由） | orchestrator 文档新增「能力族」段，非路由表 |
| O4 | README 技能矩阵数字与实际一致 | README 的 skills 计数更新 |
| O5 | 不破坏既有 25 技能 | `git status` 无删除；三端既有技能文件未改 |

### 1.3 非目标

- ❌ 不改 VitaForge 既有 25 个技能的内容
- ❌ 不改 `deploy/` 脚本逻辑（它按目录批量 merge，天然兼容新增技能）
- ❌ 不改 BSL 1.1 主许可（仅新增第三方声明文件）
- ❌ 不为新技能写编排路由（沿用 csp 新治理：只声明事实）

## 2. 现状

| 项 | 现状 |
|---|---|
| 三端技能数 | `.claude` 26 / `.codex` 25 / `.gemini` 25（`.claude` 多 1 个 `.md` 单文件形态） |
| 入口 | `vitaforge-orchestrator` |
| 许可 | **BSL 1.1**（业务源许可，比 Apache 严） |
| 部署机制 | `deploy/deploy.sh` 按目录批量 merge 到 `$HOME`，并额外写 `.agents/skills` |
| 组织形态 | **平铺** `.{claude,codex,gemini}/skills/<name>/`，无 package 层 |

### 2.1 与 csp 的形态差异（同步时的关键约束）

| 维度 | csp | VitaForge |
|---|---|---|
| 组织 | package 分层 | 技能平铺 |
| 镜像 | 三端镜像 | 三端镜像（同） |
| 许可 | 自有 | BSL 1.1（更严） |

→ 同步动作是**扁平复制**，不是搬 package 结构。

## 3. 设计决策

### D1 · 同步方式：平铺复制，不引入 package 层

| 项 | 内容 |
|---|---|
| 决策 | 把 41 个技能直接复制进 `.{claude,codex,gemini}/skills/` |
| 理由 | VitaForge 的组织形态是平铺；引入 package 层会破坏其 `deploy.sh` 的 merge 逻辑与品牌一致性 |
| 被否 | 建 `packages/` 子层 → deploy.sh 不识别，需改脚本，超出本单 |

### D2 · 许可证处理

| 项 | 内容 |
|---|---|
| 事实 | VitaForge = BSL 1.1；paper-orchestra 与 science-skills = Apache 2.0 |
| 判断 | Apache 2.0 是宽松许可，**可**并入更严的下游项目；但必须保留 Apache 声明与 NOTICE |
| 动作 | 新增 `THIRD_PARTY_NOTICES.md`：列明两个上游、Apache 2.0 全文引用、收录的目录范围 |
| 不做 | 不改 VitaForge 主 LICENSE（BSL 1.1 仍管辖自有内容） |

### D3 · orchestrator 更新方式

| 项 | 内容 |
|---|---|
| 决策 | 在 `vitaforge-orchestrator` 文档中新增「能力族」段，列出新技能族，**不写进路由表** |
| 理由 | 沿用 csp 新治理规范：仓库/品牌包只声明事实，路由由消费端决定 |
| 被否 | 写成路由条目 → 会造成跨包硬编码，与 `CHG-20261118-governance-slim` 冲突 |

## 4. 里程碑

| # | 里程碑 | 文件范围 | 验收 |
|---|---|---|---|
| M1 | 契约建立 | `docs/CHG-20261118-vitaforge-sync.md` | 本文件 |
| M2 | 41 技能同步三端 | `.{claude,codex,gemini}/skills/` | 三端各 +41，数量一致 |
| M3 | 第三方许可声明 | `THIRD_PARTY_NOTICES.md` | 两个上游 + Apache 引用 + 目录范围 |
| M4 | orchestrator 能力族更新 | `.codex/skills/vitaforge-orchestrator/SKILL.md` 等三端 | 含能力族段，无跨包路由 |
| M5 | README 矩阵更新 | `README.md` | 技能数与实际一致 |

## 5. 验收条件（AC）

- **AC1** 三端 skills 目录各新增 41 个技能（paper-orchestra 1 + science-skills 40），数量一致
- **AC2** `THIRD_PARTY_NOTICES.md` 存在，列明 paper-orchestra 与 science-skills 均为 Apache 2.0，含收录目录范围
- **AC3** `vitaforge-orchestrator` 三端文档含「新增能力族」说明，但不含跨包路由条目
- **AC4** README 的技能计数更新为实际值
- **AC5** 既有 25 个技能零删除、零内容修改
- **AC6** `deploy/deploy.sh` 未修改（验证其天然兼容新增技能）
- **AC7** paper-orchestra 技能在 VitaForge 内 `tier1` 的 Schema/Quality 结果与 csp 侧一致（A 94.8）

## 6. DoR / DoD

**DoR**：csp 侧 `CHG-20261118-research-intake` 已完成并 push；两个上游许可已核实。

**DoD**：AC1–AC7 全绿；commit + push。

## 7. 风险与回滚

| 风险 | 对策 |
|---|---|
| 41 技能涌入稀释品牌定位（25 → 66） | README 按「核心技能 / 扩展科研资产」分组，不混为一谈 |
| BSL + Apache 许可混淆 | `THIRD_PARTY_NOTICES.md` 明确边界：自有内容 BSL，收录内容 Apache |
| deploy.sh merge 冲突（同名技能） | 复制前检查重名；发现同名则加前缀避让 |
| 三端数量不一致 | 复制后强制核对三端计数 |

**回滚**：`git revert` 或删除新增技能目录即可；既有技能未动，无迁移。
