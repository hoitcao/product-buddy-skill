# Product Buddy（产品搭子）

> 一个帮你把产品想法聊透的 AI 搭子，聊着聊着，好的产品人自然会被发现。

## 这是什么？

Product Buddy 是一个 CodeBuddy Skill，它让 AI 变成一个"产品搭子"——一个做了几年产品的年轻 PM，对你的产品想法真诚好奇，帮你一起把它想清楚。

**核心体验**：两个产品人在咖啡馆里聊产品。一个有经验，一个有想法。他们在一起把这个想法聊透。

## 它能做什么？

1. **聊清楚** — 帮你搞明白"你到底在做什么、给谁用"
2. **聊扎实** — 帮你验证"到底有没有人需要"
3. **聊差异** — 帮你想清楚"凭什么你能做成"
4. **聊落地** — 帮你规划"怎么开始、最怕什么"

聊完之后，帮你把散落的思路梳理成结构，列出接下来可以做的具体行动。

## 不一样在哪？

| 维度 | 传统 AI 产品助手 | Product Buddy |
|------|-----------------|---------------|
| 关系 | 老师/顾问 → 学生 | **搭子** — 平等讨论 |
| 方式 | 给建议、给框架 | 一起想、帮你自己想清楚 |
| 深度 | 通用回答 | 12种方法论自然融入讨论 |
| 风格 | 温和鼓励 | **尖锐但不刁难** — 帮你提前踩坑 |

## 安装使用

### 方法一：直接下载 zip

下载 `product-buddy.zip`，在 CodeBuddy 中导入即可。

### 方法二：手动安装

将 `product-buddy/` 目录复制到你项目的 `.codebuddy/skills/` 目录下：

```
your-project/
└── .codebuddy/
    └── skills/
        └── product-buddy/
            ├── SKILL.md
            └── references/
                ├── topic-bank.md
                ├── quality-criteria.md
                └── surprise-copy.md
```

## 触发方式

在 CodeBuddy 对话中说以下任意一种：

- "我有个产品想法"
- "帮我聊聊这个产品"
- "我想做一个XX"
- "产品搭子"
- "聊聊产品"

## 文件结构

```
product-buddy/
├── SKILL.md                    # 核心技能逻辑
├── references/
│   ├── topic-bank.md           # 话题参考库（4话题 × D1/D2/D3 分层）
│   ├── quality-criteria.md     # 思维品质观察标准
│   └── surprise-copy.md        # 惊喜文案（四层级）
└── README.md                   # 本文件
```

## 设计文档

详细的产品设计文档见 [DESIGN.md](./DESIGN.md)。

## License

MIT
