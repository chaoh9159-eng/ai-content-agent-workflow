# 广告海报 Prompt 模板

## 使用场景

用于生成广告海报、电商推广图、课程海报、品牌活动视觉、信息流广告创意图等。重点是商业视觉冲击、主体明确、卖点清晰、留白适合后期排版。

## Prompt 结构

```text
产品/活动 + 目标用户 + 核心卖点 + 主视觉 + 场景 + 视觉风格 + 构图 + 文案留白 + 尺寸
```

## 正向 Prompt 模板

```text
Create a high-converting advertising poster visual.

Product or campaign: {{产品或活动}}
Target audience: {{目标用户}}
Core selling point: {{核心卖点}}
Main visual: {{主视觉}}
Scene: {{场景}}
Mood: {{情绪}}
Style: modern commercial poster, premium, clean, eye-catching, high detail
Composition: strong focal point, clear blank space for headline and call-to-action
Lighting: {{光影}}
Color palette: {{色彩}}
Aspect ratio: {{比例}}
```

## 负面 Prompt 模板

```text
low quality, cluttered layout, messy typography, random text, watermark, logo,
overly complex background, poor contrast, blurry product, distorted product,
fake brand, unreadable text, cheap design, bad composition
```

## 可替换变量

| 变量 | 说明 | 示例 |
| --- | --- | --- |
| `{{产品或活动}}` | 商品、课程或活动 | AI 绘画训练营 |
| `{{目标用户}}` | 目标人群 | freelance designers and content creators |
| `{{核心卖点}}` | 卖点 | learn to create commercial visuals with AI |
| `{{主视觉}}` | 画面主体 | glowing creative workstation with AI image panels |
| `{{场景}}` | 使用场景 | modern studio desk |
| `{{情绪}}` | 情绪 | energetic, futuristic, professional |
| `{{光影}}` | 光影 | clean studio lighting, soft rim light |
| `{{色彩}}` | 色彩 | black, white, electric blue, warm orange accent |
| `{{比例}}` | 图片比例 | 4:5 / 16:9 / 1:1 |

## 示例：AI 绘画课程海报

```text
Create a high-converting advertising poster visual.

Product or campaign: AI image creation bootcamp
Target audience: freelance designers, content creators, small business owners
Core selling point: learn to create commercial posters, covers, and social media visuals with AI tools
Main visual: a professional creative workstation with floating AI-generated image panels, prompt cards, and design drafts
Scene: modern studio desk, clean and premium
Mood: energetic, futuristic, professional, inspiring
Style: modern commercial poster, premium, clean, eye-catching, high detail
Composition: strong focal point in the lower center, clear blank space at the top for headline and call-to-action
Lighting: clean studio lighting, soft rim light, subtle glow
Color palette: black, white, electric blue, warm orange accent
Aspect ratio: 4:5
```

## 示例：商业封面服务海报

```text
Create a premium service advertising poster visual.

Product or campaign: AI webnovel cover design service
Target audience: online fiction authors and content studios
Core selling point: fast generation of cinematic commercial book cover concepts
Main visual: several dramatic book cover mockups floating above a dark creative desk
Scene: professional design studio, monitor showing image generation interface
Mood: cinematic, efficient, premium, creative
Style: commercial advertising poster, realistic, sharp, high contrast
Composition: central mockup display, clean space on the right for headline and pricing
Lighting: dramatic studio lighting, blue and gold highlights
Color palette: dark gray, royal blue, gold accent
Aspect ratio: 16:9
```

## 适合 Agent 处理的任务

- 根据商品或服务自动拆解目标用户和卖点。
- 生成多个广告方向：高级感、科技感、生活方式、强促销。
- 输出适合投放平台的不同尺寸版本。
- 约束后期排版留白和主视觉位置。
- 与文案 Agent 协同生成标题、副标题和 CTA。
