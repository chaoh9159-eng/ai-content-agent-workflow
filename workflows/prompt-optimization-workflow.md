# Prompt 优化工作流

## 工作流目标

该工作流用于将初版 Prompt 逐步优化成稳定、可复用、可批量化的 Prompt。重点解决 AI 生图中常见的风格漂移、主体不清晰、画面混乱、人物错误、文字乱码和商业排版困难等问题。

## 初版 Prompt 的常见问题

- 描述过于抽象，模型不知道主体是什么。
- 场景、人物、道具、情绪混在一起，重点不明确。
- 没有指定构图，导致后期无法加标题。
- 没有负面词，容易出现水印、乱码、畸形手和错误文字。
- 同一系列图片缺少统一风格。

## 优化步骤

### 1. 拆分 Prompt 模块

将 Prompt 拆成以下模块：

```text
内容类型
主体
场景
道具
情绪
光影
色彩
构图
平台尺寸
负面词
```

### 2. 明确主视觉

将模糊描述改成具体画面。

不推荐：

```text
a mysterious cover
```

推荐：

```text
a young funeral makeup artist standing beside a half-open coffin in a dim funeral home
```

### 3. 加入平台构图约束

不同平台需要不同构图：

- 网文封面：2:3 竖版，上方留标题区。
- 公众号头图：16:9 横版，左图右字或中间主体。
- 小红书：3:4 或 4:5 竖版，主体居中，顶部留标题。
- 广告海报：4:5、1:1 或 16:9，保留标题和 CTA 区域。

### 4. 加入风格统一字段

系列图片应统一：

```text
Style: cinematic realism, soft film grain, high contrast, premium editorial visual
Color palette: dark blue, warm gold, muted gray
Lighting: dramatic side light, soft rim light
```

### 5. 加入负面 Prompt

负面 Prompt 应根据场景定制。

人物类：

```text
bad anatomy, extra fingers, distorted face, duplicated face, wrong costume
```

商业海报类：

```text
messy typography, random text, watermark, logo, poor contrast, cluttered layout
```

美食类：

```text
fake food, plastic texture, dirty table, messy background, over-saturated
```

### 6. 生成多版本

每次优化至少生成 3 个方向：

- 真实商业版：更适合作品集和交付。
- 强风格版：更适合展示创意能力。
- 平台传播版：更适合公众号、小红书、广告投放。

## 迭代记录模板

```markdown
## Prompt 迭代记录

- 项目：
- 日期：
- 工具：
- 模型：
- 版本：

### V1 Prompt

...

### 生成问题

- 问题 1：
- 问题 2：
- 问题 3：

### 优化策略

- 强化主体：
- 调整构图：
- 增加负面词：
- 统一色彩：

### V2 Prompt

...

### 结果评价

- 是否可用：
- 可用于：
- 下一步：
```

## Agent 的作用

Agent 不只是生成 Prompt，而是作为创作流程中的协作角色：

- 根据结果描述定位问题。
- 将模糊反馈改写成可执行 Prompt 修改。
- 管理多版本 Prompt。
- 保持系列图风格一致。
- 帮助形成案例复盘和作品集说明。
