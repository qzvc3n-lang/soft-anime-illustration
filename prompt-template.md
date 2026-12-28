# Prompt Template · 清透柔和无脸日系人物插画

一份带占位符的提示词骨架，随 Skill 一起分发。复制后替换全部 `{{...}}`，不要留下未替换的占位符。

## 占位符

| 占位符 | 含义 | 示例 |
| --- | --- | --- |
| `{{hair}}` | 发型 | 及肩直发、低双马尾、短碎发 |
| `{{hair_color}}` | 发色 | 银灰、灰棕、雾蓝 |
| `{{identity}}` | 身份 | 女高中生、原创角色、旅行者 |
| `{{age}}` | 年龄 | 16 岁、青年 |
| `{{skin}}` | 肤色 | 白皙、自然偏白 |
| `{{outfit}}` | 服装 | 白衬衫与雾蓝背带裙 |
| `{{pose}}` | 姿势 | 站立、双手交叠在身前 |
| `{{view}}` | 视角 | 正面、3/4 侧、微俯 |
| `{{background}}` | 背景 | 米白纯色、淡蓝渐变、几片花瓣 |
| `{{usage}}` | 用途与画幅 | 半身立绘，竖版 3:4；头像，1:1 |

## 中文骨架

```text
【整体风格】日系二次元人物插画，清透柔和的画风，干净纤细的线稿，平涂色块结合柔和渐变，低饱和清透配色，安静、轻盈、克制的氛围。
【画面与线稿】干净细的线稿，外轮廓略粗于内部结构线，线条颜色为深紫灰、蓝灰或灰棕而非纯黑，只保留必要结构线，无多余排线。
【上色与光影】平涂色块打底，柔和渐变塑造体积，阴影低饱和、边缘干净、面积克制，高光小而克制，明暗过渡柔和，无厚重笔触。
【头发】发型：{{hair}}；发色：{{hair_color}}；头发处理成清晰的大块面与少量自然发束，发束走向明确，高光顺发束走向分布，发尾干净利落。
【皮肤】肤色：{{skin}}；皮肤浅色、柔和、干净，阴影用低饱和的暖灰或冷灰，高光克制，不油亮。
【无脸规则】无脸人物，脸部保留完整头部结构：脸型、额头、脸颊、下颌线与下巴清晰可见；面部完全留白，不绘任何五官，不画眼睛、睫毛、眉毛、鼻子、鼻孔、鼻梁线、嘴唇、嘴巴、腮红，无面部表情，无任何暗示五官的阴影或发丝形状。
【角色设计】身份：{{identity}}；年龄：{{age}}；服装：{{outfit}}；姿势：{{pose}}；视角：{{view}}；背景：{{background}}；画面用途：{{usage}}。
【反向】写实，3D渲染，厚涂，厚重笔触，过度对比，荧光色，高饱和，油亮皮肤，塑料反光，模糊，五官，眼睛，睫毛，眉毛，鼻子，鼻孔，鼻梁线，嘴唇，腮红，面部表情，脸部纯白色块，缺少下颌线，面具，眼罩，文字，水印。
```

## English skeleton

```text
[Overall Style] Japanese anime style character illustration, soft and airy aesthetic, clean thin lineart, flat cel shading with gentle gradients, low-saturation pastel palette, quiet, light and restrained atmosphere.
[Lineart] Clean fine lineart, outer contour slightly thicker than inner structural lines, line color in dark violet-grey, blue-grey or grey-brown instead of pure black, only essential structural lines, no hatching.
[Coloring & Lighting] Flat base colors with soft gradient shading, translucent low-saturation shadows, restrained highlights, gentle tonal transitions, no heavy brush strokes.
[Hair] Hair: {{hair}}; hair color: {{hair_color}}; clear large hair shapes with a few natural locks, distinct flow from root to tip, highlights following the lock direction, clean ends.
[Skin] Skin tone: {{skin}}; fair, soft and clean skin, low-saturation warm grey or cool grey shadows, restrained highlights, not glossy.
[Faceless Rule] Faceless character, complete head structure preserved: face shape, forehead, cheeks, jawline and chin clearly defined; completely blank face with no facial features, no eyes, no eyelashes, no eyebrows, no nose, no nostrils, no nose bridge, no lips, no mouth, no blush, no facial expression, no shadows or hair shapes suggesting facial features.
[Character Design] Identity: {{identity}}; age: {{age}}; outfit: {{outfit}}; pose: {{pose}}; view: {{view}}; background: {{background}}; usage: {{usage}}.
[Negative] photorealistic, 3D render, heavy impasto, thick brush strokes, excessive contrast, neon colors, oversaturated, glossy skin, plastic highlight, blurry, facial features, eyes, eyelashes, eyebrows, nose, nostrils, nose bridge, lips, blush, facial expression, flat white blank face, missing jawline, mask, blindfold, text, watermark.
```

## 最简可用版（中文）

```text
日系二次元人物插画，清透柔和，干净细线稿，平涂加柔和渐变，低饱和配色。发型：{{hair}}；发色：{{hair_color}}；服装：{{outfit}}；姿势：{{pose}}；视角：{{view}}；背景：{{background}}。无脸人物，脸部保留脸型、额头、脸颊、下颌线与下巴，面部完全留白，不绘眼睛、睫毛、眉毛、鼻子、嘴唇、腮红，无任何五官与表情。仅迁移画风，不复刻参考图服饰与动作。{{usage}}。
```

## 填写示例

```text
【整体风格】日系二次元人物插画，清透柔和的画风，干净纤细的线稿，平涂色块结合柔和渐变，低饱和清透配色，安静、轻盈、克制的氛围。
【画面与线稿】干净细的线稿，外轮廓略粗于内部结构线，线条颜色为深紫灰而非纯黑，只保留必要结构线。
【上色与光影】平涂色块打底，柔和渐变塑造体积，阴影低饱和、面积克制，高光小而克制，明暗过渡柔和。
【头发】发型：低双马尾；发色：银灰；头发处理成清晰的大块面与少量自然发束，高光顺发束走向分布，发尾干净利落。
【皮肤】肤色：白皙；皮肤浅色、柔和、干净，阴影用低饱和的暖灰，高光克制。
【无脸规则】无脸人物，脸部保留完整头部结构：脸型、额头、脸颊、下颌线与下巴清晰可见；面部完全留白，不绘任何五官，不画眼睛、睫毛、眉毛、鼻子、鼻孔、鼻梁线、嘴唇、嘴巴、腮红，无面部表情，无任何暗示五官的阴影或发丝形状。
【角色设计】身份：女高中生；年龄：16 岁；服装：白衬衫与雾蓝色背带裙；姿势：站在窗边，双手交叠在身前；视角：3/4 侧面；背景：米白色墙面与柔和窗光；画面用途：半身立绘，竖版 3:4。
【反向】写实，3D渲染，厚涂，厚重笔触，过度对比，荧光色，高饱和，油亮皮肤，塑料反光，模糊，五官，眼睛，睫毛，眉毛，鼻子，鼻孔，鼻梁线，嘴唇，腮红，面部表情，脸部纯白色块，缺少下颌线，面具，眼罩，文字，水印。
```

## 使用提醒

- 先替换所有占位符，再检查“无脸规则”段是否完整保留。
- 用户原始设定里含表情、眼神、五官词时，按 `references/production.md` 第 2 步改写。
- 多版本只需改【角色设计】段，风格段、无脸规则段与反向词保持不变。
