---
title: AI Agent 应用开发学习路线
date: 2026-12-21 16:30:47
tags:
- AI Agent 应用开发学习路线
categories:
- AI
---

> 文章转载自：[AI Agent 应用开发学习路线 | 26 年最新零基础到精通一条龙（万人收藏⭐️） - 2026 全栈编程学习路线汇总：AI/Java/Go/前端（保姆级） | 编程导航项目实战教程](https://www.codefather.cn/course/1789189862986850306/section/1990748661016997890)

## 开篇介绍

AI Agent（人工智能代理）是近年最热门的技术方向之一，它代表了人工智能从 “被动回答” 到 “主动执行” 的重大跨越。简单来说，AI Agent 就是能够感知环境、自主决策、执行任务的智能体，它不仅能理解你的需求，还能调用各种工具、规划执行步骤、与其他 Agent 协作，最终完成复杂的任务。从智能客服到代码助手、从自动化运营到智能决策系统，AI Agent 正在重塑各个行业的工作方式。

AI Agent 是基于大语言模型（LLM）构建的智能应用系统，它具备感知、推理、决策和执行的能力。和传统的聊天机器人不同，AI Agent 能够主动调用工具（如搜索引擎、数据库、API）、制定计划、记忆上下文、自我反思和迭代优化。它就像一个智能助手，不仅能回答问题，还能帮你完成实际的工作任务。

<img src="AI Agent 应用开发学习路线/ai-agent-01-聊天机器人和Agent对比.png" alt="聊天机器人和 AI Agent 的对比：聊天机器人只会回答，Agent 会调用搜索、数据库和 API 等工具主动完成任务" width="620" />

**为什么要学 AI Agent 开发？**

首先，AI Agent 是 AI 应用的下一个里程碑。掌握 Agent 开发技术，意味着你能够开发出真正实用的 AI 应用，而不仅仅是一个简单的对话系统。

其次，市场需求巨大。从企业智能助手到个人效率工具，从自动化流程到智能决策系统，各行各业都需要 AI Agent 技术。

从招聘市场来看，AI Agent 开发工程师的年薪普遍在 30-80 万，优秀的人才更是供不应求。



而且 AI Agent 技术栈相对友好，有 Python 基础或 Java 基础，以及有 AI 基础知识的开发者可以快速上手。


想要快速掌握 AI Agent 开发，**强烈建议学习鱼皮的 AI 项目教程**！

鱼皮的 [AI 超级智能体项目](https://www.codefather.cn/course/1915010091721236482) 和 [AI 零代码应用生成平台](https://www.codefather.cn/course/1948291549923344386) 都深度实战了 AI Agent 技术，从工具调用到 AI 智能体开发，从 RAG 知识库到 LangGraph4j 工作流编排，涵盖了 AI Agent 开发的核心技术。



### 就业方向

学习 AI Agent 开发可以从事多个方向的工作：

1. AI Agent 开发工程师：负责开发和优化 AI Agent 应用，包括 Agent 架构设计、工具集成、Prompt 优化等工作。
2. AI 应用工程师：基于 Agent 技术开发各类 AI 应用，如智能客服、代码助手、数据分析工具等。
3. AI 产品经理：负责 AI Agent 产品的规划和设计，需要深入理解 Agent 技术的能力和限制。
4. AI 架构师：负责企业级 AI Agent 系统的架构设计，包括多 Agent 协作、工具编排、安全控制等。
5. AI 技术专家：深入研究 Agent 技术的前沿方向，如自主学习、多模态 Agent、具身智能等。

如果你学完想冲 Agent 开发岗，可以扫描海报上的二维码添加导师微信，免费评估你的转型可行性，也可以先了解一下我们的 [AI 大模型全栈开发训练营](https://lishuda.yuque.com/org-wiki-lishuda-tk7srf/qr2x3r/ggiuaa292vr9k80u)。





### 学习路线图

<img src="AI Agent 应用开发学习路线/ai-agent-application-development-roadmap-e032216e.png" alt="AI Agent 应用开发学习路线思维导图" width="640" />



## 阶段 1：AI 大模型基础（10-20 天，仅供参考）

### 学习目标

了解 AI 大模型的基本概念和使用方法，为 Agent 开发打下基础。



### 知识点

**大模型基础概念【必学】：**

- 什么是大语言模型（LLM）
- Transformer 架构
- 主流大模型（GPT、Claude、Gemini、DeepSeek、通义千问等）
- Token 和上下文窗口
- 模型能力和局限性

**Prompt Engineering【必学】：**

- Prompt 基础
- Few-shot Learning
- Chain of Thought（思维链）
- 角色扮演
- Prompt 优化技巧

**API 调用【必学】：**

- OpenAI API
- 国产大模型 API（DeepSeek、通义千问、Kimi、智谱 GLM 等）
- API 参数（temperature、top_p、max_tokens）
- 流式输出
- 错误处理



### 学习重点

1）如果你完全不了解 AI 大模型，关于 AI 大模型应用开发的详细学习，可以查看 [AI 大模型应用开发学习路线](https://www.codefather.cn/course/1789189862986850306/section/1912024009574629377)。这个阶段只是快速入门，不需要深入学习，重点是理解大模型的基本原理和使用方法。

2）Prompt Engineering 是使用大模型的基础技能，也是 Agent 开发的核心技能之一。关于 Prompt Engineering 提示词工程的详细学习，可以查看 [Prompt Engineering 提示词工程学习路线](https://www.codefather.cn/course/1789189862986850306/section/1990748694684676098)。要多练习编写 Prompt，理解如何通过 Prompt 引导模型完成特定任务。建议使用 ChatGPT 或国产大模型的网页版练习。

3）API 调用是 Agent 开发的基本操作。要熟悉主流大模型的 API 接口，能够使用 Python 调用 API 生成文本。建议申请 OpenAI API 或国产大模型的 API key，动手实践。

4）不要在这个阶段花费太长时间。Agent 开发不需要深入了解模型训练和微调，主要是应用层面的开发。掌握基础概念和 API 调用即可。



### 学习资源

- ⭐ [AI 大模型应用开发学习路线](https://www.codefather.cn/course/1789189862986850306/section/1912024009574629377)：完整的 AI 学习路线
- ⭐ [AI 导航](https://ai.codefather.cn/)：鱼皮出品，AI 工具和资源大全
- [黑马 Python+AI 大模型零基础到项目实战](https://www.bilibili.com/video/BV1h1VbzHER2)：比较新的视频教程
- [OpenAI API 文档](https://platform.openai.com/docs/api-reference)：官方文档
- [阿里云百炼](https://bailian.console.aliyun.com/)：国产大模型平台



## 阶段 2：Agent 基础概念（10-25 天，仅供参考）

### 学习目标

理解 AI Agent 的核心概念和工作原理，掌握 Agent 的基本架构。



### 知识点

**Agent 核心概念【必学】：**

- 什么是 AI Agent
- Agent 的核心能力
  - 感知（Perception）
  - 推理（Reasoning）
  - 决策（Decision Making）
  - 执行（Action）
- Agent 和 LLM 的区别
- Agent 的应用场景

**Agent 架构模式【必学】：**

- ReAct（Reasoning and Acting）
- Plan and Execute
- Reflection（反思）
- Multi-Agent（多 Agent 协作）

**工具调用（Tool Calling）【必学】：**

- Function Calling 的原理
- 工具定义和描述
- 工具参数解析
- 工具执行和结果返回

**记忆系统（Memory）【必学】：**

- 短期记忆（对话历史）
- 长期记忆（向量数据库）
- 记忆检索和更新



### 学习建议

1）Agent 的核心是让 LLM 能够 **使用工具**。要深入理解 Tool Calling 的原理：通过 Function Calling 让模型生成结构化的工具调用请求，然后执行工具并将结果返回给模型。这个循环是 Agent 的基础。

我画了一张图帮你理解工具调用的过程。要特别注意，模型只负责决定调用哪个工具、传什么参数，真正执行工具的是你写的代码，模型拿到工具返回的结果后，再生成最终的回答。

<img src="AI Agent 应用开发学习路线/ai-agent-02-工具调用流程.png" alt="工具调用的完整流程：用户提问后，大模型生成工具调用请求，由代码执行工具并返回结果，大模型再生成最终回答" width="620" />

2）ReAct 是最经典的 Agent 架构模式，理解 ReAct 对理解 Agent 至关重要。

ReAct 的核心思想是先推理（Thought），再行动（Action），然后观察行动的结果（Observation），接着继续推理，如此形成一个循环。建议阅读 ReAct 相关文章并实现一个简单的 ReAct Agent。

<img src="AI Agent 应用开发学习路线/https_substack-post-media.s3.amazonaws.com_public_images_06f2cf46-df40-48f9-a798-931222b0f70a_590x592.jpeg" alt="" width="420" />

3）记忆系统让 Agent 能够记住历史对话和知识。短期记忆一般是对话历史，长期记忆需要使用向量数据库（如 Chroma、Pinecone）存储。理解如何设计记忆系统，如何检索相关记忆，对开发实用的 Agent 非常重要。

<img src="AI Agent 应用开发学习路线/ai-agent-03-Agent记忆系统.png" alt="Agent 的记忆系统：短期记忆保存对话历史，长期记忆存放在向量数据库中，由 Agent 写入和检索" width="620" />

4）建议动手实现一个最简单的 Agent：能够调用天气查询工具的 Agent。通过实践理解 Agent 的工作流程，比单纯看理论要有效得多。



### 学习资源

- ⭐ [黑马程序员大模型 RAG 和 Agent 智能体项目实战](https://www.bilibili.com/video/BV1yjz5BLEoY)：播放量近 400 万，基于 LangChain 从提示词讲到完整的智能体项目
- ⭐ [Datawhale Hello-Agents](https://github.com/datawhalechina/hello-agents)：从零构建智能体的开源教程，覆盖经典范式、上下文工程、MCP 和多智能体
- [Anthropic：Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)：Agent 设计模式的经典文章，讲清楚了工作流和 Agent 的区别



## 阶段 3：Agent 开发实战（20-40 天，仅供参考）

在掌握了 Agent 基础概念后，这个阶段将通过实际开发来巩固技能。你将学习使用主流 Agent 框架开发具备多种能力的智能代理应用。



### 学习目标

掌握 Agent 开发的实际技能，能够开发功能完整的 Agent 应用。



### 知识点

**Agent 开发框架【必学】：**

- LangChain：用 `create_agent` 快速创建 Agent，通过中间件定制行为
- LangGraph：用状态图编排复杂的 Agent 工作流，支持持久化和人工介入
- 厂商官方框架：OpenAI Agents SDK、Claude Agent SDK、Google ADK 等
- Java 方向：Spring AI Alibaba、LangChain4j

**工具集成【必学】：**

- 搜索工具（Google、Bing）
- 数据库工具（SQL 查询）
- 文件操作工具
- API 调用工具
- 自定义工具开发
- MCP 协议：用统一的方式接入外部工具和数据源

**Prompt 优化【必学】：**

- System Prompt 设计
- Few-shot Examples
- 输出格式控制
- 错误处理 Prompt

**RAG 增强【必学】：**

- 文档加载和分割
- 向量化和存储
- 检索策略
- RAG + Agent 结合

**Agent 调试【必学】：**

- 日志记录
- 中间步骤可视化
- 错误分析
- 性能优化



### 学习建议

1）LangChain 是使用最广泛的 Agent 开发框架之一。从 1.x 版本开始，创建 Agent 统一使用 `create_agent` 函数，再通过中间件（Middleware）定制对话摘要、人工审批、调用次数限制等行为。网上很多老教程还在使用 AgentExecutor、initialize_agent 等旧写法，这些写法已经被废弃了，学习时要以官方文档为准。

2）LangGraph 是 LangChain 团队推出的 Agent 编排框架，LangChain 的 `create_agent` 底层就运行在 LangGraph 之上。LangGraph 使用图（Graph）的方式定义 Agent 的执行流程，更加灵活和可控。对于复杂的 Agent 应用，建议使用 LangGraph。

LangGraph 的官方文档写得很清楚，左侧目录列出了持久化（Persistence）、检查点（Checkpointers）、中断（Interrupts）、记忆（Memory）、子图（Subgraphs）等核心能力，可以按照这个顺序逐个学习。

<img src="AI Agent 应用开发学习路线/ai-agent-04-LangGraph文档.png" alt="LangGraph 官方文档首页，左侧目录列出了 Persistence、Checkpointers、Interrupts、Memory 等核心能力" width="620" />

3）工具集成是 Agent 的核心功能。要学会如何定义工具、如何让模型正确调用工具、如何处理工具执行结果。建议从简单的工具开始（如计算器、天气查询），逐步实现更复杂的工具（如数据库查询、文件操作）。

4）RAG（Retrieval-Augmented Generation）可以让 Agent 访问外部知识库，极大扩展了 Agent 的能力。结合 RAG 的 Agent 可以回答特定领域的问题，执行需要专业知识的任务。建议学习如何构建 RAG 系统，如何将 RAG 跟 Agent 结合。

5）Agent 调试是开发过程中的重要环节。Agent 的执行过程一般比较复杂，需要查看中间步骤才能发现问题。建议使用 LangSmith 等工具调试和监控 Agent。



### 经典面试题

1. 什么是 AI Agent？Agent 和 LLM 有什么区别？
2. ReAct 架构的工作原理是什么？
3. 如何实现 Agent 的工具调用？
4. Agent 的记忆系统如何设计？
5. 如何优化 Agent 的性能和准确性？



### 学习资源

- ⭐ [黑马程序员 LangChain + LangGraph 开发实战](https://www.bilibili.com/video/BV178w1z7EHQ)：播放量 200 多万，从 Agent 开发讲到 LangSmith 的监控、调试和评估
- [尚硅谷 LangChain 教程](https://www.bilibili.com/video/BV1rv7A6oEeP)：基于 LangChain 1.x 新版本讲解，包含 Agent 智能体和 RAG 项目实战
- [尚硅谷 LangGraph 教程](https://www.bilibili.com/video/BV1z3NY66EY1)：讲解状态图、持久化和多智能体，适合学完 LangChain 后深入
- [LangChain 官方文档](https://docs.langchain.com/oss/python/langchain/overview)：LangChain 和 LangGraph 的权威文档，网上很多教程还停留在旧版本，以官方文档为准



## 阶段 4：多 Agent 系统（15-35 天，仅供参考）

多 Agent 系统是 Agent 技术的高级应用。通过多个 Agent 协作，可以完成更复杂的任务。比如软件开发 Agent 系统，可以由产品经理 Agent、架构师 Agent、程序员 Agent、测试 Agent 等协作完成软件开发。

<img src="AI Agent 应用开发学习路线/ml-17975-image001.jpg" alt="" width="420" />



### 学习目标

掌握多 Agent 协作系统的设计和实现，能够构建复杂的 Agent 应用。



### 知识点

**多 Agent 架构【必学】：**

- 多 Agent 协作模式
- Agent 通信机制
- 任务分配和协调
- Agent 角色设计

**MetaGPT 框架【可不学】：**

- MetaGPT 架构
- 软件开发 Agent
- 多角色协作
- 工作流编排

**Microsoft Agent Framework（AutoGen 的继任者）【建议学】：**

- 框架架构
- 对话式 Agent
- 群聊和任务移交模式
- 基于图的多 Agent 工作流

**Agent 编排【必学】：**

- 工作流设计
- 条件分支
- 循环和迭代
- 错误处理和重试



### 学习建议

1）MetaGPT 是多 Agent 系统的早期代表作，它模拟了软件公司的工作流程，通过产品经理、架构师、程序员等多个角色 Agent 的协作完成软件开发。实际项目中用它的不多，但它的角色分工思路很值得参考，有兴趣的话可以读一读它的论文和源码。

2）AutoGen 是微软开源的多 Agent 框架，开创了对话式 Agent 协作和群聊等经典模式。不过 AutoGen 已经进入维护模式，不再增加新功能，它的能力和 Semantic Kernel 一起合并到了 Microsoft Agent Framework 中。建议直接学习 Microsoft Agent Framework，AutoGen 的源码和论文可以作为理解多 Agent 设计思路的参考。

3）Agent 编排是多 Agent 系统的关键。要设计好 Agent 之间的协作流程，明确每个 Agent 的职责，设计好通信机制。LangGraph 提供了强大的编排能力，建议使用 LangGraph 构建复杂的多 Agent 系统。



### 学习资源

- ⭐ [尚硅谷 LangGraph 教程](https://www.bilibili.com/video/BV1z3NY66EY1)：讲解状态图、持久化和多智能体协作
- [MetaGPT GitHub](https://github.com/FoundationAgents/MetaGPT)：模拟软件公司分工的开源多 Agent 框架
- [Microsoft Agent Framework 官方文档](https://learn.microsoft.com/zh-cn/agent-framework/overview/agent-framework-overview)：微软多 Agent 框架，AutoGen 和 Semantic Kernel 的继任者
- [CrewAI](https://github.com/crewAIInc/crewAI)：按角色和任务组织多 Agent 协作的热门开源框架



## 阶段 5：Agent 优化和部署（10-30 天，仅供参考）


Agent 优化和部署是提升应用性能和稳定性的重要环节，包括性能调优、成本优化以及生产环境部署等内容。



### 学习目标

掌握 Agent 的优化技巧和部署方法，能够开发生产级的 Agent 应用。



### 知识点

**性能优化【必学】：**

- Prompt 优化
- 缓存策略
- 并行执行
- 流式输出
- 成本控制

**安全和可控性【必学】：**

- 输入过滤
- 输出审查
- 权限控制
- 敏感信息保护
- Agent 行为约束

**监控和调试【必学】：**

- LangSmith
- 日志分析
- 性能监控
- 错误追踪
- A/B 测试

**部署方案【必学】：**

- API 服务部署
- Web 应用部署
- 消息队列集成
- 微信/钉钉集成



### 学习建议

1）性能优化对生产环境的 Agent 至关重要。要关注响应时间、成本、准确率等指标。常见的优化方法包括：优化 Prompt 减少 Token 消耗、使用缓存避免重复调用、并行执行提高效率等。

2）安全性是 Agent 应用必须考虑的问题。Agent 可能会执行危险操作（如删除文件、调用付费 API），必须有严格的权限控制。要过滤用户的输入、约束 Agent 的行为、审查模型的输出。

3）LangSmith 是 LangChain 官方的监控和调试工具，强烈建议使用。LangSmith 可以记录 Agent 的每一步执行过程，帮助你分析问题、优化性能。对于生产环境的 Agent，监控和日志是必不可少的。

4）Agent 的部署方式有多种：可以部署为 API 服务供其他应用调用，可以开发 Web 界面供用户使用，可以集成到微信、钉钉等平台。要根据实际需求选择合适的部署方式。



### 学习资源

- [LangSmith 文档](https://docs.langchain.com/langsmith/home)：LangChain 官方的调试、评测和监控平台
- [Langfuse 官方文档](https://langfuse.com/docs)：开源的大模型可观测性平台，支持自部署
- [OWASP 大模型应用十大安全风险](https://genai.owasp.org/llm-top-10/)：AI 应用安全的权威参考，帮你识别提示词注入、越权调用等风险



## 阶段 6：项目实战（20-50 天，仅供参考）

### 学习目标

通过完整的项目实践，综合运用所学知识，积累 Agent 开发经验。



### 学习建议

1）开发一个完整的 Agent 应用。可以选择以下方向：智能客服 Agent（处理用户咨询，查询订单，提供帮助）、代码助手 Agent（生成代码，解释代码，修复 bug）、数据分析 Agent（查询数据库，生成图表，撰写报告）、内容创作 Agent（搜索资料，生成文章，优化内容）、个人助理 Agent（管理日程，发送邮件，提醒事项）。

2）项目要包含完整的功能：用户交互界面、多个工具集成、记忆系统、错误处理、日志监控。不要追求复杂度，重点是把一个场景做深做透。

3）关注用户体验。Agent 的响应速度、准确性、易用性都很重要。要收集用户反馈，不断优化 Prompt 和工具，提升 Agent 的能力。

4）建议将项目开源或写成技术博客。这不仅能帮助别人，也能作为你的作品展示给面试官。在简历上能展示一个完整的 Agent 项目，会大大提升你的竞争力。

5）可以参考鱼皮的 AI 项目教程，学习如何开发高质量的 AI 应用。鱼皮的 [项目实战教程](https://www.codefather.cn/post/1797431216467001345) 提供了很多实用的开发经验和技巧。



### 项目推荐

**鱼皮原创 Spring AI 技术栈项目：**

- ⭐ [AI 超级智能体项目](https://www.codefather.cn/course/1915010091721236482)：Spring Boot 3 + Spring AI，实战 AI 恋爱大师 + 拥有自主规划能力的超级智能体，涵盖 RAG、Tool Calling、MCP、AI 智能体等核心技术
- ⭐ [AI 爆款文章创作器](https://www.codefather.cn/course/2031299079576838146)：Spring Boot 3 + Spring AI Alibaba，5 个智能体协作完成从标题、大纲、正文到配图的创作流程，实战多智能体编排、StateGraph 工作流和人机协作（Human in the loop）

**鱼皮原创 Python 技术栈项目：**

- ⭐ [全能 AI 修图智能体](https://www.codefather.cn/course/2099386518517915649)：FastAPI + LangGraph + React，用自然语言描述修图需求，Agent 自动拆解成多步计划并调用 21 个编辑工具完成修图，实战智能体状态图、统一工具注册和人机协作
- [AI 智能 PPT 生成器](https://www.codefather.cn/course/2091823677833220098)：FastAPI + LangChain + LangGraph + React，实战结构化输出、LangGraph 自纠错工作流、异步任务编排和 SSE 实时进度推送

**鱼皮原创 LangChain4j 技术栈项目：**

- [AI 零代码应用生成平台](https://www.codefather.cn/course/1948291549923344386)：LangChain4j + LangGraph4j，实战 AI 智能体、工作流编排，微服务架构
- [智能面试刷题平台](https://www.codefather.cn/course/1826803928691945473)：LangChain4j，实战 AI 面试官、题目推荐、AI 评分
- [AI 答题应用平台](https://www.codefather.cn/course/1790274408835506178)：LangChain4j，实战 AI 应用开发、SSE 实时推送、RxJava 响应式编程
- [智能 BI 项目](https://www.codefather.cn/course/1790980531403927553)：LangChain4j + AI 图表生成，实战异步化 + 线程池 + RabbitMQ

**其他项目方向：**

- 智能客服 Agent
- 代码生成和审查 Agent
- SQL 查询助手 Agent
- 文档问答 Agent
- 自动化运营 Agent



### 学习资源

- ⭐ [鱼皮的 AI 项目教程合集](https://www.codefather.cn/post/1797431216467001345)：原创项目实战

