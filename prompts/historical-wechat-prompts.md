# 公众号历史人物配图 Prompt 模板

## 使用场景

用于生成公众号历史人物文章的头图、配图和封面图，适合人物传记、历史故事、谋略分析、人物关系解读等内容。重点是人物气质、时代氛围、国风质感和公众号阅读场景中的识别度。

## Prompt 结构

```text
历史人物 + 朝代背景 + 人物气质 + 场景道具 + 文章主题 + 构图 + 国风质感 + 平台适配
```

## 正向 Prompt 模板

```text
Create a refined editorial illustration of {{历史人物}} for a Chinese WeChat history article.

Character: {{人物身份与气质}}
Historical context: {{时代背景}}
Scene: {{场景}}
Symbolic objects: {{道具}}
Mood: {{文章情绪}}
Style: Chinese historical editorial illustration, realistic yet artistic, elegant, dignified
Composition: horizontal article cover, clear focal character, clean negative space for headline
Lighting: soft cinematic light, subtle ink-wash atmosphere
Color palette: {{色彩}}
Aspect ratio: 16:9
```

## 负面 Prompt 模板

```text
cartoonish, anime, modern clothing, wrong dynasty costume, low quality,
blurry face, distorted face, exaggerated expression, random text, watermark,
logo, plastic skin, messy background, fantasy armor, western medieval style
```

## 可替换变量

| 变量 | 说明 | 示例 |
| --- | --- | --- |
| `{{历史人物}}` | 人物姓名 | 曾国藩 |
| `{{人物身份与气质}}` | 身份与精神气质 | late Qing statesman, calm, restrained, strategic |
| `{{时代背景}}` | 朝代或历史环境 | late Qing dynasty, turbulent political era |
| `{{场景}}` | 视觉场景 | study room with old books and memorial documents |
| `{{道具}}` | 关键象征物 | brush, scroll, official robe, map |
| `{{文章情绪}}` | 文章调性 | reflective, serious, wise |
| `{{色彩}}` | 主色调 | muted brown, ink black, warm gold |

## 示例：曾国藩

```text
Create a refined editorial illustration of Zeng Guofan for a Chinese WeChat history article.

Character: late Qing statesman, calm, restrained, strategic, wearing accurate Qing dynasty official clothing
Historical context: late Qing dynasty, turbulent political era
Scene: quiet study room with old books, memorial documents, brush and ink stone
Symbolic objects: official documents, oil lamp, folded military map
Mood: reflective, serious, wise, restrained power
Style: Chinese historical editorial illustration, realistic yet artistic, elegant, dignified
Composition: horizontal article cover, clear focal character on the left, clean negative space for headline on the right
Lighting: soft cinematic light, subtle ink-wash atmosphere
Color palette: muted brown, ink black, warm gold
Aspect ratio: 16:9
```

## 示例：左宗棠

```text
Create a powerful editorial illustration of Zuo Zongtang for a Chinese WeChat history article.

Character: late Qing military leader, determined expression, dignified posture, accurate Qing official robe
Historical context: northwest frontier campaign, late Qing dynasty
Scene: military tent with frontier map and distant desert landscape
Symbolic objects: campaign map, sword, official seal, wind-blown curtain
Mood: heroic, strategic, resolute, historical
Style: Chinese historical editorial illustration, cinematic realism, elegant brush texture
Composition: horizontal article cover, character centered, headline space in the upper area
Lighting: warm sunset light mixed with cool shadow
Color palette: sand gold, dark green, ink black
Aspect ratio: 16:9
```

## 适合 Agent 处理的任务

- 根据文章主题判断人物应呈现的气质。
- 自动区分人物所处朝代和服饰特征。
- 为不同人物建立统一公众号视觉风格。
- 批量生成同系列历史人物头图。
- 输出标题区留白和构图建议。
