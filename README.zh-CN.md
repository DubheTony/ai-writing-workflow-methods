# 一种类似于 Boosting 或者 Pipeline 思想的 AI Agent 辅助写作工作流

[English](README.md) | [中文](README.zh-CN.md)

本项目整理一套可迁移的 AI 辅助写作方法，覆盖从任务判断、材料整理、起草到修订和交付检查的完整过程。

工作流按任务选择必要的步骤和工具，不要求每次启用同一组 Skills。负责任务的主 Agent 统筹判断、起草、复核与整合；专门工具提供分析或局部处理能力，不替代主 Agent 对事实、用户约束和最终文本的判断。方法文档使用通用流程和虚构示例，不包含个人语料或本机专属配置。

## 方法文档

- [从任务输入到交付验收](docs/01-writing-workflow.md)
- [Skills 编排与交接](docs/02-skill-orchestration.md)
- [文风定量画像](docs/03-style-measurement.md)
- [修订与交付验收](docs/04-revision-and-acceptance.md)
- [方法效果评估与空白记录模板](docs/05-evaluation.md)

## 数据与引用边界

项目中只使用了重新编写的虚构示例和通用方法。

有关定量的章节用了虚构的示意数值。

实际使用了多个第三方的写作相关的 Skills，记录了名称、来源链接和核验日期；能确认的上游提交、版本和许可一并记录，无法确认的标为未知。没有复制他们的提示词。

## 许可

本仓库原创方法文档采用 [知识共享署名 4.0 国际许可协议（CC BY 4.0）](LICENSE)；引用的第三方 Skills 及其原始材料不在此许可范围内。
