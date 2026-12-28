# 反向提示词 · Negative Prompts

对应原第 5 节。覆盖写实、3D、厚重笔触、过度对比、荧光色、油亮皮肤、模糊，以及任何五官相关词。中文、英文版本取其一，与正向提示词同语言配对使用。

## 中文反向提示词

### 画风偏离

写实，照片，真人，3D渲染，CG，厚涂，油画，水彩晕染，厚笔触，锋利硬阴影，过度对比，戏剧化灯光，荧光色，高饱和，脏灰，油亮皮肤，塑料反光，过度细节，杂乱排线，草稿线，粗黑描边，模糊，噪点，低分辨率，压缩痕迹。

### 五官与遮脸

五官，眼睛，眼球，瞳孔，眼白，眼线，睫毛，双眼皮，闭眼线，眉毛，眉骨，鼻子，鼻孔，鼻梁线，鼻影，嘴唇，嘴巴，牙齿，舌头，口腔，腮红，红晕，面部表情，微笑，皱眉，五官阴影，发丝阴影形成眼窝；
面具，眼罩，绷带遮脸，面纱遮脸，口罩。

### 结构崩坏

脸部纯白色块，脸部被抹平，被擦除的脸，缺少脸型，缺少下颌线，没有下巴，无头；
畸形，扭曲，多余肢体，多余手指，错误手部，多人物，重复面部。

### 画面杂质

文字，水印，logo，签名，边框，复杂背景，多余道具。

## 英文反向提示词

### Style Drift

photorealistic, photo, realistic, 3D render, CGI, heavy impasto, oil painting, watercolor wash, thick brush strokes, harsh hard shadows, excessive contrast, dramatic lighting, neon colors, oversaturated, muddy colors, glossy skin, oily skin, plastic highlight, over-detailed, messy hatching, sketch lines, thick black outlines, blurry, noise, low resolution, jpeg artifacts.

### Facial Features and Face Coverings

facial features, eyes, eyeballs, pupils, eye whites, eyeliner, eyelashes, double eyelid, closed eye line, eyebrows, brow ridge, nose, nostrils, nose bridge line, nose shadow, lips, mouth, teeth, tongue, blush, red cheeks, facial expression, smile, frown, shadows suggesting facial features, hair shadow forming eye sockets;
mask, blindfold, bandage covering face, veil covering face, face mask.

### Broken Structure

flat white blank face, erased face, missing face shape, missing jawline, no chin, headless;
deformed, distorted, extra limbs, extra fingers, bad hands, multiple people, duplicate faces.

### Image Clutter

text, watermark, logo, signature, frame, complex background, extra props.

## 使用要点

- 无脸类反向词必须包含：眼睛、睫毛、眉毛、鼻子、鼻孔、鼻梁线、嘴唇、腮红、面部表情；同时加入“脸部纯白色块、缺少脸型、缺少下颌线”防止把无脸做成无结构。
- “面部表情、微笑、皱眉”会诱导五官，必须显式排除。
- 避免把“空白脸”本身写进反向词，否则模型可能改成遮脸道具或完全不画头。
- 负向词按“画风偏离 → 五官与遮脸 → 结构崩坏 → 画面杂质”排列，便于替换单项。
- 若模型仍生成五官，优先加长五官段并前置，不删加结构保护词。
