# 场景模板库（T1~T7）

> 资产文件，正文按需读取。来源: SKILL.md §六 场景模板库

### T1 人物半身像
正: gzcstyle, A silver-haired girl with red eyes, gentle smile, looking at viewer. White sundress with thin straps, small hair ribbon. Soft window light from the left, warm tone. Bust shot, shallow depth of field. Clean lineart, detailed eyes.
负: worst quality, low quality, blurry, bad anatomy, bad hands, text, watermark
参数: CFG4 / 30步 / DPM++ 2M Karras / 1024×1024

### T2 全身立绘（游戏立绘向）
正: gzcstyle, Full body character illustration of a girl standing with one hand on her hip, the other hand holding a paper bag. Long black hair, yellow eyes, slight smirk. School uniform with red necktie. Plain light background, even soft lighting, clean lineart, vibrant colors.
负: worst quality, low quality, blurry, bad anatomy, bad hands, extra fingers, cropped, text, watermark

### T3 足部特写（专项 LoRA 触发）
正: gzcstyle, Close-up of bare feet, soles facing the viewer, toes slightly curled, sitting on a bed sheet. Detailed skin texture, soft shading, warm indoor light.
负: worst quality, low quality, blurry, bad anatomy, bad feet, extra toes, text, watermark
采样器改: ER_SDE Karras

### T4 皮肤质感特写
正: gzcstyle, Close-up of shoulder and collarbone, detailed skin texture, subtle gradient shading, soft rim light from behind, gentle atmosphere.
负: worst quality, low quality, blurry, jpeg artifacts, text, watermark
采样器改: ER_SDE Karras

### T5 双人互动
要点: 先写清"A 在左，B 在右"的空间锚点，再分别写各自动作，最后写互动关系（A holding B's hand）。禁止只写"two girls"后堆动作。

### T6 场景主导（人物小）
要点: S5 场景槽位提到 S2 之后优先描述，人物用 a small figure of ... 降级，否则模型会把人物画大。

### T7 NSFW（结构框架，不含露骨内容）
规则:
- 解剖与姿势词汇必须与训练 caption 用词完全一致（LoRA 只认训练时见过的词）；
- 姿势、构图、景别显式写明，不用俚语/委婉语（LLM 对俚语映射不稳定）；
- 负面层只保留质量层，不写内容类排除词；
- 该场景随机性大，生产时用"固定 prompt + 扫 seed（4~8 个）"挑图，而非改词。