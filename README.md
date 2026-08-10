# 亚明找需求 · Yaming Demand Miner

一个帮你从真实用户抱怨中挖出赚钱机会的 Claude Code Skill。

## 这是什么

不靠猜、不靠经验、不靠灵感。  
从抖音评论区、闲鱼、GitHub Issues、App Store 差评里，  
把真实用户在抱怨什么挖出来，评分排序，告诉你哪个最值得做。

## 适合谁

- 想做产品但不知道做什么
- 有技术但缺方向
- 想验证一个想法到底有没有人愿意付钱

## 怎么装

1. 下载 `SKILL.md`
2. 放到 `.claude/skills/yaming-demand/` 目录下
3. 重新打开 Claude Code

```
.claude/
└── skills/
    └── yaming-demand/
        └── SKILL.md
```

## 怎么用

直接在 Claude Code 里说：

```
帮我找需求：口播文案
```

或者：

```
挖掘产品机会：大学生
```

Skill 会自动触发，从多个平台采集真实用户反馈，输出评分排序和 MVP 方案。

## 它会做什么

- 从抖音评论区拉真实抱怨
- 搜闲鱼有没有人在卖相关服务（最硬的付费信号）
- 三维评分：需求强度 × 变现空间 × 实现难度
- 告诉你哪个需求最值得做，MVP 怎么做，大概多久

## 案例

用它发现了"去AI味写作工具"这个需求——抖音上6万多赞的评论说"AI写得太过生硬"。后来做成了产品。

## 依赖

- Claude Code
- MCP: socialdatax-douyin（抖音数据采集）

## 关于

这个 Skill 是 [@亚明](https://www.douyin.com/user/MS4wLjABAAAA6iwoyCoFJ_R9OQa_OsxbH2x83sStxqTteZwvXy3SopH1mITwSSVOBevvm1cS6g2y) 在做 AI 项目的过程中总结出来的方法论。  
更多内容在抖音搜「亚明的思考笔记」。
