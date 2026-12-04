# 提示词工程知识库（Prompt Engineering Hub）

> 一个面向中文读者的提示词工程（Prompt Engineering）精选知识库：把分散在主流开源项目里的**方法论、系统提示词模式、实战技巧与场景模板**整理成一套有分类、可检索、能直接抄的手册。
>
> 内容提炼自 10+ 个高星开源项目与一线实战资料，所有关键结论都标注了出处，方便溯源与继续深入。

---

## 📚 目录导航

| 分类 | 内容 | 适合谁 |
| :--- | :--- | :--- |
| [01-方法论](./01-方法论/) | 提示词工程的核心原理、智能体系统提示词的 8 大设计原则、评估方法 | 想建立系统认知的人 |
| [02-系统提示词模式](./02-系统提示词模式/) | 拆解 v0、Manus、same.new、ChatGPT、Claude Code 等真实系统提示词 | 在造 Agent / AI 产品的开发者 |
| [03-技巧与框架](./03-技巧与框架/) | Zero-Shot、Few-Shot、CoT、ReAct、ToT、RAG 等经典技巧速查 | 想提升日常提问质量的人 |
| [04-场景模板](./04-场景模板/) | UI 生成、图像生成、代码编写、写作等可复制的提示词模板 | 想直接拿去用的人 |
| [05-开源项目索引](./05-开源项目索引/) | 高星开源项目清单、Star 数、特点、选用建议 | 想找轮子 / 深入源码的人 |

---

## 🧭 怎么读这座库

- **新手入门**：`03-技巧与框架/经典技巧速查.md` → `01-方法论/提示词工程核心原理.md`
- **在写 Agent 系统提示词**：`01-方法论/智能体系统提示词8大原则.md` → `02-系统提示词模式/` 全部案例
- **只想立刻抄模板**：直接翻 `04-场景模板/`
- **想找开源轮子**：`05-开源项目索引/开源项目全景.md`

---

## ⭐ 精选开源项目一览

| 项目 | Star（约） | 定位 |
| :--- | :--- | :--- |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 140k+ | 多模型提示词库 + 交互式提示词之书 |
| [x1xhlol/system-prompts-and-models-of-ai-tools](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools) | 110k+ | 主流 AI 工具的系统提示词与模型配置 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 69k+ | 体系化的提示词工程指南、论文、课程 |
| [PlexPt/awesome-chatgpt-prompts-zh](https://github.com/PlexPt/awesome-chatgpt-prompts-zh) | 60k+ | 中文角色提示词合集 |
| [danielmiessler/fabric](https://github.com/danielmiessler/fabric) | 32k+ | 把提示词当作可复用「模式」来组织的框架 |
| [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | 30k+ | 主流聊天机器人的内部系统提示词 |
| [anthropics/prompt-eng-interactive-tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial) | 26k+ | Anthropic 官方交互式教程 |
| [linshenkx/prompt-optimizer](https://github.com/linshenkx/prompt-optimizer) | 16k+ | 提示词优化 / A-B 测试工具 |
| [dontriskit/awesome-ai-system-prompts](https://github.com/dontriskit/awesome-ai-system-prompts) | 6k+ | 顶级 AI 工具系统提示词 + 逐条拆解 |
| [Vatsalmodi11/awesome-system-prompts](https://github.com/Vatsalmodi11/awesome-system-prompts) | — | 按用途分类的系统提示词目录 |

> Star 数为整理时（2026-12）的大致量级，仅作相对参考，会随时间变化。

---

## 🧩 一条贯穿全库的核心心法

1. **角色先行**：先定义"你是谁、负责什么、边界在哪"。
2. **结构化表达**：用标题、列表、XML 标签把规则分层，模型才解析得准。
3. **给工具写清楚说明书**：是什么、何时用、何时别用、调用格式是什么。
4. **让模型分步思考**：拆解 → 规划 → 执行 → 校验，而不是一步到位。
5. **喂给它环境上下文**：操作系统、目录、依赖库、当前日期都要给。
6. **用领域约束保质量**：指定库、风格、禁用模式、代码规范。
7. **划清安全边界**：定义拒绝协议与语气，别让模型自由发挥。
8. **用数据评估而不是肉眼**：改 Prompt 要有测试集与评分指标。

---

## 📖 内容来源与致谢

本库为学习整理用途，内容提炼自上述开源项目及社区一线资料，版权归原作者所有。每个文件内部都标注了具体出处链接。若你是原作者且不希望被收录，请提 Issue，我会立即移除。

- 部分实战模板与个人经验来自本地知识库（抖音收藏 → Obsidian 流水线）的消化笔记。
- 方法论主干参考 [Prompt Engineering Guide](https://www.promptingguide.ai/) 与 [Anthropic 官方教程](https://github.com/anthropics/prompt-eng-interactive-tutorial)。

---

## 🔄 更新

- 2026-12-04：初版，完成五大分类与开源项目索引。

MIT License · 自由使用，欢迎 Star 与贡献。
