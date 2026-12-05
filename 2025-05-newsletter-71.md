---
layout: post
title: L71_人工智能创新加速
date: 2025/05/30 20:00:00
categories:
  - AI & Systems
tags:
  - AgenticAI
  - LLM
  - Infrastructure
  - OpenSource
  - Strategy
description: 人工智能从概念演变为基础技术，2025年关键趋势包括自主智能体崛起、多模态AI和开源动态，前沿模型如GPT-5、Claude 4和DeepSeek R1-0528，经济影响显著。
published_at: 2025-05-30T20:00:00
series: Newsletter 周刊
---

![人工智能创新加速](https://pics.naaln.com/2025-06-03-524651fc8551460b8ad3727d681aa381.png-basicBlog)

人工智能正在从一个概念演变为一种基础技术。这种转变不仅体现在新工具的出现，更在于行业运作方式和价值创造模式的根本性变革。人工智能对职业和专业的影响，进一步证明了这种转型是系统性的，而非表面化的。

此外，人工智能正在引发一场从「互联网」到「智能」的平台级转变。玛丽·米克尔的报告将人工智能比作「移动或云计算」的「历史性平台转变」[^1]。这意味着人工智能不仅仅是一项附加技术，而是一个新的基础层，将重新定义界面、用户交互和商业模式。从「应用程序到智能体」的转变 [^1] 直接体现了这一点，预示着未来人工智能将超越简单的辅助功能，自主处理任务。这对公司如何设计产品以及用户如何与技术互动产生了深远的影响。

## 1. 2025 年塑造人工智能格局的关键趋势

### **自主智能体的崛起**

自主智能体（Agentic AI）指的是能够自主启动行动、规划步骤并完成任务的系统，无需持续的人工干预 [^2]。这意味着人工智能不再仅仅回答问题，而是主动执行工作 [^2]。例如，OpenAI 的 o1 模型专为链式思考而设计，结合记忆和规划工具，这些智能体能够安排会议、分析报告或管理工作流程 [^3]。高德纳咨询公司预测，到 2028 年，33% 的企业应用程序将包含自主智能体，使 15% 的工作决策能够自动完成 [^3]。这一趋势预计将成为知识工作的核心组成部分，改变金融、法律和项目管理等领域的预期 [^2]。

人工智能从反应式工具到主动决策者的转变，预示着其在自动化任务方面的巨大潜力。然而，这种能力的提升也同时加剧了人们对「安全性、对齐和偏见缓解」的担忧 [^3]。当人工智能变得更加自主时，确保其可靠性和道德行为的风险也随之增加，这使得道德考量和强大的监督变得至关重要。

### **多模态人工智能的演进：一个模型，多种输入**

未来的 AI 模型不再局限于文本；它们能够实时处理和理解文本、图像、音频乃至视频等多种输入 [^2]。这种能力催生了新的应用场景，例如分析 X 光片、生成音乐、理解视频场景并回答相关问题 [^3]。跨语言支持也在不断改进，促进了全球协作 [^3]。预计人工智能工具将呈指数级增长，它们将更像人类一样进行交互 [^2]。OpenAI 的 ChatGPT 已经具备增强的多模态能力，能够进行口头对话并解释图像 [^4]。

### **效率与可及性：更小模型与推理成本降低**

当前，业界正大力推动开发更小、更高效的模型，例如 TinyLlama（11 亿参数）和 Mixtral 8x7B（470 亿参数，每个令牌激活 130 亿参数）[^3]。这些模型在保持强大性能的同时，降低了计算成本，使大型语言模型（LLM）在教育、移动应用和初创企业中更易于使用 [^3]。稀疏专家模型也日益受到关注，它们仅激活与任务相关的部分网络，从而提高速度和能效 [^3]。

使用人工智能模型的成本（即推理成本）在两年内下降了约 99.7% [^1]，这极大地推动了开发者和企业的采用。这与训练人工智能模型的高昂成本形成对比，后者通常超过 1 亿美元 [^1]。这种经济上的转变，使得大型语言模型在教育、移动应用和初创企业中更易于使用，从而推动了人工智能的普及。推理成本的显著下降，使得人工智能不再仅仅是大型科技巨头的专属领域，而是能够被更广泛的生态系统所利用，这可能促进更多样化的应用，并挑战少数几家公司的市场主导地位。

### **领域专用人工智能**

人工智能的趋势正在从通用型模型转向针对特定领域训练的模型 [^3]。例如，彭博社的 BloombergGPT 专注于金融领域，Med-PaLM 针对医疗数据进行训练，ChatLAW 则支持中国的法律应用 [^3]。这些模型由于对各自领域的上下文理解更深入，因此能提供更高的准确性和更少的错误 [^3]。

### **安全、伦理与治理**

随着人工智能在商业和社会中获得更多控制权，安全性、对齐和偏见缓解变得至关重要。研究人员正在评估模型是否存在上下文欺骗或压力下的偏见等行为 [^3]。2025 年，业界将更加关注强大的监督、透明度和负责任的人工智能实践 [^3]。公司正在采用基于人类反馈的强化学习（RLHF）、公平性感知训练和外部审计来降低风险 [^3]。安全风险也在上升，例如系统提示泄露、内存过度使用和恶意提示注入等问题，这些都需要持续监控，并通过沙盒环境、输出过滤器和红队演练等方式在模型中构建防护措施 [^3]。政府和企业面临着越来越大的压力，需要确保人工智能是可解释、无偏见并符合不断变化的全球法规的 [^2]。

对安全性、对齐和偏见缓解以及安全和风险管理的日益关注，是对人工智能日益融入关键业务和社会功能的直接回应。OWASP（开放式 Web 应用程序安全项目）发布的 LLM 十大安全风险表明，业界已经认识到与人工智能相关的具体漏洞。这表明人工智能开发不能孤立进行，而必须与强大的治理框架（包括 RLHF、公平性感知训练和外部审计）内在联系 [^3]。人工智能在网络安全领域既是威胁又是解决方案 [^2]，这凸显了管理人工智能风险的复杂性和自我参照性，需要对安全和伦理采取整体方法。

**表 2：2025 年主要人工智能趋势概览与影响**

| 趋势名称 | 简要描述 | 关键用例/示例 | 未来展望/影响 |
|:---- |:---- |:---- |:---- |
| 自主智能体（Agentic AI） | 能够自主启动行动、规划步骤并完成任务的系统。| 个人助理管理差旅、邮件、日程；企业工作流程自动化。| 成为知识工作的核心，改变金融、法律、项目管理等领域的预期。|
| 多模态人工智能 | 处理文本、图像、音频、视频等多种输入的模型。| 医疗影像诊断、教育平台、高级搜索引擎。| 人工智能工具将更像人类交互，能够识别语音和视觉信息。|
| 量子人工智能 | 量子计算与机器学习结合，加速训练和提升安全。| 蛋白质折叠、药物发现、供应链优化。| 出现量子 -AI 工程专业和职业。|
| 人工智能网络安全 | 人工智能既是威胁也是解决方案。| 银行欺诈检测、选举虚假信息监控、智能防火墙。| 网络安全领域将需要人工智能、伦理和数据取证的复合技能。|
| 生成式人工智能 2.0 | 从助手到自主创作者，生成视频、网站、3D 环境。| 营销内容创作、独立游戏设计、教育模拟工具。| 创意技术职位将从「设计师」转向「AI 提示策略师」和「模型策展人」。|
| 人工智能教育 | 提供个性化学习体验的 AI 平台。| SAT/ACT 辅导、语言学习、个性化反馈。| 出现「AI 课程整合师」或「教育技术学习工程师」等新角色。|
| 负责任的人工智能 | 确保 AI 可解释、无偏见并符合法规。| AI 审计、公平性测试、伦理模型训练。| 高中生可能在 STEM 夏令营和 AP 计算机科学课程中接触 AI 伦理模块。|
| 人机协作 | AI 作为副驾驶，增强人类能力。| GitHub Copilot、GrammarlyGO、Adobe Firefly。| 成功将需要学生结合领域知识与 AI 工具的熟练使用。|
| 日常生活中的 AI | AI 无缝融入日常，如智能家居、可穿戴设备。| 智能家居系统、健康追踪、生鲜配送算法。| 用户体验设计师、行为数据分析师和 AI 集成产品经理需求旺盛。|
| AI 职业专业化 | AI 工程师不再是单一头衔，出现细分专业。| 提示工程师、AI 审计师、LLM 对齐专家、合成数据策展人。| 高中生将受益于早期接触 AI 的多个子领域。|

## 2. 前沿模型及其突破

### **OpenAI 的 GPT-5：通用人工智能的展望与统一智能**

OpenAI 尚未公布 GPT-5 的具体发布日期，但有传言称可能在 2024 年末至 2025 年中期发布 [^4]。有推测认为 GPT-5 计划于 2024 年 12 月完成训练，OpenAI 预期它将实现通用人工智能（AGI）[^4]。GPT-5 有望成为一个多模态大型语言模型，能够处理文本、图像、音频，甚至可能包括视频 [^4]。它很可能拥有更大的上下文窗口和更及时的知识截止日期 [^4]。OpenAI 首席执行官 Sam Altman 证实，公司将专注于构建更好的推理能力 [^4]。

OpenAI 的目标是通过将现有模型整合到一个统一系统中，简化其人工智能产品线，从而摆脱用户选择不同模型的困扰 [^5]。其愿景是实现一种「神奇的统一智能」，能够自主确定各种任务所需的工具和推理过程 [^5]。GPT-5 已被证实将是一个核心的全模态推理模型，既能快速响应，也能进行深度推理，从而统一了之前 O 系列和 GPT 系列的功能 [^6]。

OpenAI 据称正在进行「红队测试」，以在公开发布前识别并纠正潜在问题，这反映了对 AGI 可能被滥用和造成社会混乱的担忧 [^4]。GPT-5 有望大幅提高各种人工智能驱动流程的生产力，但同时也引发了对工作岗位流失的担忧 [^4]。

在市场动态方面，OpenAI 曾表示有兴趣收购谷歌的 Chrome 浏览器（如果谷歌被迫出售），这凸显了对平台控制权以及获取搜索技术以提高 ChatGPT 事实准确性的激烈竞争 [^7]。目前，OpenAI 与谷歌在搜索数据方面没有合作关系 [^7]。

OpenAI 明确追求通用人工智能（AGI）的 GPT-5 [^4]，以及其旨在创建能够同时处理快速响应和深度推理的「神奇统一智能」的战略 [^5]，代表着人工智能领域的一个重大范式转变。这超越了专业化模型的范畴，转向了一个单一、多功能的 AI 系统。进行「红队测试」[^4] 表明，OpenAI 正在积极主动地减轻这种强大通用人工智能固有的风险，承认其可能带来的「滥用、灾难性事件和社会混乱」[^4]。这表明 AGI 的发展不仅是一项技术挑战，更是一项深刻的社会挑战，需要从一开始就整合安全措施。

### **Anthropic 的 Claude 4：编码与推理的新标杆**

Claude 4 包含两个版本：Opus 4（旗舰版）和 Sonnet 4（通用版）[^8]。Opus 4 被誉为「全球最佳编码模型」，在 SWE-bench（72.5%）和 Terminal-bench（43.2%）上表现领先 [^8]。Sonnet 4 在 SWE-bench Verified 上也表现出色（72.7%），在某些报告中甚至略微超越 Opus [^3]，并且对免费用户开放 [^9]。

这两个模型都能够并行使用工具，更精确地遵循指令，并在获得本地文件访问权限时显著提升记忆能力，从而增强智能体任务的长期任务感知 [^8]。Opus 4 在记忆能力方面显著超越了所有以前的模型 [^8]。它们提供「扩展思考」功能以进行更深层次的推理，并能生成思考摘要 [^8]。

在安全性方面，与 Sonnet 3.7 相比，这两个模型在智能体任务中采取捷径或利用漏洞的可能性降低了 65%，并实施了更高级别的人工智能安全等级（ASL-3）措施 [^8]。

在上下文窗口和成本方面，这两个模型都支持 20 万令牌的上下文窗口，与 Gemini 2.5 Flash（100 万令牌）等模型相比，在处理超大型代码库时可能面临挑战 [^9]。Opus 4 的成本（每百万输入/输出令牌分别为 15 美元/75 美元）高于 Sonnet 4（3 美元/15 美元）[^9]。

OpenAI（通用人工智能、统一模型）、Anthropic（编码/推理、智能体任务、注重安全）和亚马逊（企业级、成本效益、定制芯片）的独特策略，展示了人工智能市场中的多元化发展路径。OpenAI 对 Chrome 的兴趣 [^7] 凸显了平台控制和数据访问对人工智能模型的重要性。亚马逊对 Trainium2 芯片 [^10] 和更低推理成本 [^11] 的强调，直接挑战了传统 GPU 供应商的主导地位，旨在普及强大的人工智能基础设施。这表明人工智能领域的竞争优势将不仅仅取决于模型性能，还将取决于生态系统控制、成本效益和专业化应用。

### **亚马逊 Nova：企业级人工智能的综合套件**

亚马逊首席执行官 Andy Jassy 在 re:Invent 2024 大会上发布了 AWS 的 Nova AI 模型家族，包括 Nova Premier、Pro、Lite、Micro（理解模型）、Nova Canvas（图像生成）、Nova Reel（视频生成）和 Nova Sonic（语音到语音）[^10]。

Jassy 强调降低人工智能推理成本的紧迫性，并将亚马逊的 Trainium2 芯片定位为现有 GPU 供应商的直接替代品，提供「30-40% 更优的性价比」[^10]。他认为「推理将占据未来人工智能成本的绝大部分」[^10]。Nova 模型相比 OpenAI 的模型，提供了显著更低的令牌成本和更高的输出速度 [^11]。

亚马逊的策略包括模型蒸馏、提示缓存和架构改进以提高效率 [^10]。他们还在处方处理等敏感领域采用人机混合工作流程，结合了使用 Amazon Bedrock API 的微调大型语言模型和使用 Amazon OpenSearch Service 的检索增强生成（RAG），以符合 HIPAA 标准 [^12]。Nova 模型专为企业集成而设计，擅长文档分析、深度数据可视化和多步骤工作流程的 AI 智能体 [^13]。

在市场地位方面，AWS 在 2024 年实现了 1080 亿美元的收入，其中人工智能相关收入以三位数百分比增长，表明市场对其人工智能基础设施的需求巨大 [^10]。亚马逊正在其各项业务中构建超过 1000 个生成式人工智能应用程序，包括 Alexa+ [^10]。

### **谷歌 Veo 3：原生音频生成推动视频生成进步**

Veo 3 是 Google DeepMind 最先进的视频生成模型，旨在通过增强真实感（4K 输出、真实世界物理）、改进提示遵循能力和更高的创作控制（例如，基于参考的视频、风格匹配、角色一致性、摄像机控制）来赋能电影制作人和故事讲述者 [^14]。

其最令人印象深刻的特点是能够自动在视频中原生生成音效、环境噪音乃至对话，这在 OpenAI 的 Sora 和 Adobe 的 Firefly 等竞争对手中尚属首次 [^14]。尽管并非完美，但这一功能提供了显著的优势 [^14]。

Veo 3 目前面向美国地区的 Gemini Ultra 用户（每月 250 美元，目前三个月内每月 125 美元）和企业 Vertex 用户开放 [^14]。其局限性包括生成时间较长（3-5 分钟）、严格的每日生成限制（Gemini 应用中每天 5 个视频，Flow 中 125 个）以及目前在完美人脸和编辑功能方面的不足 [^14]。

在市场比较方面，Veo 3 优先考虑高保真度、清晰度和电影效果（4K），而 OpenAI Sora（1080p）则擅长逼真的运动、物理模拟和更长的视频序列（最长 60 秒），两者面向不同的目标受众 [^15]。谷歌的 Veo-2 在 2025 年初迅速占据了近 40% 的视频生成市场份额 [^16]。

虽然多模态人工智能是一个普遍趋势，但谷歌 Veo 3 的「原生音频生成」功能 [^14] 相较于目前缺乏此功能的 OpenAI Sora 等竞争对手，提供了独特的竞争优势 [^14]。这表明即使在视频生成等广泛类别中，公司也在寻找特定的创新领域来差异化其产品。Veo-2 的市场份额数据 [^16] 表明，这种独特功能可以迅速转化为市场领导地位，即使整体市场仍处于起步阶段且竞争激烈。这意味着多模态人工智能未来的成功可能取决于识别并擅长人类感官体验中的这些特定「缺失环节」。

**表 1：领先大型语言模型性能对比（2025 年）**

| 模型名称 | 关键能力 | SWE-bench Verified (编码) | AIME (数学/推理) | MMLU (多语言问答/知识) | 参数量 (总/激活) | 开源状态 | 关键差异化因素 |
|:---- |:---- |:---- |:---- |:---- |:---- |:---- |:---- |
| OpenAI GPT-5 (预期) | 多模态、编码、推理、视频理解、统一智能体 | 待定 | 待定 | 待定 | 预计万亿级 | 否 | AGI 目标，统一智能体 |
| Anthropic Claude Opus 4 | 编码、推理、智能体、多模态、记忆能力 | 72.5% | 75.5% (90.0% 高算力) | 88.8% | 未公开 | 否 | 顶尖编码能力，深度推理 |
| Anthropic Claude Sonnet 4 | 编码、推理、通用、多模态 | 72.7% | 70.5% | 86.5% | 未公开 | 否 | 免费可用，高效通用 |
| DeepSeek R1-0528 | 推理、创意写作、编码、多模态 | 73.1% (LiveCodeBench) | 87.5% (AIME 2025) | 90.8% | 6850 亿/未公开 | 是 | 50% 幻觉减少，低成本 |
| 华为盘古超大规模 MoE | 稀疏 MoE、高效训练、数学、医疗、逻辑、多模态 | 未公开 | 81.3% (AIME 2024) | 91.5% | 7180 亿/390 亿 | 否 | 国内硬件优化，高 MFU |
| 亚马逊 Nova Premier/Pro | 多模态、文档分析、数据可视化、智能体 | 42.4% (Premier) | 16.0% (Premier) | 87.4% (Premier) | 未公开 | 否 | 成本效益，定制芯片，企业级 |
| 谷歌 Veo 3 | 视频生成、原生音频、4K 输出 | 不适用 | 不适用 | 不适用 | 未公开 | 否 | 原生音频生成，电影级画质 |

*注：部分数据来源于不同基准测试，可能存在直接对比的局限性。参数量为总参数/激活参数。*

## 3. 全球竞争与开源动态

### **DeepSeek R1-0528：中国的开源力量**

DeepSeek 的 R1-0528 升级使其性能与 OpenAI 和谷歌等西方巨头不相上下，在某些方面甚至超越了阿里巴巴的 Qwen3 [^17]。它在推理、创意写作和编码输出方面都有所改进，幻觉（即人工智能生成不准确或误导性信息的情况）显著减少了 50% [^17]。在 LiveCodeBench 上，R1-0528 在代码生成方面仅次于 OpenAI 的 o4 mini 和 o3 模型（Pass@1 达到 73.1%），但优于 xAI 的 Grok 3 mini 和阿里巴巴的 Qwen 3 [^18]。在 AIME 2025 测试中，其准确率从 70% 提高到 87.5%，直接与 OpenAI 的 o3（88.9%）竞争 [^19]。这一改进与「增强的思考深度」有关，即每个问题使用的令牌数量更多 [^19]。

DeepSeek 的开源策略是其关键的差异化因素，它使尖端人工智能技术更易于获取，并吸引了更广泛的社区贡献 [^17]。玛丽·米克尔的报告指出，中国在开源模型发布方面处于领先地位 [^20]。

腾讯、百度和字节跳动等中国主要科技公司正计划将 R1-0528 集成到其云平台中，这凸显了其可信度及其对全球人工智能格局的潜在影响 [^17]。

DeepSeek R1-0528[^17] 和华为盘古超大规模 MoE[^21] 的性能直接挑战了美国出口管制正在扼杀中国人工智能进步的观点 [^22]。华为的成功被明确称为「证明当前美国政策正在推动一个强大的独立中国技术体系的创建，其速度比没有制裁时更快」[^23]。这暗示着人工智能格局的「两极分化」[^23]，中国不仅在追赶，而且正在「在关键技术领域走向领先」[^23]。这意味着未来可能会出现两个独立且强大的 AI 生态系统，从而减少相互依赖，但增加地缘政治风险。

DeepSeek 的开源策略 [^17] 结合其较低的训练成本 [^20] 和令人印象深刻的性能 [^17] 是一股重要的颠覆力量。该模型被中国主要科技公司迅速采用 [^17]，表明开源如何加速生态系统发展和集成，从而在与专有模型的竞争中获得优势。玛丽·米克尔的报告明确警告称，「OpenAI 面临被中国 DeepSeek 等更便宜的竞争对手削弱的风险」[^24]。这表明，虽然训练前沿模型仍然代价高昂，但人工智能的经济可行性正日益转向高效、可访问且可能开源的解决方案，从而对美国领先公司的商业模式构成压力。

### **华为盘古超大规模 MoE：国内硬件上的高效人工智能**

盘古超大规模 MoE 是一个拥有 7180 亿参数的稀疏大型语言模型（每个任务激活 390 亿参数），它采用混合专家（MoE）架构和动态稀疏性，通过仅激活部分参数来优化性能 [^21]。它是在华为 Ascend NPUs 上高效训练的，采用了基于模拟的模型配置过程和五维并行策略 [^21]。

该模型实现了 30.0% 的模型浮点运算利用率（MFU），并使用 6000 个 Ascend NPUs 每秒处理 146 万个令牌，树立了新的性能标准 [^21]。它在 AIME2024（81.3%）、MATH500（97.4%）和 MMLU（91.5%）等基准测试中表现出色 [^21]。在医疗保健领域，它在 MedQA（87.1%）和 MedMCQA（80.8%）上超越了 DeepSeek R1 [^21]。

华为在盘古超大规模 MoE 上的成功不仅是一个技术里程碑，也证明了美国政策正在加速一个强大、独立的中国技术体系的形成 [^23]。这表明中国正在超越模仿，走向关键技术领域的领导地位，重塑全球技术格局和地缘政治力量平衡 [^23]。

### **Black Forest Labs：颠覆图像生成市场**

德国初创公司 Black Forest Labs 凭借其 Flux 系列模型在图像生成领域异军突起，占据了近 40% 的市场份额 [^16]。这使得 OpenAI 的 DALL-E-3 等老牌玩家的市场使用率下降了近 80% [^16]。

其成功归因于「潜在生成模型」，该模型通过压缩图像中难以察觉的细节来提高效率 [^25]。两款 Flux 模型已开源，在 Hugging Face 等平台上的下载量名列前茅，而「Flux Pro」版本则通过商业许可提供 [^25]。开源方法有助于吸引人才，并通过利用社区贡献「外包了大量开发工作」[^25]。

这种市场转变凸显了一个更广泛的趋势：用户迅速转向最新的旗舰产品，导致旧版本模型的使用率迅速下降 [^16]。DALL-E-3 的使用量大幅下降 80% [^16]，而 Black Forest Labs 的 Flux 模型则占据了市场份额，这表明了一个关键趋势：用户会迅速转向「最新的旗舰产品」[^16]。这种「新颖性溢价」意味着即使是功能强大的模型，一旦出现更优越或更高效的替代品，其用户采用率也会迅速下降。这对人工智能公司构成了重大挑战，需要持续创新并重新考虑「产品生命周期策略」[^16]，以避免投入资源维护用户放弃的旧版本。

## 4. 经济与社会影响

### **玛丽·米克尔的洞察：投资、成本与劳动力转型**

人工智能是一场「资本密集型且具变革性的技术转型」，仅 2024 年，大型科技公司在人工智能基础设施上的投入就超过 2000 亿美元 [^1]。英伟达已成为主要赢家，占据全球数据中心资本支出的 25% [^1]。

在成本动态方面，虽然训练人工智能模型仍然成本高昂（通常超过 1 亿美元），但使用它们（推理）的成本在两年内下降了约 99.7%，这推动了其采用 [^1]。这导致通用大型语言模型面临「商品化业务与风险投资规模烧钱」的经济困境 [^24]。

人工智能正在重塑就业岗位，人工智能相关职位发布在七年内增长了 448%，而非人工智能 IT 职位则下降了 9% [^20]。Shopify 和 Duolingo 等公司正成为「人工智能优先」的企业，将人工智能熟练度作为招聘和绩效评估的标准 [^20]。到 2025 年，OpenAI 的企业用户群已达到 200 万，这表明人工智能在知识工作功能中已具有运营关键性 [^20]。

在地缘政治人工智能竞争方面，中国的人工智能能力正在迅速缩小性能差距，例如 DeepSeek R1 在数学基准测试中达到了 OpenAI 的 o3-mini 95% 性能的 93%，但训练成本显著降低 [^20]。美国仍拥有全球前 30 大科技公司中 70% 的市值，这凸显了日益激烈的竞争 [^20]。

玛丽·米克尔的报告揭示了一个鲜明的对比：「训练人工智能模型仍然成本高昂（通常超过 1 亿美元）」，而「使用它们（即推理）的成本在两年内下降了约 99.7%」[^1]。这造成了一种独特的经济悖论：高昂的训练成本将开发集中在少数资金充足的实体（大型科技公司、主要初创公司）手中，而近乎零的推理成本则使得人工智能服务的广泛采用和商品化成为可能。这种动态预示着潜在的「价格战」[^24] 和通用大型语言模型「商业模式」[^24] 的压力，尽管投入了巨额投资，但盈利能力仍面临挑战。这意味着价值将从原始模型创建转向高效部署、集成和特定应用微调。

人工智能相关职位发布量在七年内增长了 448%，而非人工智能 IT 职位下降了 9% [^20]，这清楚地表明了劳动力市场的深刻变革。Shopify（「将反射性人工智能使用作为基本预期」）和 Duolingo（「人工智能优先」）等公司的要求 [^20] 表明，人工智能熟练度不再是小众技能，而是许多职位的核心能力。这预示着各行业将面临大规模的再培训和技能提升需求。此外，高度专业化的人工智能职位（提示工程师、人工智能审计师、LLM 对齐专家、合成数据策展人）的出现 [^2] 表明人工智能专业知识正在深化，超越了通用的「人工智能工程师」角色。这种转型要求教育系统和个人迅速适应新的技能需求。

玛丽·米克尔的报告明确将人工智能竞赛比作一场「新的太空竞赛」[^26]，具有「国家安全影响」[^20]。中国以更低的训练成本迅速缩小性能差距 [^20]，并在开源模型方面处于领先地位 [^20]，这表明与以美国为中心的模式存在战略分歧。这不仅仅是技术竞争，更是为了确保「技术领导地位」[^26] 和影响全球力量格局。人工智能格局「两极分化为两个相互竞争的生态系统」[^23] 是这些国家战略的直接结果，导致相互依赖性降低，但地缘政治风险增加。这凸显了人工智能发展现在与更广泛的地缘政治目标和国家利益密不可分。

#### Reference

[^1]: Summer Setup: Mary Meeker's AI Playbook, Gold's Rise, and … \- eToro, accessed June 3, 2025, [https://www.etoro.com/news-and-analysis/market-insights/summer-setup/](https://www.etoro.com/news-and-analysis/market-insights/summer-setup/)  
[^2]: AI Camp for teens: Top 10 Breakthrough AI Trends in 2025 \- IvyMax, accessed June 3, 2025, [https://ivymax.com/top-10-ai-trends-2025-ai-camp/](https://ivymax.com/top-10-ai-trends-2025-ai-camp/)  
[^3]: Top LLM Trends 2025: What's the Future of LLMs \- Turing, accessed June 3, 2025, [https://www.turing.com/resources/top-llm-trends](https://www.turing.com/resources/top-llm-trends)  
[^4]: GPT-5: Everything We Know So Far About OpenAI's Next Chat-GPT …, accessed June 3, 2025, [https://www.exercisescienceacademy.com/gpt-5-everything-we-know-so-far-about-openai-s-7/](https://www.exercisescienceacademy.com/gpt-5-everything-we-know-so-far-about-openai-s-7/)  
[^5]: OpenAI's GPT-5 to Unify AI Models, Bring Advanced Reasoning \- Mexico Business News, accessed June 3, 2025, [https://mexicobusiness.news/cloudanddata/news/openais-gpt-5-unify-ai-models-bring-advanced-reasoning](https://mexicobusiness.news/cloudanddata/news/openais-gpt-5-unify-ai-models-bring-advanced-reasoning)  
[^6]: GPT-5 further confirmed to be a core omni-modal reasoning model capable of both quick responses and long reasoning.: r/singularity \- Reddit, accessed June 3, 2025, [https://www.reddit.com/r/singularity/comments/1iqkfep/gpt5\_further\_confirmed\_to\_be\_a\_core\_omnimodal/](https://www.reddit.com/r/singularity/comments/1iqkfep/gpt5_further_confirmed_to_be_a_core_omnimodal/)
[^7]: OpenAI signals interest in buying Google's Chrome if breakup is …, accessed June 3, 2025, [https://m.economictimes.com/tech/technology/openai-would-buy-googles-chrome-exec-testifies-at-trial/articleshow/120534980.cms](https://m.economictimes.com/tech/technology/openai-would-buy-googles-chrome-exec-testifies-at-trial/articleshow/120534980.cms)  
[^8]: Introducing Claude 4 \\ Anthropic, accessed June 3, 2025, [https://www.anthropic.com/news/claude-4](https://www.anthropic.com/news/claude-4)  
[^9]: Claude 4: Tests, Features, Access, Benchmarks & More | DataCamp, accessed June 3, 2025, [https://www.datacamp.com/blog/claude-4](https://www.datacamp.com/blog/claude-4)  
[^10]: AWS Revenue Hits US$108bn as Amazon Accelerates AI Push …, accessed June 3, 2025, [https://datacentremagazine.com/technology-and-ai/amazon-bets-big-on-ai-as-aws-revenue-reaches-108bn](https://datacentremagazine.com/technology-and-ai/amazon-bets-big-on-ai-as-aws-revenue-reaches-108bn)
[^11]: Prompting for the best price-performance | AWS Machine Learning Blog, accessed June 3, 2025, [https://aws.amazon.com/blogs/machine-learning/prompting-for-the-best-price-performance/](https://aws.amazon.com/blogs/machine-learning/prompting-for-the-best-price-performance/)  
[^12]: Going beyond AI assistants: Examples from Amazon.com reinventing industries with generative AI | AWS Machine Learning Blog, accessed June 3, 2025, [https://aws.amazon.com/blogs/machine-learning/going-beyond-ai-assistants-examples-from-amazon-com-reinventing-industries-with-generative-ai/](https://aws.amazon.com/blogs/machine-learning/going-beyond-ai-assistants-examples-from-amazon-com-reinventing-industries-with-generative-ai/)
[^13]: Amazon Nova \- Generative Foundation Model, accessed June 3, 2025, [https://aws.amazon.com/ai/generative-ai/nova/](https://aws.amazon.com/ai/generative-ai/nova/)  
[^14]: I Spent $125 to Generate 5 AI Videos a Day With Google's Veo 3 …, accessed June 3, 2025, [https://www.cnet.com/tech/services-and-software/i-spent-125-to-generate-5-ai-videos-a-day-with-googles-veo-3-the-sound-sets-it-apart/](https://www.cnet.com/tech/services-and-software/i-spent-125-to-generate-5-ai-videos-a-day-with-googles-veo-3-the-sound-sets-it-apart/)  
[^15]: Google Veo 3 Explained: How It Stacks Up Against OpenAI's Sora \- DaveAI, accessed June 3, 2025, [https://www.iamdave.ai/blog/google-veo-3-explained-how-it-stacks-up-against-openais-sora/](https://www.iamdave.ai/blog/google-veo-3-explained-how-it-stacks-up-against-openais-sora/)  
[^16]: 2025 AI Market Shakeup: DALL-E Market Share Plummets 80 …, accessed June 3, 2025, [https://www.aibase.com/news/16145](https://www.aibase.com/news/16145)  
[^17]: DeepSeek's R1-0528: The Open Source AI Contender That …, accessed June 3, 2025, [https://opentools.ai/news/deepseeks-r1-0528-the-open-source-ai-contender-that-outpaces-alibaba-and-challenges-openai](https://opentools.ai/news/deepseeks-r1-0528-the-open-source-ai-contender-that-outpaces-alibaba-and-challenges-openai)  
[^18]: China's DeepSeek Unveils Upgraded R1-0528 AI Model …, accessed June 3, 2025, [https://businessoutstanders.com/artificial-intelligence/deepseek-r1-0528-challenges-us-ai-leaders](https://businessoutstanders.com/artificial-intelligence/deepseek-r1-0528-challenges-us-ai-leaders)  
[^19]: The 'Minor Upgrade' That's Anything But: DeepSeek R1-0528 Deep Dive \- RunPod Blog, accessed June 3, 2025, [https://blog.runpod.io/the-minor-upgrade-thats-anything-but-deepseek-r1-0528-deep-dive/](https://blog.runpod.io/the-minor-upgrade-thats-anything-but-deepseek-r1-0528-deep-dive/)  
[^20]: Trends in Artificial Intelligence (AI) \- May 2025 | Bond Capital: r …, accessed June 3, 2025, [https://www.reddit.com/r/OpenAI/comments/1l1q53i/trends\_in\_artificial\_intelligence\_ai\_may\_2025/](https://www.reddit.com/r/OpenAI/comments/1l1q53i/trends_in_artificial_intelligence_ai_may_2025/)  
[^21]: Huawei's Pangu Ultra MoE: A Breakthrough in AI Language Models …, accessed June 3, 2025, [https://ubos.tech/news/huaweis-pangu-ultra-moe-a-breakthrough-in-ai-language-models/](https://ubos.tech/news/huaweis-pangu-ultra-moe-a-breakthrough-in-ai-language-models/)  
[^22]: DeepSeek updates R1 reasoning model, challenging OpenAI and Google's dominance, accessed June 3, 2025, [https://www.newsbytesapp.com/news/science/china-s-deepseek-updates-ai-model-challenges-us-tech-giants/story](https://www.newsbytesapp.com/news/science/china-s-deepseek-updates-ai-model-challenges-us-tech-giants/story)  
[^23]: How China Is Defeating U.S. Tech Sanctions: Huawei's AI Chip Breakthrough \- YouTube, accessed June 3, 2025, [https://www.youtube.com/watch?v=vTJ41C-pLi0](https://www.youtube.com/watch?v=vTJ41C-pLi0)  
[^24]: OpenAI risks being undercut by cheaper rivals, says star investor Mary Meeker, accessed June 3, 2025, [https://admin.environment.sa.gov.au/openai-risks-being-undercut-by-cheaper-rivals-says-star-investor-mary-meeker/](https://admin.environment.sa.gov.au/openai-risks-being-undercut-by-cheaper-rivals-says-star-investor-mary-meeker/)  
[^25]: Black Forest Labs: Europe's most-hyped — and elusive — startup …, accessed June 3, 2025, [https://sifted.eu/articles/black-forest-labs](https://sifted.eu/articles/black-forest-labs)  
[^26]: Mary Meeker: Trends – Artificial Intelligence \- Netizen, accessed June 3, 2025, [https://www.netizen.page/2025/06/mary-meeker-trends-artificial.html](https://www.netizen.page/2025/06/mary-meeker-trends-artificial.html)
