# 小红书美食图文 Prompt 模板

## 使用场景

用于生成小红书风格的美食图文封面、探店图、菜单推荐图和生活方式内容图。重点是高食欲感、真实光线、适合移动端浏览、标题区域清晰、画面干净。

## Prompt 结构

```text
美食主题 + 场景氛围 + 食物细节 + 拍摄角度 + 生活方式元素 + 色彩 + 小红书封面构图
```

## 正向 Prompt 模板

```text
Create a lifestyle food photography image for Xiaohongshu.

Topic: {{美食主题}}
Food details: {{食物细节}}
Scene: {{场景}}
Camera angle: {{拍摄角度}}
Mood: cozy, appetizing, clean, social-media friendly
Style: realistic food photography, natural light, high detail, warm texture
Composition: mobile vertical cover, clear subject, clean space for Chinese title overlay
Color palette: {{色彩}}
Aspect ratio: 3:4
```

## 负面 Prompt 模板

```text
low quality, blurry, over-saturated, dirty table, messy background, deformed food,
plastic texture, fake food, bad lighting, watermark, logo, random text,
human hands with bad anatomy, extra fingers, duplicated objects
```

## 可替换变量

| 变量 | 说明 | 示例 |
| --- | --- | --- |
| `{{美食主题}}` | 内容主题 | 港式茶餐厅早餐 |
| `{{食物细节}}` | 食物元素 | pineapple bun, milk tea, scrambled eggs, macaroni soup |
| `{{场景}}` | 拍摄环境 | small Hong Kong style cafe table |
| `{{拍摄角度}}` | 角度 | top-down flat lay / 45-degree close-up |
| `{{色彩}}` | 色彩 | warm yellow, cream white, tea brown |

## 示例：港式茶餐厅

```text
Create a lifestyle food photography image for Xiaohongshu.

Topic: Hong Kong style cha chaan teng breakfast
Food details: pineapple bun with butter, silky milk tea, scrambled eggs, macaroni soup, small ceramic plate
Scene: cozy Hong Kong cafe table, retro menu, warm morning light
Camera angle: 45-degree close-up, slightly overhead
Mood: cozy, nostalgic, appetizing, clean, social-media friendly
Style: realistic food photography, natural light, high detail, warm texture
Composition: mobile vertical cover, clear subject in the center, clean space at the top for Chinese title overlay
Color palette: warm yellow, cream white, tea brown, soft red accent
Aspect ratio: 3:4
```

## 示例：普洱茶

```text
Create a calm lifestyle photography image for Xiaohongshu.

Topic: Pu'er tea tasting
Food details: dark amber tea in a small ceramic cup, tea cake, loose tea leaves, wooden tea tray
Scene: quiet tea table near a window, natural afternoon light
Camera angle: top-down flat lay with elegant arrangement
Mood: calm, warm, traditional, premium, relaxing
Style: realistic lifestyle photography, soft natural light, detailed texture
Composition: mobile vertical cover, clean space for Chinese title overlay
Color palette: tea brown, warm wood, porcelain white, muted green
Aspect ratio: 3:4
```

## 示例：汤圆

```text
Create a cozy Chinese dessert photography image for Xiaohongshu.

Topic: sweet glutinous rice balls for Lantern Festival
Food details: white tangyuan in a warm ceramic bowl, sesame filling, steam, small spoon
Scene: clean home table with subtle festive red decoration
Camera angle: close-up, 45-degree angle
Mood: warm, festive, soft, appetizing
Style: realistic food photography, natural light, high detail
Composition: mobile vertical cover, clean top area for Chinese title
Color palette: porcelain white, warm red, soft beige
Aspect ratio: 3:4
```

## 适合 Agent 处理的任务

- 根据美食主题自动生成图文选题和封面 Prompt。
- 统一小红书封面构图和标题留白。
- 生成不同风格版本：探店风、菜单风、生活方式风、节日风。
- 根据平台笔记标题反推画面元素。
- 批量生成图片描述和发布文案。
