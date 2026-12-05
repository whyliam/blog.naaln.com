---
title: L149_把两边放在一起看
date: 2026/11/28 10:00:00
categories:
  - Notes & Reflections
tags:
  - Newsletter
  - Engineering
  - DecisionMaking
  - Agent
description: 从用成片推算摄影机的位置，到 Anthropic 让新旧 API 处理同一份模型输出，再到 Mantic 按历史时点评估预测，三个案例都在回答同一个问题：怎样安排对照，才能看清差异究竟从何而来。
published_at: 2026-11-28T10:00:00
created: 2026-11-28T21:31:35
updated: 2026-12-05T10:37:35
series: Newsletter 周刊
cover: 'https://pics.naaln.com/2026-11-28-d393d048edb4541eaa3d9f2e318a5833.webp-basicBlog'
---

![同一盏灯下比对两张底片｜AI 生成封面插画](https://pics.naaln.com/2026-11-28-d393d048edb4541eaa3d9f2e318a5833.webp-basicBlog)

一段电影只留下了成片。摄影机原来架在哪儿？它什么时候开始移动？如果在 Blender 里搭回一个房间，用推算出的机位再拍一遍，门框、人物和桌子会落在原片的同一个位置吗？

《体验碎周报》里有个做这件事的项目。我喜欢它用线框检查机位的办法。一张漂亮的重建图很容易说服人，把线框压回原片，偏了几像素就有地方可找。Anthropic 换掉一套运行中的 API，Mantic 训练一个预测 Agent，遇到的也是相似的问题。**先把两边放在相同条件下，再看差异从哪里出现。**

## 📚 深度阅读

### 从成片里找回摄影机

拍长镜头和拍一场多机位对话，留在成片里的线索很不一样。一镜到底时，固定的门窗和楼面会随摄影机移动，连续的画面能帮助估计它的运动轨迹。剪得很碎的室内戏，则可以先找构图相近的镜头，再用门框、窗户和桌椅的位置，把不同机位放回同一个房间。

项目作者用两种速度检查结果。先把推算出的几何线框投回原片，几秒就能看出墙角和门框有没有对上。到了需要看整体效果的时候，再用同样的机位和焦距渲染，把重拍画面和原片并排放。前一步适合排除具体错误，后一步能让人看见整个场景还差多少。[电影拍摄现场还原项目](https://github.com/Henglu1129/ai-film-set-reconstruction)

即使画面对得上，遮在画外的灯怎么摆、剧组当天拍了几轮，仍可能有几种解释。作者会标出哪些判断有画面依据、哪些只能推测。这样再看还原给出的俯视图，就能把它当成一个经得起比较的拍法，知道还可以在哪些地方提出不同解释。

### 给新旧 API 喂同一份模型输出

Anthropic 把 Messages API 从 Python 迁到 Rust 时，必须保住客户已经依赖的行为，包括测试没覆盖到的参数组合和边界情况。生产流量能暴露这些组合，可如果同一个请求让 Claude 回答两次，模型的随机性就会混进比较，连换行或输出分段的回归也更难辨认。

他们让模型只运行一次，把同一份输出交给两个版本处理。请求进模型前，逐步比较校验和提示词构建等环节。输出出来后，再比较两个版本怎样处理和发送它。记录只描述差异出现的步骤、片段、长度或首个不同的字节位置。工程团队和 Agent 可以沿这些线索回到代码里找原因，记录里无需留下客户的正文。[Anthropic 的 Rust 迁移复盘](https://www.anthropic.com/research/migrating-api-to-rust)

![同一份模型输出回放给 Rust，并在各处理环节定位首次差异](https://pics.naaln.com/2026-11-28-ab5a9e2eff542fc7e4e9ef61d229186d.webp-basicBlog)

图来自 Anthropic。图中的字段和值用于演示差异如何定位。[查看原文图 8](https://www.anthropic.com/research/migrating-api-to-rust)

这篇复盘还有个值得留意的顺序。在本地，Agent 可以构造一条触发差异的请求，很快验证自己的猜测。修复上线后，生产流量还会继续检验那类差异是否消失。Anthropic 报告迁移后每请求 CPU 用量约降 70%，它所测的客户 Claude Code 请求中，首个 token 到达时间的中位数约降 20%。这两项数字各有自己的监测范围，也让下一次看迁移收益时知道该查哪张图。[Anthropic 的迁移结果与测量口径](https://www.anthropic.com/research/migrating-api-to-rust)

### 把预测者的资料停在答题那一天

做历史预测题，最容易悄悄改变的是资料的版本。假如你要在 9 月预测年底会发生什么，今天打开的百科条目可能已经写进了答案。Mantic 和 Thinking Machines Lab 训练预测 Agent 时，让检索工具只返回预测时点之前能查到的新闻、百科条目和经济数据。历史题有了可重现的信息范围，才方便比较两次预测。[Mantic 与 Thinking Machines Lab 的实验报告](https://thinkingmachines.ai/news/training-a-scalable-forecasting-agent/)

另一个麻烦是给概率打分。一个人给某件事 80% 的概率，事情碰巧发生，就能在这一题上赢过给 60% 的人。研究团队在训练时，把按真实结果给出的对数评分和参考预测给出的信号混合使用，减少单次结果带来的噪声。参考预测本身也会犯错，所以真实结果仍然参与评分。

团队报告，在同一套测试流程里的 200 道留出数值题上，经过后训练的 Inkling 2 Small 平均对数得分接近 Fable 5.2 的中等配置，单次预测成本约为后者的十五分之一。在这类题目和这套检索条件下，专门训练一个小模型，已经能以更低成本给出接近的概率判断。要评估自己的业务预测，还得用那个业务实际能拿到的历史资料和结果再做一次比较。[测试题范围、评分与成本](https://thinkingmachines.ai/news/training-a-scalable-forecasting-agent/)

## 👀 随便看看

- **复合字体工坊**可以用同一段混排样文比较宋体配 Garamond、黑体配 Inter 的效果，也能单独看西文、数字和假名。调中文网页字体时，拿一段真正有数字和英文缩写的正文进去，比只看字体名字有意思。[打开复合字体工坊](https://charlie5188.github.io/css-composite-font/)
