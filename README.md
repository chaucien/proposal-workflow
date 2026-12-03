# 研究生学位论文开题 Skill

**从一句模糊想法到一份有文献依据、逻辑连贯、方案可落地的开题报告。**

`proposal-workflow` 是一套面向通用 Agent Skill 生态的多阶段开题工作流。它把研究生学位论文开题拆解为建档、文献调研、选题收敛、研究逻辑设计、研究方案设计与报告写作排版六个环节，既支持从零起步，也支持带着已有题目、文献或草稿中途切入。

## Skill 整体架构

一个主入口按需选用六个子 skill，规范与模板随包提供，课题档案、文献记录和阶段成果在独立课题目录中持续维护。下图展示分层架构与读写边界，阶段推进与返修关系见后面的工作流图。

![研究生学位论文开题 Skill 整体架构](figs/研究生学位论文开题Skill整体架构.svg)

## 核心机制

- **状态中枢统一管理**：以 `开题信息.md` 为单一事实源，显式区分 `已确认 / 暂定 / 未知`，跨会话、跨周无缝接续。
- **质量门控与准入评价**：各阶段按「标准 → 依据 → 结论 → 缺口」核查，关键依据不足时携带具体缺口定向返修，不硬往下写。
- **统一文献矩阵与跨阶段复用**：全流程共用同一份 `文献矩阵.md` 与 `文献调研与总结.md`，强制记录实际阅读范围（摘要 / 章节 / 全文），杜绝编造文献。
- **Zotero 文献资产协同（推荐）**：优先读取 Zotero 课题库原文 PDF 与标准题录，打通精读到 `ref.bib` 导出闭环（未配置时也可本地存 PDF 兜底）。
- **Markdown 轻量迭代 → 原生 LaTeX 直出**：定稿前全程使用 Markdown 磨逻辑与结构，敲定后映射自定义或内置原生 LaTeX 模板编译 PDF 并逐页核验。
- **人机分工与决策留权**：AI 负责检索、比较、起草与核查，涉及选题取舍、范围边界与资源投入等实质判断时交由研究者拍板。

## 工作流总览

各环节的推进顺序、迭代循环与返修路径如下：

![研究生学位论文开题工作流](figs/研究生学位论文开题工作流.svg)

| 阶段 | 子 Skill | 解决什么问题 | 主要产出 |
| --- | --- | --- | --- |
| 1. 开题建档 | [proposal-intake](skills/proposal-intake/SKILL.md) | 梳理原始想法、研究背景、已有材料与约束条件，建立项目档案 | `开题信息.md` |
| 2. 文献调研 | [proposal-literature-review](skills/proposal-literature-review/SKILL.md) | 检索与比较相近工作、争议及推进空间，沉淀可复用文献证据 | `文献矩阵.md`、`文献调研与总结.md` |
| 3. 选题收敛 | [proposal-topic-selection](skills/proposal-topic-selection/SKILL.md) | 并列比较候选选题（含最高五星推荐与理由），收敛问题与边界 | `候选选题与论证.md` |
| 4. 研究逻辑 | [proposal-research-logic](skills/proposal-research-logic/SKILL.md) | 提炼关键困难，划分研究内容与组织关系，形成拟贡献与拟创新点 | `拟研究框架.md` |
| 5. 研究方案 | [proposal-methodology](skills/proposal-methodology/SKILL.md) | 细化实施路线、验证方式、创新差异、资源条件与进度风险 | `研究方案.md` |
| 6. 写作交付 | [proposal-writing](skills/proposal-writing/SKILL.md) | 逐节形成 Markdown 正文，定稿后按模板生成 PDF 并逐页核验 | `开题报告.md`、`开题报告.pdf`、`latex/` |

