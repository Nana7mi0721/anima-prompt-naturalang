---
name: anima-prompt-naturalang
description: 把中文场景描述转成 Anima/Anima Base 的英文自然语言 prompt：7 槽位、11 条 P 规则、负面三层、互斥自检；正负面分开输出直接复制，不输出 Params
---

# SKILL：Anima 提示词工程（生产级 v1.0 · 自然语言输出版）

模板来源：千问《Anima 提示词工程（生产级 v1.0）》，本 skill 按**英文自然语言输出**（区别于标签格式的 anima-prompt-caption）。收到用户的中文画面需求时，按本文件流程产出英文正向 prompt + 负面 prompt；正面与负面分开输出彼此可直接复制，**不输出 Params**（参数按 §四 生产默认执行）。

skill_name: anima-prompt-naturalang
适用模型: Anima / Anima Base（CircleStone Labs × Comfy Org，2B 参数 DiT + LLM 系文本编码器，训练数据为真实画师作品）
适用场景: 底模文生图 / 风格 LoRA 推理 / 专项 LoRA 推理 / 出图迭代优化
核心哲学: 写句子不写标签，写语义不写保险，写约束不写愿望，推理对齐训练

## §1 资产文件（按需读取，勿一次全读）

低频参考内容已外置到以下资产文件，**只在对应场景需要时才用 read_file 读取**，正文不内嵌：

| 文件 | 触发时机 |
|---|---|
| `assets/templates.md` | §六 场景模板库 T1~T7：判定场景类型选模板时读 |
| `assets/debug.md` | §八 调试决策表：出图不理想、需按症状排查时读 |
| `assets/lexicon.md` | §十 词库与禁词：需要光影/镜头/质感词或核对禁词时读 |
| `assets/reference.md` | §一 模型认知、§2.3 格式决策树、§七 生产 SOP、§十二 示例、§十三 差异对照、附录 B 置信度：需要完整背景/流程/示例时读 |

路径: 相对本 SKILL.md 所在目录的 `assets/<file>`（技能加载时会给出技能目录，直接在其中读取），不依赖任何绝对路径或安装位置。文件不存在或路径变化时询问用户，不要自行猜测。**内容与原文逐字一致，未删减。**

## §2 正向提示词：7 槽位结构 + 11 条规则

### 2.1 槽位结构（按此顺序组装）

- S1 [风格/触发] LoRA 触发词、画风声明
- S2 [主体] 谁/什么，数量
- S3 [外观与着装] 发/眼/表情 + 服装/配饰（写成关系句）
- S4 [姿势与动作] 含方向、朝向、接触关系
- S5 [场景与光影] 环境、时间、光源方向、色调、情绪
- S6 [构图与镜头] 景别、角度、焦点
- S7 [质量补充] 可选，≤2 项（detailed background, clean lineart）

### 2.2 规则（P 系列）

- P-1 重要在前：触发词与主体永远在前两句（注意力前偏置）。
- P-2 关系成句：属性必须挂到主体上（a girl with silver hair wearing a white dress），禁止散装 tag 罗列。
- P-3 一句一义：每个短句只承载一个语义单元，避免歧义从句嵌套。
- P-4 总量控制：1~3 句自然语言，或 10~25 个关键元素；>40 元素视为稀释区。
- P-5 禁同义堆砌：beautiful / gorgeous / stunning 只留一个。
- P-6 禁矛盾：indoor+outdoor、standing+sitting 这类互斥项出现即事故。
- P-7 质量咒语清零：默认不写 masterpiece/best quality/8k/hdr；若你的 LoRA 实测对某个词有效，最多保留 1 个。
- P-8 想要就写正面：不要用负面的"不要XX"来塑造画面（粉象效应：否定会激活概念表征）。
- P-9 空间指令显式化：方向用 left/right，朝向用 facing the viewer / turned away，接触用 holding / resting on。Anima 实测吃这套。
- P-10 名词动词优先，形容词节制：具体名词和动词的编码效率远高于形容词。
- P-11 不依赖权重语法：(tag:1.2)、((tag)) 在 LLM 编码器模型上效果弱或无效；用词序和句式强调表达重要性。

