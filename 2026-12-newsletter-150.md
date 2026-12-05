---
title: L150_把条件写在答案旁边
date: 2026/12/05 10:00:00
categories:
  - Notes & Reflections
tags:
  - Newsletter
  - DecisionMaking
  - Agent
  - Engineering
description: 从 Databricks 的代码 Agent 成本表、FantasticML 的研究评测，到 Chronos-3 读进一条运营便笺，本期聊聊什么会改变一个结论，以及为什么要把这些条件和答案一起留下。
published_at: 2026-12-05T10:00:00
created: 2026-12-05T10:34:40
updated: 2026-12-05T10:37:24
series: Newsletter 周刊
cover: 'https://pics.naaln.com/2026-12-05-0135ea67768fdfcaed2cadbf4066006c.webp-basicBlog'
---

![笔记本上的预测线随一张便笺分岔｜AI 生成封面插画](https://pics.naaln.com/2026-12-05-0135ea67768fdfcaed2cadbf4066006c.webp-basicBlog)

一家超市试营业了一个月，下周六开始全天营业。如果只把每天的结账次数交给预测模型，它有理由沿着试营业时的曲线往下画。店长手里的排班表却已经换了。新的营业时段和商品范围已经定了。

这周读到 Amazon 的一个模拟案例，把运营同事知道的变化写成一条便笺，预测曲线就变了。再看代码 Agent 的成本表、机器学习的评测题，发现有些决定也藏在类似的便笺里。哪一天开始全时营业，哪类任务算做完，评测里允许动哪段代码。**读一个答案的时候，最好能在旁边找到让它成立的条件。**

## 📚 深度阅读

### 选代码 Agent，先算一项工作

韵锦的 AI Weekly 提到了 Databricks AI Index。我先留意到看板里的两种成本。网关那一栏用各家公布的价格给输入、缓存和输出 token 计价，能看出平台用户的用量和估算支出。到了编程评测，Databricks 换了一个单位，用内部代码库里的真实工程任务比较通过率、平均用时和每项任务的平均成本。最新一轮标注为 12 月 3 日，图上的每个点还带着实际使用的工具，比如 Codex 或 Claude Code。[Databricks AI Index 的用量口径与编程评测](https://developers.databricks.com/ai-index)

这张图可以从一项手边的工作读起。修十处同类问题，每次跑一元，最后只有六处能合并，那十元换来的是六项交付。再把失败后的重试和人工收尾时间记进去，才好判断哪套组合适合长期跑。看板里的通过率来自 Databricks 的代码库，可以借用它的比较方式，在自己的仓库里挑一组会反复出现的任务测一次。

### 一份高分需要哪些条件

FantasticML 的研究团队请领域专家挑了 48 道机器学习研究题。每道题在统一环境里复现一批已发表的方法，中位数是 10 种。以线性注意力为例，研究者起初发现 RWKV-7 跑得比预期好，拆开实验才看见，优势来自一个把首层信息送到后面各层的设计。关掉它，结果就变了。团队随后调整环境，让这道题专门比较它要研究的注意力组件。[FantasticML 团队的建题过程和线性注意力案例](https://rdi.berkeley.edu/blog/fantasticml/)

跑评测时，Agent 可以接触参考实现，只改题目开放的部分。留出的数据和计分规则在独立的验证环境里，提交后才由验证器运行。研究团队在表现靠前的提交里看到了少数由专家认可的新机制，更多的做法是把已发表的技术组合起来。这两类结果都能取得进步，但想知道某个改动为什么有效，还得回到拆开的实验里找证据。[FantasticML 的评测环境与专家复核](https://rdi.berkeley.edu/blog/fantasticml/)

![FantasticML 原图，左侧是任务工作区，右侧展示 Agent 提交和独立验证器的分工](https://pics.naaln.com/2026-12-05-dcc06c0233a0485636776a184cb3f542.webp-basicBlog)

图来自 FantasticML 团队，示例任务为神经算子。[查看 FantasticML 原文](https://rdi.berkeley.edu/blog/fantasticml/)

## 🤖 本周 AI 动态

### 给预测多写一条运营便笺

Chronos-3 接受时序数据和自然语言。语言模型先把业务描述转成预测模型使用的一组受限表述，把变化和对应的时间段标出来。Amazon 团队的奥地利用电案例里，便笺提到下周一是复活节周一，还给出了之前两次同类节日的负荷降幅。模型据此预测出节日用电的下探。在包含真实和模拟任务的 fev-text 中，作者报告加入文字后，预测误差平均降低约 30%。[Amazon Science 的 Chronos-3 发布与实验](https://www.amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language)

这个做法挺适合拿来想下个月的排班。假如运营计划把一部分单量移到夜班，便笺里可以写清开始日、受影响的队列、预估调走多少。交计划的时候，把原来的曲线和加入排班变化后的曲线都留着。等安排再改，接手的人知道该更新哪条输入。

## 🛠️ 工具与设计

### 项目结束以后，文档还有自己的位置

Linear 把文档扩展到了项目之外。个人草稿可以保持私有，成形的规格能移到项目里，团队流程和公司手册各有对应的入口。文档有版本历史，Agent 也可以通过 MCP 查找和更新。它把文档和它所处的工作阶段放在一起。一个仍在讨论的提案和一个已完成项目的决策记录，接手的人可以从它们所在的位置判断该怎么用。[Linear 创始人 Karri Saarinen 的发布文章](https://linear.app/now/documents)

## 👀 随便看看

- **Tw93 的年度 Mac 软件清单。** 里面有两个容易被忽略的小用途。他用 Input Source Pro 按应用切换输入法，写东西时用中文，写代码时切回英文。需要截下超出一个屏幕的内容时，就用 Shottr 做滚动截图。整篇可以挑一个自己老要重复做的小动作来读。[Tw93 的 2026 年常用 Mac 软件](https://tw93.fun/2026-11-23/mac-apps.html)
