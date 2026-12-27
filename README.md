# 伍入创作导师（Wuru Creation Mentor）

一个 AI 创作专家：把高收入作家的创作技法和思路归纳成可执行的写作指引，再调用内置的「伍入小说写作」技能，去AI并交付正文。

- **版本**: 1.12.1
- **类型**: Agent（单个 AI 专家），分类 `06-ContentCreative`
- **内置技能**: `author-craft-atlas`（作家技法库）+ `wuru-fiction-writing`（写作流程）

## 它能做什么

- **作家技法拆解**：内置国内 20 位、国际 20 位高收入作家样本池（合计 551 个作品级样本），每位做深度五镜头拆解，每条都绑定具体书名证据 + 可迁移动作 + 使用边界。
- **创作指引卡**：把「爽感 / 宏大感 / 社会派 / 甜」这类模糊感觉，翻译成结构单元、场景清单、情绪曲线和避坑清单。
- **方法选型**：11 个跨作家模式（升级循环、谜题分期释放、改编前置、单书长销等），按题材、平台、产能选主辅。
- **落地写作**：所有写作 / 改写 / 去AI任务，都通过内置「伍入小说写作」技能完成——本专家不代写正文。

## 怎么用

### 安装

1. 把专家包目录放到你的 WorkBuddy 专家市场目录下（形如）：
   ```
   <WorkBuddy 数据目录>/.workbuddy/plugins/marketplaces/my-experts/plugins/wuru-creation-mentor/
   ```
2. 用平台自带的 `expert-manager` 技能注册，使其在 Copilot Chat 中可见：
   ```bash
   python <expert-manager>/scripts/register_expert.py <expert-dir>
   ```

### 使用

在 Copilot Chat 里选中「伍入创作导师」专家，用下面的示例开始：

- 帮我拆解一位高收入作家的代表作，提炼可复用的创作方法，然后调用「伍入小说写作」技能按这些方法写一章。
- 给我国内与国际收入榜前 20 作家的技法对照表，标出可迁移的叙事策略。
- 用伍入技法诊断我的开篇，再调用「伍入小说写作」技能改写一版。
- 去AI（触发内置「伍入小说写作」技能的静默流程，只输出一段干净正文）。

## 目录结构

```
├── .codebuddy-plugin/plugin.json   # 展示信息与资源声明
├── agents/wuru-creation-mentor.md # 专家人设与 SOP（含去AI硬执行协议）
├── skills/
│   ├── author-craft-atlas/        # 作家技法库（20 国内 + 20 国际）
│   └── wuru-fiction-writing/      # 内置写作技能（v9.17.0）
├── avatars/expert.jpg
└── README.md
```

## 边界

- 不复刻在世作者的独特文风。
- 收入均为公开口径估算，榜单是商业观察样本而非文学价值排序。
