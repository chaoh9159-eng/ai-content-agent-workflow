# 网文小说封面 Prompt 模板

## 使用场景

用于生成中文网文小说封面，适合悬疑、灵异、玄幻、都市、古风、重生、权谋、言情等题材。目标是生成具有商业封面感、强视觉冲突、明确主角和题材氛围的竖版图像。

## Prompt 结构

```text
题材类型 + 书名 + 主角设定 + 场景环境 + 情绪氛围 + 光影风格 + 构图要求 + 字体预留区域 + 平台尺寸
```

## 正向 Prompt 模板

```text
Create a cinematic Chinese webnovel cover for "{{小说名}}".

Genre: {{题材类型}}
Main character: {{主角设定}}
Scene: {{核心场景}}
Key visual symbol: {{视觉符号}}
Mood: {{情绪氛围}}
Lighting: dramatic lighting, high contrast, cinematic shadows
Composition: vertical book cover, strong central focus, clean title area at the top
Style: commercial Chinese webnovel cover, detailed, atmospheric, high quality
Color palette: {{主色调}}
Aspect ratio: 2:3
```

## 负面 Prompt 模板

```text
low quality, blurry, low resolution, bad anatomy, extra fingers, distorted hands,
duplicated face, wrong facial structure, messy text, unreadable text, watermark,
logo, cropped head, overexposed, flat lighting, childish style, random objects
```

## 可替换变量

| 变量 | 说明 | 示例 |
| --- | --- | --- |
| `{{小说名}}` | 小说标题 | 入殓听声 |
| `{{题材类型}}` | 小说类型 | 悬疑灵异 / 古风权谋 / 都市逆袭 |
| `{{主角设定}}` | 主角外观与身份 | young funeral makeup artist in black coat |
| `{{核心场景}}` | 封面场景 | dim funeral home, old wooden door, rainy night |
| `{{视觉符号}}` | 记忆点元素 | white candle, coffin, old radio, red thread |
| `{{情绪氛围}}` | 情绪关键词 | mysterious, tense, lonely, supernatural |
| `{{主色调}}` | 色彩倾向 | dark blue and cold gray with a small red accent |

## 示例：《入殓听声》

```text
Create a cinematic Chinese webnovel cover for "入殓听声".

Genre: supernatural suspense, Chinese mystery
Main character: a young funeral makeup artist wearing a dark coat, calm but haunted expression
Scene: a dim funeral home at midnight, old wooden table, white candles, a half-open coffin in the background
Key visual symbol: an old radio emitting faint red sound waves, thin red thread crossing the scene
Mood: mysterious, tense, lonely, supernatural, cinematic
Lighting: dramatic low-key lighting, cold blue shadows, candlelight highlights
Composition: vertical book cover, strong central focus, clean empty area at the top for Chinese title typography
Style: commercial Chinese webnovel cover, highly detailed, atmospheric, realistic illustration
Color palette: dark blue, cold gray, candle yellow, subtle red accent
Aspect ratio: 2:3
```

## 适合 Agent 处理的任务

- 根据小说简介抽取题材、角色、场景和视觉符号。
- 自动生成 5-10 个封面方向。
- 为每个方向生成正向 Prompt 和负面 Prompt。
- 统一标题预留区域、人物位置、色调和风格。
- 根据生成结果反馈继续优化版本。
