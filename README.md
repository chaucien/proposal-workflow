# 研究生学位论文开题 Skill

**从一个想法，到一份论证清晰、方案具体的研究生学位论文开题报告。**

研究生学位论文开题 Skill，将选题探索、文献比较、研究框架、方案设计和报告写作组织成一套连续推进的工作流。你可以从一句模糊的想法开始，也可以带着已有题目、文献或草稿接入，逐步明确值得研究的问题、准备作出的推进，以及实现目标的具体路径。

每一步都有明确产出，每次推进都有评价依据。内容敲定后，使用你指定的 LaTeX 模板生成 PDF，同时交付可再次编译的源文件。内置**示例开题报告模板**，可直接使用，也可替换为自己需要的模板。

## 让选题在文献中收敛

从你的兴趣、观察和现有材料出发，检索专业术语与相关研究，比较已有工作、争议和推进空间。文献帮助形成候选，候选决定下一轮需要回答什么；经过反复比较与修订，研究问题、价值和边界逐步清晰。

候选选题以同一张表并列呈现，给出最高五星的推荐等级和具体理由。选题的推进依靠实际论证、研究条件和关键取舍。

## 让研究内容共同支撑目标

围绕已经明确的问题与目标，提炼关键困难，划分必要的研究内容，说明每项内容的作用、预期产出及相互关系，形成拟研究框架和有比较依据的拟贡献、拟创新点。

随后把框架落实为具体方案：用什么材料，采用什么方法，如何实施，怎样验证或论证，现有资源和研究周期能否支撑。研究内容、方法与贡献在同一条逻辑中展开。

## 让每一次推进都可接续

开题信息、文献矩阵、调研总结、候选论证、研究框架和研究方案，持续保存在结构明确的 Markdown 文档中。项目档案记录当前判断、有效材料和下一步，已有成果可以直接复用。

每个关键判断都对应通过条件和具体依据；发现缺口时，回到负责该问题的环节定向修订。下一次继续时，从已有成果接着推进。

## 研究生学位论文开题工作流

![研究生学位论文开题工作流](figs/研究生学位论文开题工作流.svg)

| 动作 | 使用的子 skill | 主要产出 |
| --- | --- | --- |
| 1. 梳理开题信息并建档 | [proposal-intake](skills/proposal-intake/SKILL.md) | 开题信息.md |
| 2. 文献调研 | [proposal-literature-review](skills/proposal-literature-review/SKILL.md) | 文献矩阵.md、文献调研与总结.md |
| 3. 选题分析与收敛 | [proposal-topic-selection](skills/proposal-topic-selection/SKILL.md) | 候选选题与论证.md |
| 4. 设计研究内容与逻辑结构 | [proposal-research-logic](skills/proposal-research-logic/SKILL.md) | 拟研究框架.md |
| 5. 设计研究方案并分析可行性 | [proposal-methodology](skills/proposal-methodology/SKILL.md) | 研究方案.md |
| 6. 写作、定稿与排版核验 | [proposal-writing](skills/proposal-writing/SKILL.md) | 开题报告.md、开题报告.pdf、LaTeX 源文件 |

2↔3反复迭代，形成有依据且当前拟推进的选题；4明确研究结构、拟贡献与拟创新点；5落实实施、验证与可行性；6完成正文和 PDF 交付。每个阶段按实际依据判断能否推进，未通过时定向修订。

输入输出、通过条件与返修关系见[主 skill 的工作衔接](SKILL.md#工作衔接)及对应子模块。

## 安装与快速开始

### 直接读取源码

收到 `proposal-workflow/` 文件夹后，可以在支持读取本地文件的 AI 助手中指定读取 [SKILL.md](SKILL.md)。同时保留其下全部子目录，助手会按当前任务读取相应模块和模板。课题材料保存在单独的课题目录，避免写入 skill 源码。

### Codex 本地使用

将完整 `proposal-workflow/` 文件夹放入用户级 `~/.agents/skills/`，或项目级 `.agents/skills/`。主入口与其内部子目录整体保留；如果已有同名安装，先核对原有内容再更新。安装路径和调用方式见 [Codex 官方技能说明](https://learn.chatgpt.com/docs/build-skills)。

安装后可使用以下提示：

```text
使用 $proposal-workflow。我是一名硕士生，目前只有一个想法：……
请先梳理开题信息，再结合实际文献逐步形成候选选题。
将过程材料保存在我指定的课题目录。
```

接续已有课题：

```text
使用 $proposal-workflow，读取当前课题的开题信息.md 和已有材料，
根据实际成果接着推进，优先处理影响当前阶段的缺口。
```

正文敲定后：

```text
使用 $proposal-workflow。开题报告正文已经敲定，
请按我指定的模板生成 PDF；未提供时使用内置示例模板，核对引用并逐页检查排版，
同时保留 LaTeX 源文件、题录和必要图件。
```

## 正文敲定后，交付正式 PDF

将 Markdown 正文映射到所选模板，按实际要求组织章节、表单和参考文献。内置示例提供完整的 LaTeX 排版文件；替换模板后，采用新模板对应的结构、样式和编译方式，核对引用、公式和图表，再逐页检查最终显示效果。

- [示例开题报告内容模板](skills/proposal-writing/assets/开题报告模板.md)：提供可按需要调整的 Markdown 框架。
- [示例 LaTeX 主文件](skills/proposal-writing/assets/latex/main.tex)：附带完整排版依赖，可替换为自己的模板。
- [模板来源与许可](skills/proposal-writing/assets/latex/NOTICE.md)：所采用版本、调整范围和原许可证。
- [排版与检查流程](skills/proposal-writing/references/LaTeX排版与检查.md)：内容迁移、编译、引用和显示检查。

默认课题文件按需要生成：

```text
课题目录/
├── 开题信息.md
├── 文献矩阵.md
├── 文献调研与总结.md
├── 候选选题与论证.md
├── 拟研究框架.md
├── 研究方案.md
├── 开题报告.md
├── 开题报告.pdf
└── latex/                 正文敲定后生成
    ├── main.tex
    ├── ref.bib
    └── styles/
```

使用内置示例时，在课题的 `latex/` 中编译：

```bash
latexmk -xelatex -interaction=nonstopmode -halt-on-error -file-line-error -outdir=.latex-build main.tex
```

最终交付包括课题根目录的 `开题报告.pdf`、对应 LaTeX 源文件、题录和必要图件。正文、引用和排版共同通过检查后完成交付。

## 运行条件

助手需要能够读取和维护 Markdown，并具有实际可用的文献检索与原文阅读工具。Notion、Zotero 等可以按环境选用，不作为固定依赖。

PDF 阶段需要所选模板对应的 LaTeX 环境；内置示例使用 XeLaTeX、Biber 与 latexmk。还需 PDF 文本提取和页面预览工具进行核查。模板必需的个人信息、实际研究基础和资源条件由用户提供，正文未敲定时继续使用 Markdown。

## 来源与项目状态

选题方法参考 [good-question](https://github.com/Rimagination/good-question)，具体方法出处保留在[选题子 skill](skills/proposal-topic-selection/SKILL.md#方法来源)中。示例模板的来源及第三方许可见[模板说明](skills/proposal-writing/assets/latex/NOTICE.md)。

当前提供工作流源码、结构化模板和示例 LaTeX 模板。示例已通过独立编译、中文显示、公式、表格与引用检查；整套工作流的端到端效果仍待真实案例验证。

研究生学位论文开题 Skill 自身的统一发布许可证尚待确定，内置模板的许可单独保留。发布内容为本目录中的方法、模板和说明，实际课题材料在独立课题目录中维护。
