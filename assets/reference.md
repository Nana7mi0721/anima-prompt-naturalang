# 参考与低频内容（按需读取）

> 资产文件，正文按需读取。来源: SKILL.md §一、§2.3、§七、§十二、§十三、附录 B。被外置内容与正文原版逐字一致。

## 模型认知（原 §一，所有规则的根）

### 1.1 架构事实
| 事实 | 对提示词的含义 |
|---|---|
| 文本编码器是 LLM（Qwen3 系），不是 CLIP | 它"读句子"，理解语法、修饰关系、空间关系 |
| 训练数据为真实画师作品，无合成数据 | 风格上限高，但对"咒语式"质量标签不感冒 |
| 无 75 token 硬截断 | 超长不会直接丢，但会注意力稀释 |
| 实测擅长空间/姿势指令（"右脚抬高、脚底正对镜头"级） | 姿势要敢写、写明确 |
| 官方定位：英文自然语言输入，摆脱 tag 堆砌依赖 | 英文 + 自然语言为默认格式 |

### 1.2 三个认知迁移（从 SD1.5/SDXL 习惯中戒掉）

- 从"标签堆叠"迁移到"关系句描述"：girl, white dress → a girl in a white dress。LLM 编码器需要知道"谁穿着什么"，而不是两个平等信号。
- 从"75 token 截断焦虑"迁移到"注意力预算意识"：写得多不会截断，但每个元素分到的注意力下降 → 少而精，重要在前。
- 从"质量咒语"迁移到"语义精确"：masterpiece, best quality, 8k, hdr 在 LLM 眼里是空洞形容词堆砌，基本无效甚至干扰。

### 1.3 能力边界
| 擅长 | 不擅长 |
|---|---|
| 自然语言细节描述、空间/朝向指令、光影氛围、画风还原 | 矛盾描述、同义词堆砌、超长元素清单、模糊形容词（"好看""大气"） |

## 格式选择决策树（原 §2.3）

在用 LoRA？
- 是 → 训练 caption 是什么格式？
  - tag 格式 → 推理用 tag/混合格式（对齐训练）
  - 自然语言格式 → 推理用自然语言
  - 混合格式 → 推理用混合
- 否（纯底模）→ 自然语言为主，个别 danbooru 精确概念可作 tag 嵌入句中

## 生产 SOP 完整版（原 §七，7 步）

1. 需求分解：把需求填入 7 槽位，缺槽用合理默认或向用户追问。
2. 清单自检：过自检清单（正文 §8）与 Q 系列补充。
3. 首图：固定 seed，CFG4 / 30步 / DPM++ 2M Karras / 1024。
4. 评分：按 风格还原 / 构图 / 姿势 / 手部 / 质感 五项打分。
5. 单变量迭代：每轮只改一处（prompt 或 seed 或 CFG 或采样器），禁止连改。
6. 定稿：记录完整参数包（正/负/seed/采样器/steps/CFG/LoRA 权重）。
7. 归档：合格参数包回写模板库，沉淀为团队资产。

## 输出完整示例（原 §十二）

用户:"一个银发红瞳的女孩,穿白色吊带裙,手里拿着小花束,坐在窗边,午后阳光从左边照进来,半身像,温柔微笑看向镜头,清新治愈的氛围"

输出（正面与负面分开，各自可直接复制；不输出 Params）:

正面提示词：
```
gzcstyle, A silver-haired girl with red eyes, gentle smile, looking at the viewer. Wearing a white sundress with thin straps, holding a small bouquet of flowers in her hands. Sitting by the window, soft afternoon light from the left, warm and cozy tone. Bust shot, shallow depth of field. Clean lineart, detailed eyes.
```

负面提示词：
```
worst quality, low quality, blurry, bad anatomy, bad hands, text, watermark
```

(检查: S1 触发词在前 ✓ 关系句 ✓ 视线默认注入 ✓ 无质量咒语 ✓ 负面 7 项含必需层 ✓ 光影写在 S5 ✓ 无 Params 输出 ✓)

## 与标签格式 skill（anima-prompt-caption）的差异对照（原 §十三）

| 维度 | anima-prompt-naturalang（本 skill） | anima-prompt-caption（标签版） |
|---|---|---|
| 输出格式 | 英文自然语言句子（默认） | danbooru 小写 tag 列表，`,` 分隔 |
| 光影/色调 | 允许并鼓励（S5 槽位） | 禁止（其 lora 已内置） |
| 权重语法 | 禁止，靠句序 | 禁止，靠字段顺序 |
| 质量词 | 默认清零，最多 1 个实测有效词 | 禁止 |
| 负面 | 三层结构 5~12 项 | — |
| 适用对象 | Anima / Anima Base 底模、自然语言 caption 的 LoRA | Anima3 及其 tag 训练 LoRA |
| 共用规则 | 槽位顺序、互斥检查、视线默认、物理兼容、单变量迭代 | 同左 |

## 置信度标注（原附录 B）

- 高置信（官方/多处实测）：自然语言支持、2B DiT、1024 基准、CFG≈4、steps≈30、三采样器特性、空间指令强项。
- 中置信（原理推导+社区经验）：槽位顺序、注意力稀释阈值、负面分层、质量咒语无效。
- 需自验：中文 prompt 稳定度（编码器双语但训练 caption 以英文为主，默认英文）、权重语法实际效果、你的 LoRA 对个别质量词的响应。

建议在第一版训练出图后，把"需自验"三项各跑 3 组对照图，将结论回填进本文档，形成你自己的 v1.1。