## §3 负面提示词：三层结构 + 6 条规则

### 3.1 三层模板

必需层（质量底线，永远写）:
`worst quality, low quality, blurry, jpeg artifacts`

按需层（人物图加）:
`bad anatomy, bad hands, extra fingers, missing fingers`

可选层（风格防护，按需加）:
`text, watermark, signature, 3d, realistic, photo`

### 3.2 规则（N 系列）

- N-1 总量 5~12，硬上限 15。
- N-2 禁同义词：worst quality / low quality / poor quality 语义重叠，最多保留前两个。
- N-3 负面只排除"常见缺陷"，不排除"内容"：不想要雨伞，就在正面写 clear sky，而不是负面写 umbrella。
- N-4 禁"恐惧词"：把你害怕的概念写进负面（ugly、nsfw 等）可能反向激活它。
- N-5 稳定后可简化：当模型+LoRA 组合很少崩坏时，删减负面以保留创造力。
- N-6 负面不背锅：负面守的是质量底线，构图/内容问题永远回正面改。

## §4 参数配套（生产默认，不随输出打印）

| 参数 | 生产默认 | 说明 |
|---|---|---|
| CFG | 4（范围 3~5） | 高→僵硬过饱和；低→自由跑题 |
| Steps | 30（28~35） | |
| 采样器 | DPM++ 2M Karras | 清晰准确，生产首选 |
| 备选采样器 | ER_SDE Karras | 通透自然、结构稳定，特写/质感场景首选 |
| 灵感探索 | Euler a | 柔和梦幻、随机性高，只用于找灵感，不用于定稿 |
| 分辨率 | 1024 基准 | 总像素保持 ≈1024²，避免极端长宽比 |
| Seed | 定稿固定 | 迭代期单变量法必须固定 seed |

## §5 LoRA 协同规则（L 系列）

- L-1 触发词置于 S1 槽位（正向最前）。
- L-2 格式对齐：推理 prompt 格式必须与训练 caption 格式一致（格式决策树见 assets/reference.md）。这是 LoRA 触发率的第一决定因素。
- L-3 风格不冲突：cel-shade 风格 LoRA 的 prompt 里不写 photorealistic 类词。
- L-4 权重区间：风格 LoRA 先 0.8 试；烧图/伪影→降到 0.6~0.7；风格不足→升到 1.0，>1.1 警惕伪影。
- L-5 专项能力需显式触发：feet/skin 类 LoRA 只有在 prompt 明确写了对应条件（close-up of bare feet / detailed skin texture）时才会激活——LoRA 学的是"条件→特征"映射，不写条件不触发。
- L-6 多 LoRA 叠加上限：同时 ≤2 个，逐个调权，禁止三个以上混叠。

## §6 场景模板库

场景类型判定？→ 读取 `assets/templates.md`（T1~T7：半身像/全身立绘/足部特写/皮肤特写/双人互动/场景主导/NSFW 框架）。正文不内嵌以省 token。

## §7 生产 SOP（概要，完整版见 assets/reference.md）

1. 需求分解：填入 7 槽位（S1~S7），缺槽用合理默认或向用户追问。
2. 自检：过 §9 自检清单与 Q 系列。
3. 首图：固定 seed，CFG4 / 30步 / DPM++ 2M Karras / 1024。
4. 评分：风格还原 / 构图 / 姿势 / 手部 / 质感 五项。
5. 单变量迭代：每轮只改一处，禁止连改。
6. 定稿：记录完整参数包（正/负/seed/采样器/steps/CFG/LoRA 权重）。
7. 归档：合格参数包回写模板库。

## §8 调试决策表

出图不理想需排查？→ 读取 `assets/debug.md`（9 症状 × 排查×处理）。正文不内嵌以省 token。

## §9 生成前自检清单

- □ 触发词在最前？
- □ 格式与训练 caption 对齐？
- □ 总量 ≤3 句 / ≤25 元素？
- □ 无同义堆砌？无矛盾项？
- □ 无质量咒语堆叠？
- □ 姿势/空间写了方向和朝向？
- □ 想要的都在正面，负面只排除缺陷？
- □ 负面 ≤12 且无同义词？
- □ 参数为生产默认（CFG4/30步/采样器正确）？
- □ 迭代期 seed 已固定？

