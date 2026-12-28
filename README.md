# References 索引

本目录只保存 soft-anime-faceless-illustration 的参考文档；主文件 [../SKILL.md](../SKILL.md) 保留启动骨架与不可违背的硬约束。

| 文件 | 内容 | 何时读取 |
| --- | --- | --- |
| [style-breakdown.md](style-breakdown.md) | 原 2.1–2.6 节风格拆解 + 第 8 节「最终风格定义」 | 启动时、收到参考图或已有角色设计时 |
| [prompts.md](prompts.md) | 中文 / 英文正向提示词，按 7 段顺序组织 | 组织正向提示词时 |
| [negative-prompts.md](negative-prompts.md) | 中文 / 英文反向提示词 | 组织负向提示词时 |
| [production.md](production.md) | 原第 6 节生成流程展开的 6 步流水线细则 | 开始制作与校验前 |
| [checklist.md](checklist.md) | 原第 7 节校验清单，每项附检查方法 | 生成后、交付前 |
| [../assets/prompt-template.md](../assets/prompt-template.md) | 带占位符的正 / 反向提示词骨架 | 需要套模板或输出多版本时 |

## 读取顺序

1. [style-breakdown.md](style-breakdown.md)：先定风格锚点。
2. [prompts.md](prompts.md) 与 [negative-prompts.md](negative-prompts.md)：组织提示词。
3. [production.md](production.md)：按 6 步执行。
4. [checklist.md](checklist.md)：逐项校验后交付。

## 版本记录

v2.0.0（同构优化，对齐 dancing-notes 的结构）：

- 补齐 `license`、`metadata`、`version`。
- `description` 改为“用途 + 触发场景 + 不继承什么”。
- 新增「从需求或已有设计开始」：用户只给方向即可启动，缺项自动补齐。
- 新增「建立制作项目」：合并提示词组织与平台选择，并覆盖已有配置。
- 「制作与验证」改为 6 步流水线，加入“仅要求提示词时不生成图像”的边界。
- 新增「保持的风格逻辑」：无脸、只迁移风格、头发 / 皮肤 / 线稿要点集中为硬约束。
- 新增独立性声明。
- 风格拆解、提示词、校验清单拆到 `references/`；可复用模板放 `assets/`。
- 保留原第 8 节「最终风格定义」作为风格锚点。


## 项目结构

```text
soft-anime-faceless-illustration/
├── SKILL.md                          # 优化后的主 Skill 文件
├── assets/
│   └── prompt-template.md            # 中英双语占位符提示词骨架 + 填写示例
└── references/
    ├── README.md                     # 引用索引 + v2.0.0 版本记录
    ├── style-breakdown.md            # 原 2.1–2.6 风格拆解 + 第 8 节最终风格定义
    ├── prompts.md                    # 中文/英文正向提示词（7 段顺序 + 完整示例）
    ├── negative-prompts.md           # 中文/英文反向提示词（画风/五官/结构/杂质）
    ├── production.md                 # 6 步制作流水线（输入、操作、输出、失败处理）
    └── checklist.md                  # 校验清单，含 H1–H4 硬约束与检查方法
```

## 文件说明

| 路径 | 作用 |
|---|---|
| `SKILL.md` | 主 Skill 文件，定义触发方式、工作流、边界与核心风格逻辑 |
| `assets/prompt-template.md` | 可复用的中英双语提示词模板，含占位符与填写示例 |
| `references/README.md` | 引用文件索引与版本记录 |
| `references/style-breakdown.md` | 轮廓、无五官脸部、头发、皮肤、线稿、色彩与光影规则 |
| `references/prompts.md` | 正向提示词，含 7 段拼接顺序与完整示例 |
| `references/negative-prompts.md` | 反向提示词，覆盖画风、五官、结构、杂质 |
| `references/production.md` | 6 步制作流水线：输入、操作、输出、失败处理 |
| `references/checklist.md` | 风格校验清单，含 H1–H4 硬约束与检查方法 |
