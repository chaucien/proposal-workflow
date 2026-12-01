# 模板来源与使用

本目录的示例开题报告 LaTeX 模板来自 [NemoYuan2008/SJTU-Thesis-Proposal](https://github.com/NemoYuan2008/SJTU-Thesis-Proposal)，原始用途为上海交通大学研究生学位论文开题报告，采用本地已使用的 v2.0 提交 `5c605d4`。来源与版本于 2026-12-01 核对。

- `styles/sjtu-thesis-proposal.sty`、`styles/sjtu-forms-common.sty`、`styles/sjtu-logo.pdf` 按该版本原样保留。
- `main.tex` 保留原模板的封面、填报说明、基本信息表、六部分正文及签名栏；将演示正文改成填写位置，去掉示例课题来源勾选和签名图片，未植入个人课题材料。
- `ref.bib` 仅保留真实题录的填写说明，使用时加入本课题已核实的引用。
- 软件部分保留原 [MIT 许可证](LICENSE)，版权声明为 Boshi Yuan。上海交通大学校徽版权归上海交通大学所有，不属于软件 MIT 授权范围。

本示例使用 XeLaTeX、Biber 和 latexmk 编译，包含原始学校的专用表单、校徽和填报文字。它作为可替换示例提供，实际使用优先采用用户指定的模板；更换时同步章节、表单、样式资源、引用和编译方式，并采用符合自身提交要求的内容。