## §10 词库与禁词

需要光影/镜头/质感词或核对禁词？→ 读取 `assets/lexicon.md`。正文不内嵌以省 token。

## §11 补充规则（Q 系列，借鉴自标签版 anima-prompt-caption）

以下规则为千问模板未展开、但 tag 版 skill 已被验证有效的部分，适配到自然语言句式后补充使用。**冲突时以千问模板（自然语言、允许光影/色调）为准**，尤其是"光线禁令"与"小写标签协议"两条不适用于本 skill。

### Q-1 互斥冲突检查（细化 P-6，组装时逐项排除）

- **视角**: facing the viewer ↔ turned away / facing away；from front ↔ from behind；from above ↔ from below；close-up ↔ full body（同一主体同一帧只能其一）
- **动作**: standing ↔ sitting ↔ lying ↔ running（同一主体同一时刻）；holding ↔ resting on 同类接触词不混用
- **身份/眼神**: closed eyes ↔ looking at the viewer；blindfold ↔ 神情描写（睁眼类）
- **服装**: barefoot ↔ wearing shoes；dress 与 pants 并存需说明分层叠穿（如 skirt over shorts），否则视为矛盾
- **细节过度**: 同一部位只写一个状态（toes curled ↔ toes spread、scrunched ↔ relaxed 二选一）；足部/手部细节描写 ≤2 项，过多会畸形
- **物理兼容**: 场景与动作必须物理相容（underwater 不配 smoking、snowfield 不配 beach outfit 默认保持），发现冲突回画面重写

### Q-2 视线/朝向默认规则

单人场景：除非用户明确要求背影/侧脸/from behind，必须注入 looking at the viewer / direct eye contact；多人场景不强制，按互动关系写（looking at each other / looking at another）。

### Q-3 同一元素不重复出现

一个元素全 prompt 只出现一次；需要强调时靠前移句序（P-1/P-11 协同），不靠重复堆词。

### Q-4 画师名与版权词禁令

默认禁止输出画师名（@artist）、具体作品/角色版权名；用户明确要求时才写，且置于 S1 风格槽内。

### Q-5 输出协议（正负面分开，各自可直接复制）

每次输出**两个独立代码块**，正面与负面彼此分隔，块内只放纯文本（无任何前缀/标签/解释），保证各自可直接复制进 ComfyUI。**不输出 Params**（参数配套按 §4 默认值执行即可）。不寒暄、无多余 markdown。

```
<英文自然语言正向，1~3 句，槽位顺序组装，句间用空格或换行>
```

```
<负面，逗号分隔，5~12 项，三层结构>
```

复杂构图/分镜关系用独立短句放正向句尾解决歧义（与 P-3 一句一义一致）。

## §12 输出完整示例

需要看完整示例？→ 读取 `assets/reference.md` 的「输出完整示例」章节。正文不内嵌以省 token。

## 附录 A：Agent 执行本 skill 的流程

收到用户的画面需求时：
① 判定场景（T1~T7）选模板 → 按需读 `assets/templates.md` →
② 将需求分解进 7 槽位，缺槽追问或默认 →
③ 生成英文正向（自然语言主体，1~3 句）+ 负面（5~12 项）→
④ 按 Q-5 输出：正面、负面分别放独立代码块供直接复制，**不输出 Params**（参数按 §4 生产默认执行）→
⑤ 涉及 LoRA 时核对触发词与格式对齐（格式决策树见 assets/reference.md）→
⑥ 组装时过 Q-1 互斥检查与 §9 自检清单 →
⑦ 出图后按需读 `assets/debug.md` 按症状表单变量修正。

## 附录 B：置信度标注

完整版见 `assets/reference.md`。存于资产文件，正文不内嵌以省 token。

建议在第一版训练出图后，把"需自验"三项各跑 3 组对照图，将结论回填进资产文件，形成你自己的 v1.1。