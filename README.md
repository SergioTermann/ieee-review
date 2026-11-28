# IEEE Transactions 投稿前模拟审稿

`ieee-review` 是一个面向计算机科学和人工智能论文的 Codex skill。它读取当前项目中的 LaTeX 稿件，从 IEEE Transactions 审稿人的视角检查论文的创新性、技术论证和实验证据，并给出具体修改建议和逐条回信指导。

## 安装

在论文项目根目录运行以下命令，将 skill 安装到该项目：

```bash
git clone https://github.com/SergioTermann/ieee-review.git .agents/skills/ieee-review
```

## 使用

在论文项目目录打开 Codex，然后输入：

```text
请使用 $ieee-review 审查当前项目的 LaTeX 论文，给出修改建议和逐条回信指导。
```

如果项目里有多篇稿件，可以直接指定主文件，也可以给出目标期刊和输出语言：

```text
请使用 $ieee-review 审查 manuscript/main.tex，目标期刊是 IEEE TPAMI，请用英文输出。
```

也可以直接粘贴论文或摘要。只提供部分材料时，报告会说明评审范围、无法核实的内容和推荐结论的适用范围。

## 评审流程

1. 自动识别 LaTeX 主稿，按引用顺序读取章节、附录、参考文献、公式和表格，并在工具可用时查看关键图像。
2. 核对核心主张和证据，重点检查与最接近工作的差异、方法假设、数据划分、基线公平性、消融、统计和可复现性。
3. 将意见定位到章节、LaTeX 标签或文件行号，说明问题如何影响结论，并给出可执行的修改方案。

默认以只读方式评审，输出语言为中文。模拟推荐依据已读材料，实际录用决定由期刊编辑作出。

## 报告结构

| 部分 | 内容 |
| --- | --- |
| Summary | 简述研究问题、方法、贡献及主要结果。 |
| Overall Assessment | 评价创新性、技术扎实度、写作和实验，并在材料充分时给出 Accept、Minor Revision、Major Revision 或 Reject 的模拟推荐。 |
| Major Concerns | 按重要性列出影响核心结论、有效性或复现的问题，每条附具体修改建议。 |
| Minor Concerns | 列出表达、图表、引用、公式或格式方面的局部问题及修改建议。 |
| Suggestions for Rebuttal | 对应每条审稿意见，说明正文如何改、回信如何回应、应提供什么证据。 |

完整评审规则见 [SKILL.md](SKILL.md)。
