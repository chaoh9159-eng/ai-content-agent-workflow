# 内容 Agent 工作流

## 工作流目标

该工作流用于将一个模糊的内容需求转化为可执行的 AI 图文生产任务。Agent 的核心作用是帮助创作者完成选题拆解、视觉变量提取、Prompt 生成、风格统一和版本管理。

## 输入

输入可以是以下任意一种：

- 一个标题，例如《入殓听声》。
- 一段小说简介。
- 一个公众号文章主题，例如“曾国藩为什么能成事”。
- 一个小红书选题，例如“港式茶餐厅必点清单”。
- 一个广告需求，例如“AI 绘画训练营招生海报”。

## Agent 处理步骤

### 1. 内容目标识别

Agent 先判断内容属于哪一类任务：

- 网文封面
- 历史人物配图
- 小红书图文
- 广告海报
- 作品集案例
- 批量 Prompt 生成

### 2. 关键词与变量抽取

Agent 从输入中提取以下变量：

| 变量类型 | 示例 |
| --- | --- |
| 主题 | 入殓听声 |
| 内容类型 | 悬疑灵异网文封面 |
| 主体 | 入殓师、棺材、老收音机 |
| 场景 | 午夜殡仪馆 |
| 情绪 | 阴冷、紧张、神秘 |
| 色彩 | 冷蓝、灰黑、烛光黄 |
| 平台 | 网文平台 / 公众号 / 小红书 / 广告投放 |

### 3. 匹配 Prompt 模板

Agent 根据内容类型选择对应模板：

- `prompts/webnovel-cover-prompts.md`
- `prompts/historical-wechat-prompts.md`
- `prompts/xiaohongshu-food-prompts.md`
- `prompts/ad-poster-prompts.md`

### 4. 生成正向 Prompt

Agent 将变量填入模板，并补充以下内容：

- 画面主体
- 环境细节
- 光影风格
- 构图要求
- 标题留白区域
- 平台尺寸

### 5. 生成负面 Prompt

Agent 根据任务类型生成负面词约束：

- 人像错误：bad anatomy, extra fingers, distorted face
- 图片质量：low quality, blurry, low resolution
- 文本问题：messy text, unreadable text, random text
- 商业图问题：watermark, logo, fake brand
- 风格偏差：cartoonish, childish style, wrong costume

### 6. 版本输出

每个任务默认输出 3 个版本：

- A 版：商业主流方向
- B 版：更强风格化方向
- C 版：更适合平台传播的方向

## 输出格式

```markdown
## 内容任务

- 类型：
- 标题：
- 平台：
- 目标：

## 视觉变量

- 主体：
- 场景：
- 情绪：
- 色彩：
- 构图：

## Prompt A

...

## Prompt B

...

## Prompt C

...

## Negative Prompt

...
```

## Agent 如何参与

- 任务拆解：将自然语言需求拆成可执行字段。
- 风格统一：控制系列图的色彩、构图和画面质感。
- 负面词约束：降低生图中的文字、手部、面部和风格错误。
- 版本迭代：根据生成结果描述问题并提出下一轮 Prompt。
- 结果归档：记录最终版本、使用工具、参数和复盘。
