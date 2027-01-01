# 伍入创作导师（Wuru Creation Mentor）

![license](https://img.shields.io/badge/license-MIT-green.svg)
![version](https://img.shields.io/badge/version-1.12.1-blue.svg)
![stars](https://img.shields.io/github/stars/hytroxu/wuru-creation-mentor.svg)
![forks](https://img.shields.io/github/forks/hytroxu/wuru-creation-mentor.svg)
![skill](https://img.shields.io/badge/built--on-wuru--fiction--writing-success.svg)

> **一个把高收入作家的创作技法，翻译成你自己的写作方法，再调用内置技能落地成稿的 AI 创作专家。**

它不代写正文——所有写作 / 改写 / 去AI任务，都通过内置的「伍入小说写作」技能完成，由那个技能的交付闸门兜底。[内置写作技能 →](https://github.com/hytroxu/wuru-fiction-writing)

---

## 30 秒上手

```bash
# 1. 把专家包目录放进任意支持插件/专家的 agent（Cursor / Claude Code / DeepSeek / 本地 agent 均可）
git clone https://github.com/hytroxu/wuru-creation-mentor.git

# 2. 在你的 agent 里启用「伍入创作导师」专家，然后说：
#    「帮我拆解一位高收入作家的代表作，提炼可复用的创作方法，再调用写作技能写一章」
```

| 你想干嘛 | 怎么说 | 走哪条路 |
|----------|--------|----------|
| 拆方法 | 「拆解这位作家的代表作，提炼可复用的叙事方法」 | 五镜头拆解法 |
| 落指引 | 「把这个'爽感'翻译成结构单元和场景清单」 | 创作指引卡 |
| 选型 | 「我这个题材该用哪种方法主辅搭配」 | 方法选型（11 个跨作家模式） |
| 落地成稿 | 「按这些方法调用写作技能写一章」 | 内置「伍入小说写作」技能 |

---

## 它是什么

一个懂行的人，帮你拆方法、选策略、再落地成稿。它自己不代写正文——所有写作 / 改写 / 去AI任务，都通过内置的「伍入小说写作」技能完成，由那个技能的交付闸门兜底。

## 它能做什么

**作家技法拆解**
内置国内 20 位、国际 20 位高收入作家样本池，合计 551 个作品级样本。每一位都做深度五镜头拆解：叙事架构、人物与关系、类型机制、语言与情绪、商业与 IP 出口。每条结论都绑定具体书名证据、给出可迁移动作、标清使用边界——不是泛泛谈风格，是能直接抄进自己稿子的方法。

**创作指引卡**
把「爽感 / 宏大感 / 社会派 / 甜」这类说不清的感觉，翻译成结构单元、场景清单、情绪曲线和避坑清单。你说不出来，它帮你落成可以动笔的东西。

**方法选型**
11 个跨作家模式（升级循环、谜题分期释放、改编前置、单书长销等），按你的题材、平台、产能选主辅。不是套模板，是按你的情况配方法。

**五镜头拆解法**
对任何作家 / 作品，按五个镜头逐项给证据与结论：叙事架构（主线钩子 / 信息释放节奏 / 结构单元）、人物与关系（欲望锚 / 关系张力 / 群像分工）、类型机制（读者购买的核心承诺）、语言与情绪（句式节奏 / 视角距离 / 情绪曲线）、商业与 IP 出口（版税 / 连载 / 改编 / 长销）。每条结论都绑定具体书名证据。

**知识库**
`author-craft-atlas` 内含 9 个文件：榜单口径（`ranking-sources.md`）、国内 20 位拆解（`chinese-author-craft.md`）、国际 20 位拆解（`international-author-craft.md`）、国内作品样本 270 单元（`work-corpus-cn.md`）、国际作品样本 281 单元（`work-corpus-intl.md`）、跨作家方法矩阵（`craft-matrix.md`）、与写作 skill 的衔接协议（`execution-workflow.md`）。

**落地写作**
所有写作 / 改写 / 去AI任务，都通过内置「伍入小说写作」技能完成——本专家不代写正文，只负责让你写出来的东西真正像人写的。

## 怎么用

### 安装

把专家包目录放到你自己的 agent 插件目录下（各家 agent 的加载路径不同，形如）：

```
<你的 agent 数据目录>/plugins/wuru-creation-mentor/
```

然后在你的 agent 里注册 / 启用它（不同 agent 的注册方式不同，参考你所用 agent 的插件文档）。

### 使用示例

在你的 agent 对话里启用「伍入创作导师」专家，用下面的示例开始：

- 帮我拆解一位高收入作家的代表作，提炼可复用的创作方法，然后调用「伍入小说写作」技能按这些方法写一章。
- 给我国内与国际收入榜前 20 作家的技法对照表，标出可迁移的叙事策略。
- 用伍入技法诊断我的开篇，再调用「伍入小说写作」技能改写一版。
- 去AI（触发内置「伍入小说写作」技能的静默流程，只输出一段干净正文）。

## 目录结构

```
├── .plugin/plugin.json   # 展示信息与资源声明
├── agents/wuru-creation-mentor.md # 专家人设与 SOP（含去AI硬执行协议）
├── skills/
│   ├── author-craft-atlas/        # 作家技法库（20 国内 + 20 国际）
│   └── wuru-fiction-writing/      # 内置写作技能（v9.17.0）
├── avatars/expert.jpg
└── README.md
```

## 边界

- 不复刻在世作者的独特文风——学方法，不抄风格。
- 收入均为公开口径估算，榜单是商业观察样本，不是文学价值排序。
- 这个专家负责"怎么想、怎么规划"，具体写作用内置「伍入小说写作」技能完成。