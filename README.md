# ai-content-agent-workflow

AI 内容生产 Agent 工作流 / Prompt 模板库 / 批量生图流程 / 商业封面案例

## 项目简介

`ai-content-agent-workflow` 是一个面向 AI 内容生产的 Agent 工作流项目，聚焦于网文封面、公众号历史人物配图、小红书图文、广告海报创意、AI 美工作品集和批量 Prompt 生成等方向。

项目目标不是单次生成一张图片，而是沉淀一套可复用、可扩展、可自动化的内容生产流程：从选题输入、风格拆解、Prompt 生成、负面词约束、批量生图、版本迭代，到最终形成可展示的商业案例。

当前项目主要用于记录和展示我如何使用 Claude Code、Codex、GPT、Claude、DeepSeek 等 AI 工具协同完成内容创作、工作流设计和自动化生产。

## 项目目标

- 建立一个结构化 Prompt 模板库，覆盖多类内容生产场景。
- 将 AI 生图任务从“凭感觉写 Prompt”升级为“可复用的 Agent 工作流”。
- 用 Agent 辅助完成任务拆解、变量抽取、风格统一、负面词生成和版本管理。
- 支持从单张图创作扩展到批量化内容生成。
- 为 AI 内容生产、Prompt 资产管理和自动化工作流搭建提供可复用的项目样例。

## 当前使用工具

- Claude Code：用于项目结构设计、文档生成、代码和工作流协同。
- Codex：用于仓库搭建、文件生成、自动化脚本规划和 GitHub 项目维护。
- GPT：用于内容策略、Prompt 结构化、文案优化和多版本生成。
- Claude：用于长文本分析、案例拆解、风格描述和创作方向扩展。
- DeepSeek：用于中文语义优化、批量 Prompt 生成和低成本草稿推理。
- Midjourney / Stable Diffusion / Flux / 即梦 / 可灵等生图工具：用于图像生成与风格测试。
- n8n / 飞书表格 / API：计划用于后续自动化批量任务编排。

## 主要应用场景

1. 网文小说封面  
   例如悬疑、玄幻、都市、古风、重生、灵异题材封面。

2. 公众号历史人物配图  
   例如曾国藩、左宗棠、范蠡、文种等历史人物文章头图。

3. 小红书美食图文  
   例如港式茶餐厅、普洱茶、汤圆、抹茶拿铁等生活方式内容。

4. 广告海报创意  
   例如课程海报、品牌活动海报、电商推广图和信息流广告图。

5. AI 美工作品集  
   将 Prompt、生成结果、优化记录和案例复盘整理成作品集。

6. 批量 Prompt 生成  
   根据表格变量批量生成不同主题、风格、尺寸和平台适配版本。

## Agent 工作流流程图

```mermaid
flowchart TD
    A[选题或商业需求输入] --> B[Agent 拆解内容目标]
    B --> C[提取关键词与视觉变量]
    C --> D[匹配 Prompt 模板]
    D --> E[生成正向 Prompt]
    D --> F[生成负面 Prompt]
    E --> G[风格统一与平台适配]
    F --> G
    G --> H[单张测试生成]
    H --> I{效果是否达标}
    I -- 否 --> J[Agent 分析问题并迭代 Prompt]
    J --> H
    I -- 是 --> K[批量生成变体]
    K --> L[人工筛选与标注]
    L --> M[案例沉淀与作品集归档]
```

## Prompt 模板示例

```text
Create a cinematic Chinese webnovel cover for "{{title}}".
Theme: {{theme}}
Main visual: {{main_character}}, standing in {{scene}}
Mood: mysterious, dramatic, high tension
Style: commercial book cover, detailed lighting, strong contrast, vertical composition
Text area: leave clean space at the top for Chinese title typography
Aspect ratio: 2:3

Negative prompt:
low quality, blurry, extra fingers, bad anatomy, messy text, watermark, logo, duplicated face
```

## 项目成果

- 已整理 4 类核心 Prompt 模板：网文封面、历史人物配图、小红书美食图文、广告海报。
- 已形成 3 条关键工作流：内容 Agent 工作流、批量生图工作流、Prompt 优化工作流。
- 已沉淀多个示例案例，包括《入殓听声》网文封面、历史人物公众号配图、小红书美食内容和 AI 美工作品集方向。
- 已形成可继续扩展的项目路线图和案例记录模板。

## 后续计划

- V0.1：完成 Prompt 模板库初版。
- V0.2：形成标准化工作流文档。
- V0.3：接入飞书表格、n8n 和 API。
- V0.4：实现批量化内容生成和结果归档。
- V0.5：形成可展示的在线 Demo 或案例页面。

## 项目价值

本项目关注 AI 内容生产中的实际流程问题：如何把零散 Prompt、单次生图和人工经验，整理成可复用、可追踪、可批量迭代的工作流。

项目重点包括：

- 让不同内容类型拥有稳定的 Prompt 结构。
- 让生图任务可以从单张测试扩展到批量生成。
- 让 Agent 在任务拆解、风格统一、负面词约束和版本复盘中发挥作用。
- 让内容生产结果可以沉淀为案例库和作品集。

这个仓库将持续记录项目进展、Prompt 资产、工作流设计和真实案例，是一个正在推进中的 AI Agent 内容生产项目。
