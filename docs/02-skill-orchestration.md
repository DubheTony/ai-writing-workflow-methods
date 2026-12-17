# Skills 编排与交接

> 本文概括写作任务中的工具职责、组合方式与交接流程；第三方 Skill 仅列公开来源，不复制其提示词正文。

## 编排原则

Skill 按职责分工，不是需要逐个启用的功能清单。先判断任务类型，再选择需要的环节。主 Agent 对任务全程负责，串接时明确每个环节的输入、输出和交接关系；多个工具对同一问题意见不同时，由主 Agent 依据事实、文体和任务要求作最终判断，不以简单投票掩盖分歧。

## 选择与使用顺序

按“任务缺少哪种能力”选择工具，不按工具列表逐个调用。先选最小的完整组合；只有前一环节的产出确实需要下一环节时才继续。

| 需要完成的工作 | 选择方式 | 主 Agent 要检查什么 |
| --- | --- | --- |
| 补齐作者的经历、观点或叙事材料 | 使用访谈/素材收集流程；只问影响内容方向的问题 | 回答是否来自用户；未回答的问题是否被省略或标为待确认 |
| 组织长文结构 | 根据材料量选提纲、分节写作或探索式结构工具 | 结构是否回答任务问题；是否遗漏重要材料 |
| 修改文章 | 选择结构编辑或局部润色工具 | 修改范围是否明确；是否保留用户要求和事实 |
| 检查风格 | 选择规则检查、定量脚本或人工对照 | 检测结果是否只是候选问题；样本和指标是否适用 |
| 处理 Office/PDF 等成品 | 选择与格式对应的编辑、导出和检查工具 | 是否检查最终导出的文件，而非只看源文本或生成脚本 |
| 工具不可用 | 由主 Agent 手动完成同一职责，或说明确切阻碍 | 不声称运行过未使用的工具；不以无关工具替代 |

对于一项完整任务，主 Agent 负责：选择路线、准备输入、记录各工具的产出、解决冲突、决定是否采用建议、检查最终交付。工具提供局部能力，不拥有任务的最终判断权。避免重复调用只产生同类意见的工具；需要第二遍检查时，选择不同的检查目标。

### 工具交接记录

多个工具依次参与时，用简短记录防止信息丢失：

```text
环节：
目的：
输入（文件或内容范围）：
输出：
限制/未解决项：
主 Agent 的采用决定及理由：
```

只记录完成任务和复核所需的信息。不要把完整私人材料复制到公开记录或无关的第三方工具。

## 工具分工示例

### 写作与编辑

- **长文缺少素材**：先访谈和收集材料，再收敛结构并逐段成稿。可参考 [writing-fragments](https://github.com/yzsp-studio/writing-fragments)、[writing-shape](https://github.com/yuncang123/writing-shape)；需要逐步探索叙事方向时，可参考 [writing-beats](https://github.com/mattpocock/skills/tree/main/skills/in-progress/writing-beats)。
- **修改现有文章**：按标题和信息依赖拆分，逐节修改，不必整篇推倒重写。
- **结构化文档**：按背景收集、分节打磨和读者测试分阶段协作，可参考 [doc-coauthoring](https://github.com/anthropics/skills/tree/main/skills/doc-coauthoring)。
- **内部沟通**：先判定沟通类型，再按对应格式指南起草；可参考 [Anthropic Skills](https://github.com/anthropics/skills/tree/main/skills/internal-comms) 或 [MextAI/internal-comms](https://github.com/MextAI/internal-comms)。
- **需求与工程任务**：先整理需求，再拆成可执行的独立 issue；可参考 [mattpocock/skills](https://github.com/mattpocock/skills)。

### 成稿后的风格处理

- **AI 文风检查**：先报告候选问题和依据，再确认是否修改，改后复测。可参考 [lieflat-less-ai-tone](https://github.com/Xiangson/lieflat-less-ai-tone)。
- **第二遍语言检查**：可参考 [Humanizer-zh](https://github.com/op7418/Humanizer-zh)，不覆盖前一步的审阅结论或作者明确要求保留的内容。
- **局部润色或压缩**：按任务需要选择合适工具，不默认将全文改成同一种句式或长度。

### 文件格式与专门任务

- **Word**：精细编辑可参考 [docx](https://github.com/anthropics/skills/tree/main/skills/docx)；批量格式化可参考 [Word-Skill](https://github.com/ni1o1/claude-skill-docx-batch)。
- **PPT**：修改现有演示文稿可参考 [pptx](https://github.com/anthropics/skills/tree/main/skills/pptx)；新建或大幅重构可参考 [ppt-master](https://github.com/hugohe3/ppt-master)。
- **品牌视觉**：需要时参考 [brand-guidelines](https://github.com/anthropics/skills/tree/main/skills/brand-guidelines)。
- **PDF 与表格**：按文件类型选择相应工具；若工具会将文件发送到第三方服务，使用前确认数据处理方式符合任务要求。

## 不可用时的替代路径

如果适用工具不可调用或无法完成目标，不声称已经调用；按其负责的环节手动完成，或与用户确认是否暂停。涉及第三方服务、用户资料或外部写入时，先确认权限与数据边界。
