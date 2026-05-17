# 批量图片生成工作流

## 工作流目标

该工作流用于将单个 Prompt 生产流程扩展为批量化图片生产流程。适用于批量生成网文封面、公众号历史人物配图、小红书封面、广告海报变体和 AI 美工作品集素材。

## 批量生成的核心思路

批量生成不是简单复制 Prompt，而是将 Prompt 拆成结构化变量，再由 Agent 或脚本根据变量表自动生成不同版本。

## 输入数据表结构

建议使用飞书表格、Notion、CSV 或 Google Sheets 管理任务。

| id | 内容类型 | 标题 | 主体 | 场景 | 风格 | 色彩 | 比例 | 状态 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 001 | 网文封面 | 入殓听声 | 入殓师 | 午夜殡仪馆 | 悬疑写实 | 冷蓝灰黑 | 2:3 | 待生成 |
| 002 | 历史人物 | 曾国藩 | 晚清重臣 | 书房 | 历史写实 | 棕黑金 | 16:9 | 待生成 |
| 003 | 小红书 | 港式茶餐厅 | 菠萝包奶茶 | 茶餐厅桌面 | 生活方式 | 暖黄茶棕 | 3:4 | 待生成 |

## 工作流步骤

### 1. 建立变量表

每一行代表一个生成任务。Agent 负责帮助补全缺失字段，例如：

- 如果只有标题，Agent 补充主体、场景、情绪和色彩。
- 如果只有文章主题，Agent 判断应使用历史人物模板还是广告海报模板。
- 如果需要系列风格，Agent 保持构图和色彩一致。

### 2. 选择模板

根据 `内容类型` 自动选择模板：

- 网文封面：竖版、强情绪、标题留白。
- 历史人物：横版、人物气质、公众号头图留白。
- 小红书：移动端竖图、食欲感、干净背景。
- 广告海报：商业主视觉、卖点留白、CTA 区域。

### 3. 批量生成 Prompt

Agent 将每一行变量转换为完整 Prompt。

示例输出：

```json
{
  "id": "001",
  "title": "入殓听声",
  "positive_prompt": "Create a cinematic Chinese webnovel cover...",
  "negative_prompt": "low quality, blurry, bad anatomy...",
  "aspect_ratio": "2:3",
  "status": "prompt_ready"
}
```

### 4. 调用生图工具

可接入的工具包括：

- Midjourney
- Stable Diffusion WebUI
- ComfyUI
- Flux
- 即梦
- 可灵
- 其他支持 API 的图像模型

### 5. 结果回填

每次生成后，将结果回填到表格：

| 字段 | 说明 |
| --- | --- |
| image_url | 生成图片地址 |
| selected | 是否入选 |
| score | 人工评分 |
| issue | 问题描述 |
| next_prompt | 下一轮优化 Prompt |

### 6. 版本迭代

Agent 根据结果问题进行迭代：

- 主体不清晰：加强 main visual 和 focal point。
- 风格不统一：补充 style reference 和 color palette。
- 文字乱码：增加 clean blank space，避免模型生成文字。
- 人物错误：加强服饰、朝代、脸部约束。
- 商品不突出：调整构图和光影。

## Agent 分工建议

- 选题 Agent：负责生成任务列表。
- Prompt Agent：负责结构化 Prompt。
- Style Agent：负责系列风格统一。
- QA Agent：负责检查图片问题。
- Archive Agent：负责归档版本和案例说明。

## 后续自动化方向

- 飞书表格作为任务管理入口。
- n8n 监听表格状态并调用 API。
- 图片生成完成后自动回填链接。
- Agent 根据评分自动生成下一轮 Prompt。
- 最终输出作品集页面或 GitHub Pages Demo。
