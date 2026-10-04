# anima-prompt-naturalang

Anima / Anima Base 文生图提示词 skill（自然语言版）：把中文场景描述转成英文自然语言 prompt（区别于标签格式的 [anima-prompt-caption](https://github.com/Nana7mi0721/anima-prompt-caption) 与混合格式的 [anima-prompt-mixed](https://github.com/Nana7mi0721/anima-prompt-mixed)）。

写句子不写标签，写语义不写保险，写约束不写愿望。

## 结构

```
anima-prompt-naturalang/
└── SKILL.md    # 全部规则都在这一个文件里
```

单文件、自包含、无外部资产，复制到哪都能用。

SKILL.md 覆盖：

- **正向 7 槽位** S1 风格/触发 → S7 质量补充，配 11 条 P 规则（重要在前、关系成句、一句一义、禁质量咒语、禁权重语法……）
- **负面三层**（必需层 / 按需层 / 可选层）+ N 规则（总量 5~12 项、禁恐惧词、不排除内容）
- **Q 系列**互斥表与输出协议（Q-1 互斥、Q-2 视线默认、Q-3 不重复、Q-5 正负面各一个代码块）
- 参数默认（不随输出打印）、LoRA 协同、三类易错场景（双人互动 / 场景主导 / NSFW）、输出前自检清单、词库、一个完整示例

## 安装

适用于任何采用「skills 目录 + SKILL.md」约定的 agent（DeepSeek Harness、Claude Code 及同类）。把整个 `anima-prompt-naturalang/` 目录复制进你所用 agent 的技能目录即可：

```sh
# 通用：各自的 skills 目录，例如 ~/.claude/skills/
git clone https://github.com/Nana7mi0721/anima-prompt-naturalang.git ~/.claude/skills/anima-prompt-naturalang
```

DeepSeek Harness (dsh) 里本 skill 挂在「Anima提示词生成」预设的专属技能根下（`$DSH_HOME/skills-anima-prompt/`，由该预设的 `skill-filesystem.customSkillDirs` 注册），因此只在该预设中可见：

```sh
git clone https://github.com/Nana7mi0721/anima-prompt-naturalang.git "$DSH_HOME/skills-anima-prompt/anima-prompt-naturalang"
```

安装后新开会话生效：技能目录按会话加载，向 agent 描述中文画面需求时自动匹配本 skill。

## 使用

在对话里直接给出中文画面需求。agent 输出两个独立代码块——英文自然语言正向（1~3 句，槽位顺序组装）与负面（5~12 项，三层结构），各自可直接复制进 WebUI；参数按生产默认（CFG 4 / 30 步 / DPM++ 2M Karras / 1024 基准）执行，不随输出打印。

涉及 LoRA 时，skill 会核对触发词置顶与训练 caption 格式对齐。
