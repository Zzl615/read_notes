# Agent 框架选型与轻量 Runtime

围绕 Pi、Hermes Agent、LangGraph 和 LlamaIndex，比较不同抽象层的复用价值，并用 Crawler Agent 说明模型探索与确定性业务编排如何配合。讨论上下文供给时，可结合已有的 [Context Engine 笔记](../rag/context-engine.md)。

来源为共享对话中的技术讨论。 [《Agent 框架演进》](https://chatgpt.com/share/6b20779a-0cd8-83ec-997b-bb8540071e8f)

Pi、Hermes Agent、LangGraph 和 LlamaIndex 分别体现了 Agent 工程中的不同设计取向。

四个项目的目标、抽象层级和设计理念各有侧重，功能存在交集。

一种设计取向是将架构重点从通用框架转移到可控的运行时。

在运行时中心的设计中，模型可以决定探索步骤，运行时负责执行与约束。框架中心的设计通常由开发者提前声明更多流程。

随着模型原生能力增强，值得复用的抽象也在变化。LangChain、LangGraph 和 LlamaIndex 仍可为应用提供编排、状态或数据能力。

## 一、Pi、Hermes、LangGraph、LlamaIndex 的本质区别

这里的 Pi 指 Mario Zechner 发起的 Pi Coding Agent 及其底层 Agent Toolkit，Hermes 指 Nous Research 的 Hermes Agent，这里讨论的是 Agent 项目。

| 对比维度 | Pi | Hermes Agent | LangGraph | LlamaIndex |
|--------|--------|--------|--------|--------|
| 核心定位 | 极简 Agent Harness | 持续学习型 Agent Harness | 有状态 Agent 编排运行时 | 数据驱动的 AI 应用框架 |
| 主要语言 | TypeScript | Python | Python / TypeScript | Python / TypeScript |
| 核心思想 | 最小核心、按需扩展 | 自主执行、经验积累 | 状态管理、流程编排 | 数据连接、检索与生成 |
| 执行方式 | Agent Loop | Agent Loop | 状态图、节点与边 | Agent Loop / Event Workflow |
| 决策主体 | 主要由 LLM 决定 | 主要由 LLM 决定 | 开发者与 LLM 共同决定 | 开发者与 LLM 共同决定 |
| Skill | 扩展、按需加载 | 创建、复用、自主改进 | 可自行集成 | 可自行集成 |
| Memory | 会话与扩展机制 | 跨会话长期记忆 | 状态持久化与记忆机制 | 数据检索与记忆组件 |
| RAG | 按需接入 | 按需接入 | 按需接入 | 核心优势之一 |
| 典型场景 | Coding Agent、自定义 Agent | 长期运行的个人或通用 Agent | 企业级复杂工作流 | 知识库、文档智能、数据 Agent |

依据各项目的官方文档整理。

### 从架构层级上理解

| 架构关注点 | 典型职责和实例 |
| --- | --- |
| Agent Application | Coding、Research、Crawler、Assistant 等应用 |
| Agent Harness | Skills、Memory、Context、Tools。Pi Coding Agent 和 Hermes Agent 可作为实例 |
| Agent Runtime / Orchestration | Execution、State、Events、Lifecycle。LangGraph 可用于此类编排 |
| 可插拔能力、数据与基础设施 | LlamaIndex、RAG、MCP、Sandbox、Storage |
| 模型接口 | OpenAI、Claude、Gemini 或本地模型的 API |

这些职责存在交叉，LlamaIndex 也提供 Agent 和 Workflow。

这些能力可以组合使用，例如由自研 Runtime 执行任务，调用 LlamaIndex 完成检索，由 LangGraph 负责编排外围业务。

## 二、四个项目的核心职责

### 1. Pi：极简主义 Agent Runtime + Harness

Pi 将模型接口、执行循环、终端交互和 Coding Agent 分成独立组件，适合用来研究 Agent 的核心抽象。

主要模块包括：

| 模块 | 职责 |
|--------|--------|
| pi-ai | 统一不同厂商的 LLM API |
| pi-agent-core | Agent Loop、工具调用、状态管理 |
| pi-coding-agent | Coding Agent、会话、扩展和 Skill |
| pi-tui | 终端交互界面 |

以下是对话所用的四个经典默认工具。当前包名前缀和会话配置以官方文档为准。

- `read`：读取文件
- `write`：写入文件
- `edit`：修改文件
- `bash`：执行命令

其他能力可以通过扩展和 Skill 实现。

它的理念是：**与其在框架中预先实现大量复杂功能，不如给模型少量通用的基础能力，让模型自行组合这些能力。**

例如，完成一个代码分析任务，传统框架可能需要分别定义文件搜索工具、代码分析工具、Git 工具、测试工具。

而 Pi 可以让模型通过 Bash 和文件操作完成其中很多工作。

通用工具使新任务可以通过组合已有能力完成，核心 Runtime 可保持稳定。由于 Shell 和文件操作覆盖面较广，生产环境需要相应的执行隔离。

[Pi 源码](https://github.com/earendil-works/pi)、[Pi 官方文档](https://docs.pi.dev/latest)

### 2. Hermes：能够积累经验的 Agent

Hermes 和 Pi 都采用 Agent Loop 思路，但 Hermes 更关注 Agent 的长期运行与经验积累。

Hermes 的经验积累机制示意

例如第一次执行任务时：

```text
访问网站
分析页面结构
尝试不同工具
处理异常
完成任务
总结经验
生成 Skill
```

第二次执行类似任务时：

```text
加载已有 Skill
按照经验执行
遇到异常时重新探索
更新 Skill
```

Hermes 官方提供自主 Skill 创建、Skill 改进、跨会话检索、长期记忆等能力。

Hermes 通过外部记忆、Skill 和上下文积累经验，任务完成后的这类更新发生在模型参数之外。

**Pi 强调 Runtime 的极简和可扩展性，Hermes 强调 Agent 生命周期中的经验积累。**

Hermes 本身已经是功能比较丰富的 Agent 系统，并不能简单地归类为轻量级框架。

[Hermes Agent 源码](https://github.com/NousResearch/hermes-agent)

### 3. LangGraph：面向状态机的 Agent Runtime

LangGraph 更接近传统后端工程师熟悉的状态机和工作流引擎。

它的核心概念包括 State、Node、Edge、Conditional Edge、Checkpoint、Interrupt 和 Subgraph。

```mermaid
flowchart TD
    Start --> LLM["LLM Node"]
    LLM --> Decide{"是否调用工具"}
    Decide -->|是| Tool["Tool Node"]
    Tool --> LLM
    Decide -->|否| End["END"]
```

图中的循环可结合 State、Checkpoint、Streaming 与 Interrupt。

LangGraph 的主要贡献是运行控制与故障恢复，模型能力由所选模型及其配置决定。

例如金融、法律、医疗系统，需要人工审批、流程审计、异常恢复、长时间任务执行，这些都是 LangGraph 的优势所在。

LangGraph 是低层编排运行时，可以独立于 LangChain 使用，也可以承载由模型决定下一步的 Agent Loop。

LangChain 1.x 的 Agent 底层也是基于 LangGraph 实现的。

LangGraph 可以作为自研系统的可复用编排组件。

[LangGraph 官方文档](https://docs.langchain.com/oss/python/langgraph/overview)

### 4. LlamaIndex：面向数据和知识的 Agent 框架

LlamaIndex 的核心技术积累主要集中在数据层。

**Documents / PDF / Database / API**

Parsing / Chunking / Ingestion

Index / Vector Store / Metadata

Retrieval / Rerank / Query Engine

Agent / Workflow / LLM

它特别适合企业知识库、复杂文档解析、法律法规问答、结构化与非结构化数据混合检索、Citation 溯源等场景。

在数据与检索之外，LlamaIndex 的 Python 生态也提供 FunctionAgent、ReActAgent、CodeActAgent、AgentWorkflow 和事件驱动的 Workflow。具体接口可随版本变化。

对于以浏览器操作、代码执行和 Sandbox 调度为主的 Agent，可以按检索需求选择需要接入的 LlamaIndex 数据抽象。

---

[LlamaIndex Agent 文档](https://developers.llamaindex.ai/python/framework/understanding/agent/)

## 三、选择自研轻量 Runtime 的工程动因

以下七项是对话归纳的选型因素。其权重取决于任务形态、模型供应商和部署环境，全行业的采用率需要独立数据验证。

### 1. LLM 本身已经具备越来越强的任务编排能力

早期大模型能力较弱，需要开发者告诉它：

```text
先分类
再检索
再判断是否需要搜索
再调用工具
再生成答案
再检查结果
```

现在能力较强的模型可以自行判断很多步骤。

**传统 Workflow**

开发者预定义执行路径

**自主 Agent Loop**

模型动态决定执行路径

```text
用户目标 → LLM 决策 → 执行工具 → 将结果交回 LLM → 完成任务
```

过去很多由框架承担的任务规划、路由、工具选择和反思逻辑，现在可以交给 LLM。

Anthropic 在 2024 年发布的《Building Effective Agents》中，就已经提倡优先使用简单、可组合的模式，而不是一开始就采用复杂框架。

### 2. Agent Loop 本身没有想象中那么复杂

一个最基础的 Agent Runtime，核心逻辑可以用几十行 Python 表达：

```python
async def run_agent(messages, tools, max_steps=50):
    for step in range(max_steps):

        response = await llm.chat(
            messages=messages,
            tools=tools.schemas(),
        )

        messages.append(response.message)

        if not response.tool_calls:
            return response.content

        for call in response.tool_calls:
            result = await tools.execute(
                name=call.name,
                arguments=call.arguments,
            )

            messages.append({
                "role": "tool",
                "tool_call_id": call.id,
                "content": result,
            })

    raise RuntimeError("Max steps exceeded")
```

这是简化的伪代码，不包含完整生产级能力。

本质上就是：

```text
LLM → Tool Call → Execute → Observation → LLM
```

如果业务只需要这个循环，那么引入一套复杂的 Graph、Chain、Runnable 等抽象，可能并不会带来足够的收益。

生产运行时还要在工具调用循环外围提供以下工程能力。

| 模块 | 需要解决的问题 |
|--------|--------|
| Context Manager | 上下文裁剪、压缩、动态注入 |
| Tool Executor | 超时、并发、权限、参数校验 |
| Session Manager | 会话恢复、消息持久化 |
| Sandbox Manager | 环境隔离、资源限制 |
| Skill Manager | 发现、加载、更新、版本管理 |
| Event Bus | Streaming、事件分发 |
| Checkpoint | 中断恢复、幂等执行 |
| Observability | Trace、Token、Cost、Latency |
| Security | Prompt Injection、敏感信息、工具授权 |

Agent Loop 承担模型与工具的交互，表中能力共同决定系统在生产环境下的可运维性。

### 3. Context Engineering 正在成为 Agent 的核心竞争力

Prompt Engineering 关注提示本身的内容，Context Engineering 将设计范围扩展到每次模型调用所需的信息及其装配方式。

### 一次 LLM 请求的上下文组成

| 输入 | 内容 |
| --- | --- |
| System Prompt | Agent 角色与行为约束 |
| User Task | 当前任务和目标 |
| Memory | 历史经验与用户信息 |
| Skills | 按需加载的任务操作指南 |
| Tools | 工具定义与调用协议 |
| Observations | 历史工具调用结果 |
| Workspace State | 文件、浏览器和任务状态 |

Context Builder 按任务挑选上述输入，再组装本次 LLM 请求。

对于不同业务，Context 的构建方式差别很大。

Coding Agent、Crawler Agent、Research Agent、Customer Service Agent，需要加载的上下文完全不同。

包括什么时候压缩历史消息、什么时候丢弃工具结果、什么时候加载 Skill、什么时候启动 Sub Agent，都可能直接影响模型效果和 Token 成本。

Anthropic 的 Context Engineering 技术文章也强调动态检索、上下文压缩和外部笔记等机制。

自研 Runtime 的优势，是能够精确控制这些行为，而不必受到某个通用框架默认消息抽象的限制。

### 4. Skill + MCP 正在降低通用框架的集成价值

过去 LangChain 的一个重要价值，是提供大量模型、数据库、工具和第三方服务的适配器。

现在，生态正在形成更加标准化的能力接口。

| 过去的集成方式 | 新的集成方式 |
|--------|--------|
| Framework Tool Adapter | MCP / Native Tool Calling |
| 自定义 Prompt Chain | Agent Skill |
| 每个任务编写专用工具 | 通用工具 + Skill |
| 固定检索流程 | 按需检索与自主探索 |
| 框架内部状态 | 外部文件、会话存储、数据库 |

MCP 主要解决 Agent 如何接入工具和外部数据，Skill 主要解决 Agent 应该如何利用这些能力完成某类任务。

两者的职责不同。

```text
Agent Runtime
├── Skill：如何操作，提供操作经验与流程知识
└── MCP / Tools：可以做什么，接入浏览器、数据库和 API
LLM 根据任务动态组合两类能力。
```

当越来越多能力通过标准协议接入后，通用框架原本在集成方面的优势就会有所减弱，但不会完全消失。

### 5. Agent 越来越依赖真实的执行环境

早期的 Agent 更像一个增强版的 Chatbot。

现在的 Agent 更像一个能够操作计算机的智能进程。

它可能需要浏览器、Shell、Python Interpreter、文件系统、Docker、MicroVM、网络代理、对象存储和独立 Workspace。

这时系统最复杂的部分，已经不再是如何组织 Prompt，而是如何管理执行环境。

```text
Agent
  ├── Browser
  ├── Shell
  ├── Python
  ├── File System
  ├── Network
  └── Persistent Workspace
```

这些问题本质上更接近传统后端、云原生和分布式系统工程。

例如：

- 一个 Sandbox 运行失败后怎么恢复？
- Agent 被取消后，如何清理子进程？
- 浏览器上下文如何跨任务持久化？
- 文件如何同步到 S3？
- 多租户如何隔离？
- Agent 如何获得临时 IAM 凭证？
- 如何避免重复执行有副作用的工具？

通用 Agent 框架可以提供部分编排能力，但并不能直接替代业务自己的基础设施层。

### 6. 通用框架的抽象成本

对于生产环境来说，框架带来的问题可能包括：

| 问题 | 影响 |
|--------|--------|
| 多层抽象 | 调用链较长，排查困难 |
| Message 转换 | 新模型特性可能不能及时暴露 |
| 版本升级 | 业务代码受上游变更影响 |
| Streaming 封装 | 原生事件处理更加复杂 |
| 状态格式 | 与企业已有数据模型发生冲突 |
| 框架耦合 | 更换 SDK 或执行引擎成本增加 |

例如模型厂商发布了新的原生能力：

```text
Reasoning Event
Prompt Caching
Computer Use
Context Compaction
Native Tool Calling
```

直接使用官方 SDK，通常更容易第一时间接入。

通过通用框架，则可能需要等待框架适配，或者自己绕过部分抽象。

不过，这也取决于框架的实现质量。合理的抽象可以减少重复代码，框架本身并不必然造成明显的性能损耗。

### 7. AI Coding 降低了自研 Runtime 的成本

编码辅助会影响自研与接入通用框架之间的成本比较。

以前团队采用框架，很大程度上是为了减少开发工作量。

现在有 Claude Code、Codex 等 Coding Agent，团队可以更快实现和维护：

```text
Agent Loop
Tool Registry
Event Bus
Session Store
Model Adapter
Middleware
Skill Loader
Context Manager
```

过去为了避免重复造轮子而采用大型框架，现在部分团队宁愿维护一套规模可控、完全适合自己业务的代码。

这是一种工程成本结构的变化。不过，AI Coding 降低的是代码编写成本，并不会消除架构设计、安全测试和长期维护成本。

---

## 四、Crawler Agent 的工程背景

法律法规 Crawler Agent 的工作涉及探索、结果生产和执行环境管理，适合用于说明运行时中心的设计。

对话描述的项目能力包括以下几项。

- 使用 Playwright 探索不同法律法规网站。
- 使用独立 Sandbox 执行采集任务。
- 通过 Sub Agent 总结网站的采集经验。
- 生成按照 Domain 复用的 Skill。
- 将 Skill、Cookies、Browser Workspace 等持久化到 S3。
- 下游再生成 TT 和 Obligation。

这与 Hermes 的经验积累机制有很强的相似性。

### 应用参考架构

以下方案根据对话中的业务需求设计。现有源码实现需要结合项目另行核实。

```mermaid
flowchart TD
    Crawl["Crawler Agent：探索与采集"] --> Store["S3：Artifacts、Workspace、Skill Versions"]
    Crawl --> Learn["Skill Learning Agent：总结、验证、版本化"]
    Learn --> Store
    Store -->|按 Domain 加载 Skill| Crawl
    Store --> Flow["下游：Parsing → TT → Obligation → Citation"]
```

该项目的选型需要覆盖三条业务与工程闭环。

**执行闭环：** Agent 通过 Playwright、Shell 等工具执行任务，持续获取 Observation，直到完成采集。

**经验闭环：** 对成功的采集过程进行总结，生成 Skill，下次按 Domain 加载并复用；Skill 更新前进行测试、版本化和验证。

**基础设施闭环：** Sandbox 创建、Workspace 恢复、Artifact 持久化、任务异常恢复、资源释放。

Sandbox 与 S3 文件系统的技术调研属于执行环境闭环，为 Workspace 的持续使用提供基础。

---

## 五、轻量 Runtime 与确定性 Workflow

LangGraph 可以继续承载任务外围的状态管理与业务编排。

一种企业架构是 **外层确定性编排，内层自主 Agent 执行**。

Outer Workflow — 确定性控制

接收任务 / 参数校验

创建 Sandbox / 恢复 Workspace

**Inner Agent Runtime — 自主决策**

```text
LLM → Tool Call → Execute → Observation → LLM
```

动态规划、工具调用、Skill 加载、异常探索

结果验证 / Skill 审核

S3 持久化 / 数据入库 / 资源释放

外层可以使用 LangGraph、Temporal、AWS Step Functions，甚至自研任务调度系统。

内层则可以采用 Pi Agent Core、自研 Python Runtime、模型厂商的 Agent SDK，或者其他轻量级执行引擎。

核心原则是：

**确定性的事情交给代码，不确定性的事情交给模型。**

不要让模型决定是否需要执行必要的权限检查，也不要为了控制模型而把所有探索过程都写成固定的 Graph。

## 六、从 Chain Engineering 到 Harness Engineering

第一阶段 · 2022—2023

**Chain Engineering**

LangChain、Prompt Template、RAG、Chain，重点是把模型与业务系统连接起来。

---

第二阶段 · 2023—2025

**Workflow Engineering**

LangGraph、Multi-Agent、状态机，重点是复杂任务的编排和控制。

---

第三阶段 · 2025—2026

**Context Engineering**

Memory、Skill、MCP、动态上下文、上下文压缩，重点是给模型提供正确的信息和能力。

---

正在发展的方向

**Harness Engineering**

Agent Runtime、Sandbox、Execution Environment、Feedback Loop、Evaluation、持续运行与经验积累。

以上分期用于描述技术重心的变化。四种方向长期并存，时间范围是对话中的概念性归纳。

## 七、源码研究与实践路径

Python、Go 后端开发与 Sandbox、AWS 基础设施经验可延伸到 **Agent Runtime / Agent Infrastructure**，重点落在模型接口、运行控制和执行环境的衔接。

推荐的源码学习顺序：

| 优先级 | 学习对象 | 重点研究 |
|--------|--------|--------|
| P0 | Pi Agent Core | Agent Loop、事件机制、工具调用 |
| P0 | Hermes Agent | Skill、Memory、经验积累 |
| P0 | Agent Sandbox | 进程隔离、生命周期、Workspace |
| P1 | LangGraph | Checkpoint、状态管理、持久化执行 |
| P1 | 模型原生 SDK | Streaming、Tool Calling、Caching |
| P1 | MCP / Agent Skills | 能力发现、加载、权限管理 |
| P1 | Temporal | 长任务执行、故障恢复、幂等 |
| P2 | LlamaIndex | 数据解析、检索、Citation |

甚至可以用 Python 自己实现一套小型的 Agent Runtime：

```text
agent_runtime/
├── core/
│   ├── agent.py
│   ├── loop.py
│   ├── context.py
│   └── events.py
├── providers/
│   ├── openai.py
│   └── anthropic.py
├── tools/
│   ├── registry.py
│   ├── executor.py
│   └── mcp.py
├── skills/
│   ├── loader.py
│   ├── registry.py
│   └── version.py
├── memory/
├── session/
├── sandbox/
├── storage/
├── checkpoint/
├── middleware/
├── evaluation/
└── observability/
```

实现小型运行时可以验证框架 API 背后的模型、工具、会话和持久化协议。

## 总结

Pi、Hermes、LangGraph、LlamaIndex 代表了四个不同的技术关注点：

- **Pi：** 如何设计极简、透明、可扩展的 Agent 执行核心。
- **Hermes：** 如何让 Agent 持续运行并积累可复用经验。
- **LangGraph：** 如何让 Agent 和复杂业务流程可控、持久化、可恢复。
- **LlamaIndex：** 如何让 Agent 高效理解和利用外部数据。

目前确实存在向轻量级 Runtime 和自定义 Harness 演进的设计趋势，但尚不能据此断言整个行业都在抛弃 LangChain 或 LlamaIndex。

对话提出的一种生产系统组合如下。

**强大的 LLM + 精简的 Agent Loop + 可插拔的 Skills + 精细的 Context Engineering + 完善的执行基础设施 + 确定性的业务编排。**

轻量的是 Agent 核心，不是整个 Agent 系统。

而后端工程师的价值，恰恰就在于把这个看似简单的 Agent Loop，变成一个安全、稳定、可扩展、可观测、可恢复的生产级系统。