**推进与返修机制**：节点 `2 ↔ 3` 反复迭代，直至形成有文献依据的拟推进选题；文献调研作为共享能力，后续环节遇到证据缺口时可随时定向补查（共同维护同一份文献矩阵与总结，不另建副本）。任一环节未通过检查时，按缺口定位原因并回到对应模块修订，仅复核受影响成果。详细输入输出与通过条件见 [SKILL.md#工作衔接](SKILL.md#工作衔接)。

## 安装与使用

### 安装方式

本工作流遵循通用 `SKILL.md` 规范，适用于各类支持 Agent Skills 的 AI 编程或通用助手：

1. **作为 Skill 安装（推荐）**：将完整的 `proposal-workflow/` 文件夹整体放入所用助手的 Skills 目录（例如项目级 `.agents/skills/`、用户级 `~/.agents/skills/`，或对应客户端的自定义 skills 路径），保留内部全部子目录。
2. **直接引用源码**：若助手支持读写本地文件但未配置 Skills 目录，直接在对话中指定读取 [SKILL.md](SKILL.md)，助手会按当前阶段自动加载对应子模块与模板。

> [!IMPORTANT]
> 请始终将个人课题材料保存在**独立的课题目录**中，不要写入 `proposal-workflow/` 源码目录。

### 文献管理建议（可选）

关键文献精读需要原文 PDF，推荐使用 **Zotero** 统一管理文献，并通过 Zotero MCP（或导出的 `.bib` 与本地附件目录）让助手统一读取原文与题录，定稿时可直接导出标准 `ref.bib`。未配置 Zotero 时，也可先联网检索，遇到付费墙论文再手动下载 PDF 到本地供助手阅读。

### 按当前进度开始

**场景 A：只有一个模糊想法（从零启动）**

```text
请使用 proposal-workflow skill。我是一名硕士生，目前只有一个初步想法：……
请先梳理开题信息并建档，再结合实际文献逐步形成候选选题。
过程材料保存在我的课题目录：<你的课题目录路径>
```

**场景 B：已有题目、文献或草稿（中途接续 / 查漏补缺）**

```text
请使用 proposal-workflow skill，读取 <你的课题目录路径> 中的开题信息.md 及已有材料，
根据当前实际成果接着推进，优先处理影响当前阶段通过的缺口。
```

**场景 C：正文已定稿（生成正式 PDF）**

```text
请使用 proposal-workflow skill。开题报告正文已经敲定，
请按我提供的 LaTeX 模板生成 PDF（未提供时使用内置示例模板），
核对引用并逐页检查排版效果，同时保留可再次编译的源文件。
```

## 课题目录与产出物

过程文档按实际开展的阶段逐步生成，不预建空文件：

```text
课题目录/
├── 开题信息.md          # 项目档案：背景、课题定义、约束、各模块状态与待办
├── 文献矩阵.md          # 逐篇文献记录与实际阅读范围
├── 文献调研与总结.md    # 调研轮次、现状概览、比较依据与未决事项
├── 候选选题与论证.md    # 候选对比表、推荐等级、逐项论证与当前选择
├── 拟研究框架.md        # 关键困难、研究内容划分、组织关系与拟贡献/创新点
├── 研究方案.md          # 实施路线、验证方式、创新核验、可行性与进度风险
├── 开题报告.md          # Markdown 正文（定稿前在此迭代）
├── 开题报告.pdf         # 正文敲定并通过排版核查后的最终交付件
└── latex/               # 正文敲定后生成，保留完整可编译源文件
    ├── main.tex
    ├── ref.bib
    └── styles/
```

### 模板与排版说明

正文敲定后，工作流会将 `开题报告.md` 映射到指定 LaTeX 模板（用户模板优先，未指定时使用内置示例），核对引用、公式与图表并逐页检查显示效果：

- 内容结构参考：[示例开题报告内容模板](skills/proposal-writing/assets/开题报告模板.md)
- 内置排版文件：[示例 LaTeX 主文件](skills/proposal-writing/assets/latex/main.tex)（来源与许可见 [NOTICE.md](skills/proposal-writing/assets/latex/NOTICE.md)）
- 迁移与检查规范：[LaTeX 排版与检查流程](skills/proposal-writing/references/LaTeX排版与检查.md)

使用内置示例模板编译 PDF 需本地配置 `XeLaTeX`、`Biber` 与 `latexmk`（未配置 LaTeX 环境时，流程可止步于 `开题报告.md`），在课题的 `latex/` 目录下执行：

```bash
latexmk -xelatex -interaction=nonstopmode -halt-on-error -file-line-error -outdir=.latex-build main.tex
```

## 许可证

本项目原创的 Skill 指令、文档和图件采用 [MIT 许可证](LICENSE)。

内置 LaTeX 示例模板保留原作者 Boshi Yuan 的 [MIT 许可证](skills/proposal-writing/assets/latex/LICENSE)及[来源说明](skills/proposal-writing/assets/latex/NOTICE.md)。其中的上海交通大学校徽版权归上海交通大学所有，不属于软件 MIT 授权范围。
