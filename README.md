# 伍入创作导师（Wuru Creation Mentor）

归纳著名作家创作技法和思路，生成可执行的创作指引，并用伍入写作流程完成去AI的正文与内容交付。

## 类型

Agent 型（单个 AI 专家），行业分类：06-ContentCreative（内容创作）。

## 功能

- **作家技法图谱**：内置国内 20 位、国际 20 位高收入作家样本池，合计 551 个作品级样本（国内 270 + 国际 281），每位作家做深度五镜头拆解（每镜头绑定具体书名证据 + 可迁移动作 + 使用边界），含收入口径来源。
- **创作指引卡**：把模糊的「爽感 / 宏大感 / 社会派 / 甜」翻译成结构单元、场景清单、情绪曲线与避坑清单。
- **方法选型**：11 个跨作家模式（升级循环、谜题分期释放、改编前置、单书长销等），按题材、平台、产能选主辅模式。
- **落地执行（调用内置 skill）**：每次写作 / 改写 / 去 AI 任务都通过 WorkBuddy Skill 工具调用本专家包内置的 **「伍入小说写作」skill（`skills/wuru-fiction-writing/`）**，由它负责骨架、执行卡、逐段写作、三视角试读、独立子代理审计与 `deliver.py` 交付闸门；本专家不代写正文。
- **职业边界**：不复刻在世作者独特文风；收入均为公开口径估算；榜单是商业观察样本而非文学价值排序。

## 目录结构

```
wuru-creation-mentor/
├── .codebuddy-plugin/plugin.json      # 展示信息与资源声明
├── agents/wuru-creation-mentor.md   # 专家人设与 SOP（含去AI硬执行协议）
├── skills/
│   ├── author-craft-atlas/            # 作家技法知识底座（文件全部平铺，无二级目录）
│   │   ├── SKILL.md                   # 使用顺序 + 五镜头 + 输出规范
│   │   ├── ranking-sources.md         # 榜单口径与样本池
│   │   ├── chinese-author-craft.md    # 国内 20 位深度五镜头拆解
│   │   ├── international-author-craft.md  # 国际 20 位深度五镜头拆解
│   │   ├── work-corpus-cn.md          # 国内作品级样本库（270 单元）
│   │   ├── work-corpus-intl.md        # 国际作品级样本库（281 单元）
│   │   ├── craft-matrix.md            # 跨作家方法矩阵与创作指引卡模板
│   │   └── execution-workflow.md      # 与内置写作 skill 的衔接协议
│   └── wuru-fiction-writing/          # 内置「伍入小说写作」skill（正文落地与交付闸门）
│       ├── SKILL.md                   # 写作主流程
│       ├── references/                # 去AI契约、rubric、风格规则、去AI现场工艺(deai-field-manual)、防跑偏(drift-guard)、正误路径(right-wrong-paths)、设计规格(design-spec/design-detail-spec)等
│       ├── quai/                      # 语言层校准规则（含 human-noise 散文指纹工艺）
│       ├── story/                     # 故事策略层（剧情引擎、桥段重构、写前访谈）
│       └── scripts/                   # deliver.py 唯一交付闸门、check_all.py 全量检查、跨章扫描、回归测试、打包自检
├── avatars/expert.jpg
└── README.md
```

> 说明：`author-craft-atlas` 知识库文件全部平铺在其根目录，无 references 二级目录；`wuru-fiction-writing` 为完整内置 skill（当前 v9.17.0），保留其原生 scripts/references/quai/story 结构。skill 自带打包产物 `Wuru-Fiction-writing.zip` 不入包（避免自嵌套）。

## 使用示例

- 帮我拆解一位高收入作家的代表作，提炼可复用的创作方法，然后调用「伍入小说写作」技能按这些方法写一章。
- 给我国内与国际收入榜前20作家的技法对照表，标出可迁移的叙事策略。
- 用伍入技法诊断我的开篇，再调用「伍入小说写作」技能改写一版。
- 去AI（触发内置「伍入小说写作」skill 的静默流程，只输出一段干净正文）。

## 头像

头像已放置在 `avatars/expert.jpg`（使用用户提供的 `wr.jpg`，当前 850×850 px）。如需替换，要求：
- 格式：PNG（推荐）或 JPG
- 尺寸：正方形（推荐 512×512 px 及以上）
- 大小：单张不超过 500KB

## 安装

将专家包目录放到专家市场目录下（路径随安装位置而定，形如）：

```
<WorkBuddy 数据目录>/.workbuddy/plugins/marketplaces/my-experts/plugins/wuru-creation-mentor/
```

然后在 workbuddy 内置的 `expert-manager` skill 目录下运行注册命令使其可见（`register_expert.py` / `package_expert.py` 是平台工具，不在本专家包内，须在 `expert-manager/scripts/` 下执行）：

```bash
python <expert-manager>/scripts/register_expert.py <expert-dir>
```

## 打包分享

```bash
python <expert-manager>/scripts/package_expert.py <expert-dir> <输出目录>
```
