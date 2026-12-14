# Agent Runtime 的五层与六层架构

从一次 Agent Run 的状态、工具调用和工作区入手，说明执行环境的工程影响、分层来源，以及执行平台的接口、部署和成本。

来源为共享对话中的技术讨论。 [《Agent 框架演进》](https://chatgpt.com/share/6b20779a-0cd8-83ec-997b-bb8540071e8f)

支持环境交互的 Agent 可以从提供信息扩展到执行完整任务，运行时需要承担相应的工程职责。

法律法规 Crawler Agent 用于说明浏览器、文件、脚本和跨运行状态怎样协同。

## 从 API 调用到有状态的执行环境

### 1. 早期 Agent：以 API 调用为中心

以分析某家公司的经营情况为例。

早期的 Agent 通常是这样的：

Agent 调用的工具可能是这样的：

```python
def search_company(company_name):
    return requests.get(SEARCH_API, ...)

def query_financial_data(company_id):
    return database.query(...)

def calculate_growth(revenue):
    return ...
```

这些工具都是开发人员提前写好的。

LLM 主要负责选择工具、生成参数、理解工具返回的数据，并最终生成答案。

这个时候，Agent Runtime 只需要解决：

- LLM API 调用
- Tool Calling
- Messages 管理
- 工具注册和执行
- 会话管理
- 流程编排

通常一个 FastAPI 服务，加上 LangChain 或 LangGraph，就能实现相当一部分功能。

Agent 不一定拥有自己独立的文件系统、操作系统环境或者工作空间。

### 2. 现在的 Agent：以执行环境为中心

假设还是分析一家公司的经营情况，但这次 Agent 可以自行操作计算机。

它可能会：

1. 打开浏览器访问公司官方网站。
2. 找到年度财务报告并下载 PDF。
3. 将 PDF 保存到自己的文件系统。
4. 编写 Python 脚本解析 PDF。
5. 使用 Pandas 分析财务数据。
6. 执行 Python 脚本。
7. 遇到报错后修改代码重新执行。
8. 生成 Excel、图表和分析报告。
9. 将最终文件上传到对象存储。

这里最大的区别在于：开发人员不需要提前实现 `parse_financial_report()`、`calculate_growth()`、`generate_excel()` 等所有业务工具。

Agent 可以通过少量基础工具，自己编写代码，完成之前没有被开发人员定义过的任务。

“智能进程”描述的是 Agent 作为任务执行单元的工作方式。

进程类比适用于整体 Agent 系统的生命周期、资源、环境、状态和权限。

## 执行环境、Workspace 与 Runtime

各项基础设施分别支持不同的执行能力，项目可按任务需要选择。

| 组件 | 作用 | 类比 |
|--------|--------|--------|
| Browser | 浏览网页、点击、下载文件 | 人使用 Chrome |
| Shell | 执行命令、启动程序 | 人使用终端 |
| Python Interpreter | 动态执行模型生成的代码 | 人运行 Python 脚本 |
| File System | 保存代码、数据、中间结果 | 人使用硬盘 |
| Docker | 提供隔离的运行环境 | 独立容器 |
| MicroVM | 提供虚拟机级执行隔离 | 独立虚拟电脑 |
| Network Proxy | 控制网络访问和出口 | 企业网络网关 |
| Object Storage | 持久化文件、Skill、Artifact | 云端硬盘 |
| Workspace | 保存当前任务的工作目录 | 项目文件夹 |

Docker 和 MicroVM 通常是可选择的隔离方案，而不是必须同时使用的组件。

Workspace、Sandbox 和 Agent Runtime 分别承担工作数据、计算隔离和运行控制职责。

### Workspace：Agent 的工作空间

例如，一个法律法规采集 Agent 的工作目录可能是：

```text
/workspace/
├── skills/
│   └── legislation.gov/
│       ├── SKILL.md
│       └── scripts/
├── browser/
│   └── storage_state.json
├── scripts/
│   └── crawler.py
├── downloads/
│   └── regulation.pdf
├── output/
│   └── regulations.json
└── logs/
    └── execution.log
```

Agent 在执行过程中不断读写这个目录。

第一次执行时生成的 Python 脚本，第二次执行时可以直接使用。

第一次保存的浏览器 Cookie，也可以在符合权限和有效期要求的情况下恢复使用。

这使得 Agent 不再仅仅依赖 Messages 保存状态。

### Sandbox：Agent 的执行环境

Workspace 是文件和数据，Sandbox 是使用这些文件和数据的计算环境。

Sandbox 内可以包含：

```text
Linux
├── Python
├── Node.js
├── Chromium
├── Playwright
├── Bash
├── Installed Packages
└── /workspace
```

Agent 生成的代码可以在 Sandbox 内运行，而不是直接运行在 FastAPI 主服务所在的服务器上。

这样即使 Agent 生成错误的代码，也可以限制其影响范围。

### Agent Runtime：负责管理整个执行过程

Runtime 负责调用模型、管理工具、调度 Sandbox、处理状态与任务生命周期。

**Agent Runtime**

大脑调度系统：模型调用、决策循环、权限、生命周期

**Sandbox**

Agent 的计算机

**Workspace**

文件、代码、Cookie、Skill、执行结果

**S3 / Persistent Storage**

Sandbox 销毁后仍然保留的数据

三个组件可用工作区、隔离执行环境和执行管理器来对应。

| 人类使用电脑 | Agent 系统 |
|--------|--------|
| 大脑 | LLM |
| 思考、行动、观察的过程 | Agent Loop |
| 操作与任务管理机制 | Agent Runtime |
| 电脑 | Sandbox |
| 应用程序 | Tools |
| 工作目录 | Workspace |
| 操作手册与经验 | Skills |
| 云盘 | S3 |

---

## 状态、生命周期和资源管理

运行时在模型调用与函数执行之外，需要协调有状态的计算环境。

### 1. 从 Function Calling 变成 Environment Interaction

传统的 Tool Calling：

```python
result = await tools["search"](keyword)
```

工具返回 JSON，Agent 继续执行。

现在的 Tool Calling：

```python
result = await sandbox.exec(
    command="python /workspace/crawler.py",
    timeout=300,
)
```

Runtime 需要考虑：

- Sandbox 是否已经启动？
- Python 环境是否可用？
- 命令是否有执行权限？
- 脚本是否超时？
- 如何获取 stdout 和 stderr？
- 脚本启动的子进程是否需要清理？
- 生成的文件保存在哪里？
- 执行失败后是否可以恢复？

原来执行一个工具只是调用一个函数，现在可能涉及一个远程计算环境的完整操作过程。

### 2. 从无状态工具变成有状态执行环境

有状态环境允许多个工具调用共享前一操作的结果。

传统工具往往相对独立：

```python
search("Singapore regulations")
search("UK regulations")
```

第二次调用不一定依赖第一次调用。

但是对于现在的 Agent：

```bash
# 第一次工具调用
mkdir -p /workspace/scripts

# 第二次工具调用
cd /workspace/scripts
# 写入 crawler.py

# 第三次工具调用
python /workspace/scripts/crawler.py

# 第四次工具调用
cat /workspace/output.json
```

这四次调用依赖同一个文件系统中的状态。

传统 Tool Calling

---

有状态的 Agent 执行

运行时需要明确这些实体。

```python
agent_id
session_id
run_id
sandbox_id
workspace_id
```

以及这些对象之间的关联关系。

Runtime 不仅要知道 Agent 说过什么，还要知道 Agent 当前的执行环境是什么状态。

### 3. Agent 的状态不再只有 Messages

传统 Agent 的状态可能是：

```python
class AgentState:
    messages: list
    current_step: int
    tool_results: list
```

现在的 Agent 可能需要：

```python
class AgentState:
    agent_id: str
    session_id: str
    run_id: str

    messages: list

    sandbox_id: str
    workspace_id: str
    workspace_uri: str

    skill_id: str
    skill_version: str

    browser_context_id: str

    artifacts: list
    checkpoint_id: str

    status: str
    token_usage: int
    execution_time: float
```

这只是概念性的示例，不代表所有字段都应该直接放进 AgentState，也可以拆分到不同的领域模型。

这里实际上存在多种状态：

| 状态类型 | 内容 | 可能的存储位置 |
|--------|--------|--------|
| Conversation State | Messages、Tool Calls | PostgreSQL |
| Execution State | 任务进度、当前步骤 | PostgreSQL / Redis |
| Environment State | Sandbox、进程、浏览器 | Sandbox Service |
| Workspace State | 代码、文件、下载结果 | 本地文件系统 / S3 |
| Knowledge State | Skills、Memory | S3 / Database |
| Checkpoint State | 恢复点 | Database / Object Storage |

这也是为什么简单地使用 LangGraph 的 State 和 Checkpoint，并不能解决全部问题。

LangGraph 可以保存 Agent 的逻辑状态，但不能仅靠保存 Messages，就自动恢复一个已经销毁的 Chromium 进程及其所有运行状态。

### 4. 必须管理 Agent 的生命周期

过去的 Agent 可以类似于一次 HTTP 请求：

```text
Request → LLM → Tools → Response
```

现在一个 Agent 任务可能持续几分钟甚至数小时。

| Run 阶段 | 主要工作 |
| --- | --- |
| PENDING | 任务进入队列 |
| PROVISIONING | 创建 Sandbox 并分配资源 |
| RESTORING | 恢复 Workspace 和 Skill |
| RUNNING | 执行 Agent Loop |
| PERSISTING | 持久化结果与 Checkpoint |
| COMPLETED | 释放执行环境 |

此外，还需要处理取消、超时、暂停、恢复、人工介入、心跳检测、孤儿进程清理、资源回收等情况。

这些实际上都是传统分布式系统的技术问题。

### 5. 必须建立资源和权限管理体系

仅接入搜索工具的 Agent 主要需要控制可调用的 API。

但当 Agent 拥有 Shell 时，它理论上可以执行大量不同操作。

因此 Runtime 必须控制：

| 资源 | 管理机制 |
|--------|--------|
| CPU | CPU Quota |
| Memory | Memory Limit |
| Disk | Disk Quota |
| Network | Egress Policy / Proxy |
| AWS 权限 | IAM / Temporary Credentials |
| 文件访问 | Workspace Isolation |
| 执行时间 | Timeout |
| 模型费用 | Token Budget |
| 并发数量 | Concurrency Limit |
| 工具权限 | Tool Policy |

文件访问权限由基础设施强制实施。System Prompt 可以描述预期行为并与权限策略配合。

模型负责决策，代码和基础设施负责强制执行安全边界。

---

## Crawler Agent 的跨运行工作区

Sandbox 与 S3 File System 的技术验证体现了执行环境与工作区持久化的配合。

假设有一个英国法律法规网站需要持续采集。

### 第一次执行

第一次运行比较复杂，因为 Agent 没有成熟的采集经验。

### 第二次执行

第二次运行可以复用之前的经验，从而有机会减少模型调用、Token 消耗以及执行时间。

注意这里的 Sandbox 可以是临时的，但 Agent 积累的经验和 Workspace 文件可以是持久的。

```mermaid
flowchart LR
    A["Sandbox A：首次探索并生成 Skill"] -->|保存| S3["S3：Skills、Scripts、Cookies、Artifacts"]
    S3 -->|加载| B["Sandbox B：恢复工作区并复用 Skill"]
    A --> AEnd["执行结束后销毁"]
    B --> BEnd["执行结束后销毁"]
```

S3 在此承担跨 Sandbox 生命周期的持久化存储。

存储内容包括采集结果、工作环境数据和可复用经验。

在 Sandbox 内直接调用 boto3、通过文件系统式挂载访问 S3、在本地工作区与 S3 之间同步，是三种可比较的集成方式。

不过，S3 本身不具备完整的 POSIX 文件系统语义，挂载和同步也不能直接等同于本地磁盘，需要考虑一致性、并发写入、文件锁、异常恢复等问题。

---

## 五层参考架构

五层参考架构按如下职责拆分生产级运行时。

**Layer 1：Agent Application**

业务应用层

**Layer 2：Agent Core**

智能决策层

**Layer 3：Execution Runtime**

执行控制层

**Layer 4：Sandbox Infrastructure**

计算环境层

**Layer 5：Platform Infrastructure**

基础设施层

Pi Agent Core 和 LangGraph 分别覆盖决策循环与执行编排中的部分能力。

而第四层和第五层，通常还需要企业自己的基础设施或者专业的 Sandbox 服务。

这些层也不一定要拆成五个独立微服务，可以根据实际业务规模合并部署。

## 运行时接口的变化

传统 Agent Runtime 的代码可能是这样的：

```python
class Agent:

    async def run(self, messages):

        while True:
            response = await self.llm.chat(
                messages=messages,
                tools=self.tools,
            )

            if not response.tool_calls:
                return response.content

            results = await self.execute_tools(
                response.tool_calls
            )

            messages.extend(results)
```

现代 Agent 系统的外层运行逻辑可能是这样的：

```python
class AgentRuntime:

    async def run(self, task):

        session = await self.session_manager.create(task)

        sandbox = await self.sandbox_manager.create(
            session_id=session.id,
        )

        try:
            workspace = await self.workspace_manager.restore(
                sandbox=sandbox,
                workspace_id=task.workspace_id,
            )

            skills = await self.skill_manager.load(
                domain=task.domain,
            )

            agent = self.agent_factory.create(
                sandbox=sandbox,
                workspace=workspace,
                skills=skills,
            )

            result = await agent.run(task.prompt)

            await self.result_validator.validate(result)

            await self.workspace_manager.persist(workspace)

            await self.session_manager.complete(
                session.id,
                result,
            )

            return result

        except Exception as exc:
            await self.session_manager.fail(
                session.id,
                str(exc),
            )
            raise

        finally:
            await self.sandbox_manager.destroy(sandbox.id)
```

这是用于说明职责变化的简化伪代码，生产实现还需要处理取消、创建失败、Checkpoint、失败时的文件保留策略、持久化重试以及资源清理失败等问题。

Agent Loop 在完整生产系统中只承担部分职责。

剩下的都是：

- Session 管理
- Sandbox 管理
- Workspace 管理
- Skill 管理
- 状态持久化
- 异常处理
- 生命周期管理
- 资源回收

这些恰恰是后端工程师擅长的工作。

## 执行核心与工程复杂度的分布

Pi、Hermes Agent 和 LangGraph 的技术定位与各自重点承担的执行职责有关。

| 对比维度 | 早期 Agent | 现代执行型 Agent |
|--------|--------|--------|
| 核心能力 | 信息检索与生成 | 自主操作和任务交付 |
| 工具 | 预定义业务函数 | 通用计算机操作工具 |
| 状态 | Messages | Messages + Environment |
| 执行环境 | 应用服务进程 | 独立 Sandbox |
| 持久化 | 聊天记录 | 文件、代码、Skill、Checkpoint |
| 执行周期 | 秒级为主 | 秒级到小时级 |
| 故障恢复 | 请求重试 | 环境与任务状态恢复 |
| 安全边界 | API 鉴权 | 计算资源与执行环境隔离 |
| 工程重点 | LLM 编排 | Runtime 与 Infrastructure |

当工程复杂度集中于执行环境、上下文、生命周期和持久化时，框架提供的循环可以只占系统的一小部分。

而最复杂、最有业务差异化的部分，通用框架又无法完全替代。

所以就出现了这样的设计理念：

> Agent Core 应该尽可能轻量，而 Agent Infrastructure 应该足够强大。

是否自研取决于哪些抽象需要由业务掌握，已有的模型、编排和执行基础设施仍可复用。

---

## 操作系统类比

操作系统中的进程和资源管理提供了对应的工程概念。

Agent Runtime 可以类比为面向智能任务的操作系统运行时。

| 操作系统概念 | Agent Runtime 概念 |
|--------|--------|
| Process | Agent Run |
| Process ID | Run ID |
| Process Context | Agent Context |
| System Call | Tool Call |
| Scheduler | Agent Task Scheduler |
| File System | Workspace |
| Access Control | Tool Permission / IAM |
| Process Isolation | Sandbox |
| Signal | Cancel / Interrupt |
| Process Snapshot | Checkpoint |
| Process Limit | Token / CPU / Memory Budget |
| Standard Output | Tool Observation |

此类比用于说明职责关系，操作系统仍负责进程、文件和资源等底层能力。

**LLM 提供智能，Agent Runtime 管理智能的执行过程，Sandbox 提供执行能力，Workspace 提供任务状态，基础设施保障整个系统的可靠性。**

结合 Crawler Agent、AWS Sandbox 与 S3 实践，可以进一步研究 **Agent Execution Runtime 和 Agent Infrastructure**。

研究重点包括任务生命周期与环境状态，LangChain 的 Chain 和 LangGraph 的 Node 可以作为相关抽象的实现案例。


## 分层架构的来源与先例

对话归纳的五层参考架构包含以下职责。

1. Agent Application（业务应用层）
2. Agent Core（智能决策层）
3. Execution Runtime（执行控制层）
4. Sandbox Infrastructure（计算环境层）
5. Platform Infrastructure（平台基础设施层）

该架构由 Agent 框架、Harness、云原生基础设施和操作系统设计综合而成，定位是用于比较系统职责的参考模型。

已有研究和产品设计分别提供了相关的分层先例。

### 业界与学术设计先例

以下案例涉及学术研究、开源软件和托管执行服务。

#### 1. AIOS：LLM Agent Operating System（2024）

学术研究 · 2024 年 3 月发布预印本，COLM 2025 发表

AIOS 提供了从进程、系统调用与共享资源角度理解 Agent Runtime 的研究案例。

AIOS 提出了三层架构，将 Agent 视为应用程序，将模型调度、上下文管理、内存管理、工具管理等能力抽象为 Kernel 层的系统能力。

#### AIOS 架构（简化示意）

**Application Layer**

AIOS SDK / System Calls

**Kernel Layer**

LLM Kernel / OS Kernel

**Hardware Layer**

它的核心思想是：多个 Agent 不应该各自重复实现资源调度、内存管理、模型调用和权限管理，而应该由统一的系统层提供服务。

这和传统操作系统的设计思想是一致的。

不过 AIOS 更偏向学术层面的 Agent OS 研究，与企业实际的 Sandbox、S3、微服务架构并不是完全对应的。

[AIOS 论文](https://arxiv.org/abs/2403.16971)

#### 2. OpenAI：Harness 与 Sandbox 分离

工业界 · 官方工程架构

对于 Crawler Agent，控制平面与执行环境的隔离是直接相关的设计先例。

OpenAI 在官方文档中明确将 Harness 定义为围绕模型的 **Control Plane（控制平面）**，负责 Agent Loop、模型调用、工具路由、审批、Tracing、恢复和运行状态管理。

Sandbox 则负责实际的计算与工具执行。

Agent Application

**Harness / Control Plane**

受控执行接口

**Sandbox / Execution Environment**

Persistent Storage

此处根据 OpenAI 官方文档概括控制面与执行环境的关系。

这种架构最重要的是：

- Harness 可以运行在可信的后端服务中。
- 模型生成的代码在隔离环境中执行。
- 控制平面持有任务状态和敏感的控制权限。
- Sandbox 只获得完成任务所必需的能力。
- 消息状态与 Workspace 状态可以独立管理。

该设计提供了分别建模 Execution Runtime 与 Sandbox Infrastructure 的依据。

OpenAI 的指南可作为后端执行边界的首读材料。

[OpenAI Sandbox Agents 指南](https://developers.openai.com/api/docs/guides/agents/sandboxes)

#### 3. LangChain：Deep Agents 的三层架构

工业界 · 开源框架架构

LangChain 自己也已经明确区分了 Agent Harness、Agent Abstraction 和 Agent Runtime。

Agent Application

**Deep Agents — Harness**

Skills、Memory、Subagents、Planning、Context Management、Filesystem Backend

**LangChain — Agent Abstraction**

Model、Tools、Middleware、Agent Loop

**LangGraph — Runtime**

State、Checkpoint、Streaming、Interrupt、Durable Execution

---

**Sandbox Backend**

Shell、Files、Code Execution

**Deployment**

Agent Server、Runs、Threads

根据 Deep Agents 官方架构文档整理，底部两项是相关执行与部署能力，并非严格的下层依赖。

官方源码文档明确指出：

| 组件 | 官方定位 |
|--------|--------|
| Deep Agents | Agent Harness |
| LangChain | Agent Abstraction |
| LangGraph | Runtime |

Deep Agents 并没有重新实现一套 Agent Runtime，而是在 LangChain 的 Agent 抽象之上增加 Middleware、Skill、Memory、Subagent 和可插拔 Backend，由 LangGraph 提供底层执行能力。

这个设计很值得研究，因为它说明 LangChain 团队本身也在进行职责分层，而不是继续把所有功能都塞进一个通用框架。

[Deep Agents 官方文档](https://docs.langchain.com/oss/python/deepagents/overview)

#### 4. Microsoft：Agent Loop、Workflow、Harness

工业界 · 2026 年 5 月 28 日

这是 Microsoft Principal Group Product Manager Shawn Henry 撰写的文章，专门讨论 Agent SDK 的分层设计。

Microsoft 明确提出了三个核心概念：

**Workflow**

业务流程、确定性编排、多 Agent 协作、人工审批

**Harness**

**Agent Loop**

LLM → Tool Call → Observation → LLM

Microsoft 三个核心概念之间的关系示意。

三类机制可以在同一应用中各司其职。

Agent Loop 提供自主执行能力，Workflow 提供结构化业务编排，Harness 提供上下文、工具、权限和其他运行时能力。

开发人员应根据业务需要选择合适的自主程度，而不是所有任务都设计成复杂工作流，也不是所有工作流都使用自主 Agent。

[Microsoft Agent Framework 分层设计](https://commandline.microsoft.com/agent-framework-layered-sdk-loops-workflows-harnesses/)

#### 5. AWS：Amazon Bedrock AgentCore

工业界 · 云原生 Agent 基础设施

AgentCore 提供了以独立基础设施服务承载 Agent 的实例。

AWS 把 Agent 所需要的生产级能力拆分成不同的基础设施服务：

Agent Application / Framework

**Amazon Bedrock AgentCore**

**Runtime / Managed Harness**

Agent 托管、执行、会话隔离

AWS Cloud Infrastructure

AgentCore 将托管 Harness 与底层 Runtime 区分，并提供 Memory、Gateway、Browser、Code Interpreter、Identity、Policy、Observability 和 Evaluations，分别覆盖记忆、工具接入、浏览器、代码执行、身份、行为约束、监控和质量评估。

这说明云厂商已经开始将 Agent Infrastructure 作为独立的基础设施产品来建设。

它和传统云服务的发展思路很相似：

以前开发 Web 应用需要自己搭建服务器、数据库、负载均衡和监控；现在开发 Agent，则可以逐步使用托管的 Runtime、Memory、Browser、Sandbox、Gateway 等服务。

[AgentCore Harness 与 Runtime](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/harness-vs-runtime.html)

#### 6. Anthropic：Effective Harnesses for Long-Running Agents

工业界 · Agent Harness 工程实践

Anthropic 从跨上下文窗口与跨会话完成长任务的角度讨论 Harness。

其设计包括初始化 Agent、后续执行 Agent、持久化进度文件、环境初始化脚本、Git 历史和跨会话状态传递。

Crawler Agent 将 Workspace 和 Skill 持久化到 S3，采用了类似的跨会话状态保留思路。

它们共同解决的问题是：**当模型上下文结束、Agent Session 结束，甚至执行环境被销毁后，如何让 Agent 在下一次运行时继续之前的工作。**

---

[Anthropic 长任务 Harness 实践](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)

### 五层参考架构与业界概念的映射

| 五层参考架构 | 对应的业界概念 |
|--------|--------|
| Agent Application | AIOS Application、业务 Agent |
| Agent Core | Pi Agent Core、LangChain Agent、Microsoft Agent Loop |
| Execution Runtime | LangGraph Runtime、OpenAI Harness Control Plane |
| Sandbox Infrastructure | OpenAI Sandbox、AgentCore Browser / Code Interpreter |
| Platform Infrastructure | AgentCore 托管服务、云原生基础设施 |

表中对应关系来自对话中的架构分析，各项目沿用自己的术语和边界。

尤其是 Harness 和 Runtime 两个术语，不同公司对其边界的定义并不完全一样。

### 四类设计来源

参考架构借鉴了四类已有的软件工程设计。

**操作系统设计**

进程、调度器、系统调用、资源管理、文件系统、权限隔离。

对应 Agent Run、Tool Call、Sandbox、Workspace。

---

**Kubernetes 与云原生设计**

Control Plane 与实际工作负载分离，控制逻辑与执行环境解耦。

对应 Agent Runtime 与 Sandbox Infrastructure。

---

**分层架构与六边形架构**

业务逻辑、核心抽象与外部基础设施解耦，使用接口和适配器替换底层实现。

对应 Model Adapter、Tool Interface、Sandbox Provider。

---

**分布式任务执行系统**

Task Queue、Worker、Retry、Checkpoint、Heartbeat、Durable Execution。

对应 Agent Lifecycle、Session、Run State 和故障恢复。

事实上，Agent Infrastructure 并不是所有技术都从零发明。

它更多是将传统软件工程、分布式系统和云原生技术，与 LLM 所特有的上下文管理、非确定性决策、Tool Calling 等机制结合起来。

### 从五层扩展到六层

在五层方案中，Agent Core 同时承载可复用循环和应用特定的行为策略。六层方案将后一项职责提取为 Harness。

同时，Agent Runtime 也容易与 Sandbox Runtime 混淆。

企业级通用平台可按 Application、Harness、Core、Execution Runtime、Execution Environment 和 Platform Infrastructure 六项职责组织。

六层参考架构描述逻辑职责。实际调用允许通过接口、回调或事件跨越相邻层。

此外，还有几项能力应该作为横切关注点贯穿所有层，而不是只归属于某一层：

- Security &amp; Governance：安全与治理
- Observability：可观测性
- Evaluation：Agent 效果评估
- Cost Management：资源及成本控制
- Multi-tenancy：多租户隔离

一个 Python Package 可以同时包含 Core、Harness 和 Execution Runtime。逻辑分层与部署拓扑可独立选择。

### Harness、Core、Runtime 与 Sandbox 的职责

Core、Harness、Runtime 和 Sandbox 的职责可以通过下表中的问题区分，Infrastructure 提供底层资源。

| 概念 | 核心问题 |
|--------|--------|
| Agent Core | Agent 怎么思考和行动？ |
| Agent Harness | 如何让模型获得更好的上下文、能力和行为约束？ |
| Agent Runtime | 如何让 Agent 的执行过程稳定、可控、可恢复？ |
| Sandbox | Agent 生成的操作在哪里安全执行？ |
| Infrastructure | 谁提供底层计算、存储、网络和资源？ |

举一个 Crawler Agent 的例子：

| 实际行为 | 所属职责 |
|--------|--------|
| LLM 判断下一步访问哪个网页 | Agent Core |
| 根据 Domain 加载对应 Skill | Harness |
| 自动压缩过长的历史消息 | Harness |
| 任务超时后取消 Agent Run | Runtime |
| Worker 崩溃后重新调度任务 | Runtime |
| 执行 Playwright 或 Python 脚本 | Sandbox |
| 保存浏览器 Cookie 和采集结果 | Workspace / Storage |
| S3 文件挂载、IAM 权限配置 | Infrastructure |
| 生成 TT、Obligation | Application |

在 Crawler Agent 实践中，Sandbox、S3、Workspace 和 IAM 分别参与执行环境、存储与权限治理。

---

### 原始资料阅读顺序

阅读顺序从执行边界开始，再进入源码结构、调度和长任务执行。

| 顺序 | 阅读资料 | 重点 |
|--------|--------|--------|
| 01 | [OpenAI Sandbox Agents 指南](https://developers.openai.com/api/docs/guides/agents/sandboxes) | Control Plane 与 Sandbox 分离 |
| 02 | [The Anatomy of an Agent Harness](https://www.langchain.com/blog/the-anatomy-of-an-agent-harness) | Harness 的组成 |
| 03 | [Deep Agents 官方文档](https://docs.langchain.com/oss/python/deepagents/overview) | 真实源码的架构分层 |
| 04 | [Microsoft Agent Framework 分层设计](https://commandline.microsoft.com/agent-framework-layered-sdk-loops-workflows-harnesses/) | Loop、Workflow、Harness |
| 05 | [AgentCore Harness 与 Runtime](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/harness-vs-runtime.html) | Agent 基础设施服务化 |
| 06 | [AIOS 论文](https://arxiv.org/abs/2403.16971) | Agent OS、资源管理与调度 |
| 07 | [Anthropic 长任务 Harness 实践](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) | 长任务、持久化和跨会话执行 |
| 08 | [Pi 源码](https://github.com/earendil-works/pi) | 轻量级 Agent Core 实现 |

结合后端与基础设施方向，可优先阅读前三项及 AWS AgentCore。

### 延伸研究方向

可持续跟踪的主题包括 Agent Harness、Agent Execution Runtime、Sandbox、Context Engineering、Durable Execution 与 Agent Infrastructure。

这些资料展示了模型决策、上下文与能力管理、执行控制、计算环境及基础设施的职责分离。各项目的命名和分层粒度仍有差异。

五层与六层参考架构可用于评审这些边界及其复用成本。


## 五层与六层架构下的执行平台

五层与六层架构均可用于构建 **Agent 执行平台（Agent Execution Platform）**。

它与 LangChain、LangGraph 这种开发框架的区别在于：框架主要帮助开发者构建 Agent，而执行平台不仅帮助开发者构建 Agent，还负责 Agent 的部署、运行、调度、隔离、状态管理、经验积累和资源管理。

产品化的 Agent 平台可以借鉴 Kubernetes 的控制面、调度和负载管理思想。

### 平台承载的应用类型

同一执行平台可以承载多种 Agent。

### General-purpose Agent Platform

通用 Agent 执行平台

---

Security · Governance · Observability · Evaluation · Cost Control

上层的不同 Agent 可以拥有完全不同的业务目标、Prompt、Skill、工具和执行策略，但共用底层的运行时和基础设施。

例如新开发一个 Research Agent 时，不需要重新实现 Sandbox 创建、模型适配、工具执行、SSE 流式输出、任务取消和 Workspace 持久化。

这些能力都可以由平台统一提供。

平台通过复用运行能力，将新增 Agent 的主要成本集中在业务任务定义上。

### 五层与六层的适用范围

两种架构的主要区别，是是否将 Agent Harness 和 Agent Core 独立出来。

**五层架构**

适合业务型 Agent 系统

---

业务相对明确、Agent 类型较少、研发团队规模有限。

**六层架构**

适合通用 Agent 平台

---

多个 Agent 应用、不同 Harness 策略、多团队共同使用。

| 对比维度 | 五层架构 | 六层架构 |
|--------|--------|--------|
| 系统定位 | 业务型 Agent 系统 | 通用 Agent 平台 |
| Core 与 Harness | 相对耦合 | 独立抽象 |
| 开发难度 | 较低 | 较高 |
| 扩展能力 | 较强 | 更强 |
| 定制成本 | 初期较低 | 初期较高 |
| 多 Agent 复用 | 部分复用 | 更细粒度复用 |
| 维护成本 | 相对较低 | 边界管理成本较高 |
| 典型用途 | Crawler、企业内部助手 | Agent PaaS、企业级 Agent 平台 |

五层与六层的选型取决于业务复杂度、策略差异和复用需求。

---

### 六层架构的接口与实现

#### Layer 1：Agent Application（业务应用层）

这一层负责定义 Agent 究竟要解决什么业务问题。

例如，平台支持通过配置定义不同的 Agent：

```yaml
agent:
  name: legal-crawler
  version: 1.0.0

  model:
    provider: anthropic
    name: configured-model

  harness:
    type: crawler-harness
    skills:
      - domain-crawler
      - pdf-extraction
      - result-validation

  tools:
    - browser
    - shell
    - read_file
    - write_file

  runtime:
    max_steps: 100
    timeout: 1800
    checkpoint: true

  environment:
    provider: microvm
    cpu: 2
    memory: 4096Mi

  workspace:
    persistent: true
    storage: s3
```

以上 YAML 用于说明参考配置协议。

通过这种方式，开发者定义一个新的 Agent，不一定需要修改底层 Runtime。

业务层主要包含 Agent Definition、业务 Prompt、任务输入输出 Schema、业务规则和结果验证规则。

---

#### Layer 2：Agent Harness（行为与能力层）

这一层决定 Agent 应该如何利用模型能力完成任务。

同样的 LLM、同样的 Agent Loop，使用不同的 Harness，可能产生完全不同的任务执行效果。

**Crawler Harness**

Domain Skill

Browser Context

采集结果验证

Skill Learning

**Coding Harness**

Repository Context

代码搜索

测试与检查

Git 状态管理

**Research Harness**

Search Strategy

Knowledge Retrieval

Citation

Subagents

Crawler、Coding 和 Research Harness 接入同一个 Shared Agent Core。

**Shared Agent Core**

同一套模型调用和 Agent Loop

Harness 可以采用插件或者 Middleware 的方式设计。

```python
class AgentHarness:

    async def before_run(self, context):
        pass

    async def build_context(self, context):
        pass

    async def before_model_call(self, context):
        pass

    async def after_model_call(self, response):
        pass

    async def before_tool_call(self, tool_call):
        pass

    async def after_tool_call(self, result):
        pass

    async def after_run(self, result):
        pass
```

Crawler Harness 可以实现：

```python
class CrawlerHarness(AgentHarness):

    async def before_run(self, context):
        await self.load_domain_skills(context)

    async def build_context(self, context):
        return await self.inject_browser_state(context)

    async def after_run(self, result):
        await self.validate_crawl_result(result)
        await self.propose_skill_update(result)
```

Coding Agent 则可以实现自己的 CodingHarness。

这样不会因为新增一个 Agent 业务，就去修改通用 Agent Loop。

**这一层是六层架构相对于五层架构最有价值的改进。**

Harness Hook 提供业务策略和行为定制。Runtime 与基础设施负责强制实施权限检查。

---

#### Layer 3：Agent Core（通用执行核心）

这一层应该尽量保持简单、稳定，与具体业务无关。

它不应该知道什么是法律法规、TT、Obligation，也不应该知道底层使用的是 Docker 还是 MicroVM。

核心接口可以设计为：

```python
class ModelProvider(Protocol):

    async def generate(
        self,
        messages,
        tools,
        options,
    ) -> ModelResponse:
        ...

class ToolExecutor(Protocol):

    async def execute(
        self,
        call: ToolCall,
        context: ExecutionContext,
    ) -> ToolResult:
        ...
```

不同的模型和工具执行方式，通过 Adapter 实现。

例如：

```text
ModelProvider
├── OpenAIProvider
├── AnthropicProvider
├── GeminiProvider
└── LocalModelProvider

ToolExecutor
├── LocalToolExecutor
├── RemoteToolExecutor
├── MCPToolExecutor
└── SandboxToolExecutor
```

这一层最终可以成为一个独立的 Python SDK，就像 Pi Agent Core 一样，作为平台的底层执行组件。

也可以直接复用成熟的现有 SDK，而不是必须自研。

---

#### Layer 4：Agent Execution Runtime（运行控制层）

这是整个平台最具有后端工程和分布式系统特征的一层。

Execution Runtime 负责 Agent 任务的可靠运行。

主要模块包括：

| 模块 | 职责 |
|--------|--------|
| Agent Registry | Agent 定义及版本管理 |
| Run Manager | 管理每次 Agent 执行实例 |
| Session Manager | 管理跨任务会话 |
| Scheduler | 任务排队、优先级和调度 |
| Worker Manager | 执行节点管理 |
| Checkpoint Manager | 任务恢复点管理 |
| Event Bus | 实时执行事件 |
| Budget Manager | Token、时间、资源预算 |
| Policy Manager | 权限与执行策略 |
| Lifecycle Manager | 启动、暂停、恢复、取消 |

例如，Agent 平台可以提供这样的 REST API：

```http
POST   /agents
GET    /agents/{agent_id}

POST   /runs
GET    /runs/{run_id}
POST   /runs/{run_id}/cancel
POST   /runs/{run_id}/resume
GET    /runs/{run_id}/events

GET    /sessions/{session_id}
GET    /runs/{run_id}/artifacts
```

业务系统不再直接调用底层 LLM，而是向 Agent Runtime 提交一个任务。

```json
{
  "agent": "legal-crawler",
  "input": {
    "url": "https://example.org/regulations"
  },
  "workspace_id": "legal-source-001",
  "timeout": 1800
}
```

Runtime 负责后续任务执行。

#### Agent Run 状态机

```mermaid
stateDiagram-v2
    [*] --> QUEUED
    QUEUED --> PROVISIONING
    PROVISIONING --> RUNNING
    RUNNING --> WAITING: 等待审批
    WAITING --> RUNNING: 审批后继续
    RUNNING --> FAILED: 异常
    FAILED --> QUEUED: 策略性重试
    RUNNING --> VALIDATING
    VALIDATING --> SUCCEEDED
```

生产实现还可纳入 `CANCELLED`、`TIMED_OUT` 与 `RECOVERING`。

如果把 Agent Core 类比为一个程序，那么 Execution Runtime 就类似于这个程序的调度、托管和运行管理系统。

---

#### Layer 5：Execution Environment（执行环境层）

这一层可以设计成独立的 Sandbox Service。

它不关心上层运行的是 Agent 还是普通程序，只负责提供隔离计算环境。

```python
class SandboxProvider(Protocol):

    async def create(self, config):
        ...

    async def execute(self, sandbox_id, command):
        ...

    async def read_file(self, sandbox_id, path):
        ...

    async def write_file(self, sandbox_id, path, data):
        ...

    async def snapshot(self, sandbox_id):
        ...

    async def destroy(self, sandbox_id):
        ...
```

Agent Execution Runtime

**Sandbox Provider Interface**

统一计算环境操作接口

执行环境将计算隔离、Workspace 和工具通道组合为可管理的工作环境。

上层 Agent 不需要关心计算环境的具体实现。

本地开发可以使用 Docker，生产环境可以使用 Kubernetes 或 MicroVM，也可以接入第三方 Sandbox Provider。

但是，这种抽象不可能完全消除不同环境的语义差异，例如 Snapshot、网络、文件挂载和进程恢复能力，各个 Provider 不一定都支持。

---

#### Layer 6：Platform Infrastructure（平台基础设施层）

这一层大量复用传统后端技术即可。

| 基础设施 | 用途 |
|--------|--------|
| PostgreSQL | Agent、Session、Run、版本等元数据 |
| Redis | 缓存、租约、临时状态 |
| Kafka / RabbitMQ / SQS | 异步任务与事件 |
| S3 | Workspace、Skill、Artifact |
| Kubernetes | 服务部署与计算资源管理 |
| IAM | 身份与资源访问权限 |
| OpenTelemetry | Trace、Metrics、Logs |
| Grafana | 系统监控和告警 |
| Secret Manager | 模型密钥与临时凭证 |

这一层不需要因为 Agent 的出现而重新发明一遍。

平台需要将计算、存储、调度和身份能力整合到 Agent 的运行流程中。

---

### 生产环境部署

逻辑分层和物理部署是两个不同的概念。

一种部署方案由 Control Plane、Agent Worker、Sandbox Service 和持久化基础设施组成，每个部署单元可承载多个逻辑层的职责。

```mermaid
flowchart TD
    Control["Control Plane"] --> Queue["Task Queue / Message Broker"]
    Queue --> Worker["Agent Worker：Harness、Core、模型和工具调度"]
    Worker --> Sandbox["Sandbox Service：工具与 Workspace"]
    Sandbox --> Infra["持久化基础设施"]
```

此图展示主要的任务链路。各服务还可直接访问数据库、LLM Provider、对象存储及监控服务。

部署需要满足以下要求。

Control Plane 可以独立于 Worker 扩容；Worker 执行 Agent Loop；Sandbox Service 管理实际计算环境；任务的持久化状态独立于具体 Worker。

例如一个 Worker 崩溃后，可以根据持久化的 Run State、Checkpoint 和 Workspace 状态，由另一个 Worker 尝试恢复任务。

故障恢复还需要处理工具副作用、幂等性、任务租约、重复消费和环境重建。

### 平台管理界面

它可以是一套类似下面这样的 Agent 管理平台。

界面包括 Overview、Agents、Runs、Skills 和 Sandboxes 五个入口，并规划展示 Run Volume。共享页保留了该图标题，未带出图表序列。原对话的概念数据为注册 Agent 6 个、活跃 Run 24 个、成功率 96.8%、活跃 Sandbox 18 个。

| Agent | Run 状态 | 耗时 |
| --- | --- | --- |
| Legal Crawler | Running | 4 分 21 秒 |
| Research Agent | Completed | 8 分 02 秒 |
| Coding Agent | Waiting | 12 分 16 秒 |
| Data Agent | Retrying | 1 分 35 秒 |

以上为产品设计示例，运行数据均为虚构。

平台还可以提供 Agent 配置管理、Skill 版本管理、执行轨迹查看、人工审批、Sandbox Terminal、Artifact 浏览、Token 消耗统计和效果评估。

最终，它可能成为企业内部所有 Agent 应用的统一运行底座。

---

### 复用、隔离和运行管理的收益

#### 1. Agent 业务与执行引擎解耦

以法律法规 Crawler Agent 为例。

未来公司如果想开发 Document Parsing Agent、Legal Research Agent、Compliance Analysis Agent，可以继续使用相同的 Runtime。

业务变化集中在 Application 和 Harness 层，而不需要重写底层基础设施。

#### 2. 可以独立替换各层技术

| 变化场景 | 主要影响层 |
|--------|--------|
| OpenAI 切换到 Claude | Model Adapter |
| 自研 Loop 切换到其他 SDK | Agent Core |
| 增加 Skill 学习能力 | Harness |
| 自研调度切换到 Temporal | Execution Runtime |
| Docker 切换到 MicroVM | Execution Environment |
| S3 切换到其他对象存储 | Infrastructure Adapter |
| 增加新的法律分析 Agent | Application / Harness |

这种隔离能够减少变更范围，但前提是各层接口设计合理，并且替代技术具备所需能力，并非一定可以做到无缝替换。

#### 3. 支持独立扩容

各组件的负载特征和资源需求不同。

对话用 1–5 的相对等级示意资源消耗。以下数值用于比较工作负载，实际部署需要测量。

| 组件 | CPU | 内存 | 网络 | 存储 |
| --- | ---: | ---: | ---: | ---: |
| Control Plane | 2 | 2 | 2 | 3 |
| Agent Worker | 3 | 3 | 5 | 4 |
| Browser Sandbox | 5 | 5 | 4 | 3 |
| Python Sandbox | 5 | 4 | 2 | 3 |
| Storage Service | 2 | 2 | 4 | 5 |

浏览器 Sandbox 可能需要大量内存，而 Control Plane 主要处理 API 和任务状态。

把它们分离后，就可以根据实际瓶颈独立扩容，而不是整个系统一起增加机器。

#### 4. 更容易建立安全边界

模型生成的代码只允许在 Sandbox 内执行。

Control Plane 可以保留数据库访问、任务管理和平台级权限，Sandbox 则只获得当前任务所需的权限。

这样可以减少模型生成代码、恶意网页 Prompt Injection、第三方 Skill 等带来的安全风险。

#### 5. 统一实现故障恢复

所有 Agent 都可以使用统一的任务状态、Retry Policy、Checkpoint、Workspace 恢复机制。

否则，每开发一个 Agent，都可能重复实现一遍任务中断和故障恢复逻辑。

#### 6. 统一实现可观测性

可以建立统一的 Trace 结构：

```text
Agent Run
├── Sandbox Provisioning
├── Workspace Restore
├── Harness Initialization
├── Agent Loop
│   ├── Model Call
│   │   ├── Input Tokens
│   │   ├── Output Tokens
│   │   └── Latency
│   ├── Tool Call
│   │   ├── Browser Navigation
│   │   └── Result
│   ├── Model Call
│   └── Tool Call
├── Result Validation
├── Workspace Persist
└── Sandbox Cleanup
```

这样既可以分析模型效果，也可以分析系统性能。

例如，一个 Agent 执行时间过长，到底是模型推理慢、Sandbox 启动慢、浏览器访问慢、S3 同步慢，还是 Agent 陷入重复调用工具的循环，都可以通过统一的 Trace 定位。

#### 7. 团队分工更清晰

| 团队 | 主要负责 |
|--------|--------|
| 产品与业务团队 | Application |
| AI / ML 工程师 | Harness、Context、Evaluation |
| Agent SDK 工程师 | Agent Core |
| 后端工程师 | Execution Runtime |
| 云原生 / DevOps 工程师 | Sandbox Infrastructure |
| Platform Engineering | 基础设施与平台治理 |

小团队可以由同一工程师承担多个层次的职责。

---

### 平台化的成本与风险

分层带来的复用收益需要覆盖接口、协作和部署成本。

#### 1. 容易陷入过度设计

如果公司目前只有一个 Crawler Agent，却一开始就设计：

```text
Agent Registry Service
Harness Service
Agent Core Service
Session Service
Scheduler Service
Sandbox Service
Skill Service
Memory Service
Checkpoint Service
```

那么可能业务功能还没开发完，就已经花费大量时间维护平台本身。

尤其是在 Agent 技术快速演进的阶段，今天设计的接口可能很快就不能满足明天的业务需求。

**过早抽象比适度的代码重复更加危险。**

#### 2. Agent Core 和 Harness 的边界很难划分

例如：

| 功能 | Core 还是 Harness？ |
|--------|--------|
| Context Compaction | 两者均可能 |
| Tool Selection | Core / Harness |
| Subagent Scheduling | Harness / Runtime |
| Memory Injection | Harness / Core |
| Tool Retry | Core / Runtime |
| Human Approval | Harness / Runtime |
| Tool Permission | Runtime / Sandbox |

这些模块并没有天然、唯一的归属。

例如 Context Compaction 如果依赖特定模型的原生能力，就可能涉及 Model Adapter；如果依赖业务语义，又可能属于 Harness。

强行把这些功能划分成完全独立的层，反而可能产生大量接口和跨层依赖。

#### 3. 通用化可能限制模型原生能力

以下统一接口用于说明模型能力抽象的取舍。

```python
llm.generate(messages, tools)
```

但是不同模型厂商的能力并不完全一致，包括原生 Computer Use、服务端工具、Prompt Cache、Context Compaction、Reasoning Event 等。

如果为了统一接口，只支持所有模型共有的最低能力集合，就可能丢失模型特有的优势。

所以，Model Adapter 不应该只是简单的统一抽象，还需要允许 Capability Detection 和 Provider-specific Extension。

#### 4. 分布式状态一致性变得复杂

跨组件的状态更新需要明确一致性和恢复协议。

假设一次 Agent Run 涉及：

```text
PostgreSQL：Run State
Redis：Worker Lease
S3：Workspace
Sandbox：运行中的进程
LLM Provider：模型调用状态
外部系统：工具执行副作用
```

如果 Worker 突然崩溃，可能发生：

#### 一次典型的故障场景

1. Agent 在 Sandbox 中执行采集脚本。
2. 脚本成功下载文件，并上传到 S3。
3. Runtime 尚未更新 PostgreSQL 的执行状态。
4. Worker 突然崩溃。
5. Scheduler 重新分配任务给另一个 Worker。
6. 新 Worker 不确定上一个工具调用是否已经成功。

---

**可能产生重复执行**

重复下载、重复入库、重复模型调用，或者覆盖已存在的文件。

可选机制包括 Idempotency Key、Run Attempt、Fencing Token、Checkpoint、Artifact Manifest 和状态对账。

因此，六层架构可以提供故障恢复的基础，但不会自动保证故障恢复是正确的。

#### 5. 性能和延迟可能增加

如果把每个逻辑层都部署为独立服务，一次 Tool Call 可能变成：

```text
Agent Worker
    → Tool Gateway
        → Sandbox Manager
            → Sandbox Server
                → Python Process
```

相对于进程内调用，会增加网络延迟、序列化开销和故障点。

尤其 Agent 一次任务可能调用几十次甚至上百次工具，这些额外开销可能不断累积。

所以 Core、Harness 和 Worker 内部的 Runtime 执行逻辑，通常可以放在同一个进程中。

#### 6. 通用平台的维护成本很高

维护平台意味着需要长期维护：

| 维护对象 | 复杂性 |
|--------|--------|
| Agent Definition | 版本兼容与迁移 |
| Skill Protocol | 安全、版本、依赖 |
| Model Adapter | 不同模型能力和 API 变化 |
| Sandbox Provider | 环境差异 |
| Checkpoint | 数据版本和恢复兼容性 |
| Tool Protocol | Schema、权限、执行结果 |
| Event Protocol | 事件兼容与消费机制 |
| Multi-tenancy | 数据和资源隔离 |

本来只是维护一个业务 Agent，最后可能变成维护一个内部 Agent Framework 和 Agent Cloud。

#### 7. 平台抽象可能降低业务创新速度

业务开发者如果每增加一个工具、一个 Skill 或一种 Agent 行为，都需要等待平台团队修改接口，那么平台反而会成为瓶颈。

好的 Agent Platform 应该提供 Extension Point，而不是要求所有功能都由平台团队开发。

---

### 单 Agent、多 Agent 和通用平台的选型

| 使用场景 | 影响选型的条件 |
| --- | --- |
| 单 Agent | 业务稳定、团队规模有限时，可将 Harness 与 Core 放在同一个模块。保留运行和环境接口仍有助于恢复任务。 |
| 多 Agent | 多种 Agent 共用 Core 与 Runtime、各自定制 Skill、上下文和验证策略时，独立 Harness 的收益更容易体现。 |
| 通用平台 | 多团队部署、租户隔离、资源治理和组件替换需求提升后，六层边界更容易明确责任，接口运营和维护成本也随之上升。 |

共享对话的交互比较以 5 分为满分。下表每格依次列出五层与六层得分，数值为对话中的定性判断。

| 维度 | 单 Agent | 多 Agent | 通用平台 |
| --- | --- | --- | --- |
| 初期开发效率 | 4 / 2 | 4 / 3 | 3 / 2 |
| 架构简单程度 | 4 / 2 | 4 / 3 | 3 / 3 |
| 能力复用 | 3 / 3 | 3 / 5 | 3 / 5 |
| 业务扩展性 | 2 / 5 | 3 / 5 | 3 / 5 |
| 可替换性 | 3 / 4 | 3 / 5 | 3 / 5 |
| 长期维护适应性 | 3 / 2 | 3 / 3 | 2 / 3 |

### 平台演进阶段

演进路线从已验证的业务需求开始，随后逐步抽象共享运行能力。

**阶段一：单体 Agent Runtime**

目标：验证业务可行性

Application + Harness + Core + Runtime

Sandbox + S3 + DB

实现 Agent Loop、工具调用、Sandbox、Workspace 和任务持久化。

---

**阶段二：模块化 Agent Runtime**

目标：降低业务与执行环境的耦合

形成清晰的 Python Package 边界，不急于拆分微服务。

---

**阶段三：多 Agent 执行平台**

目标：支持多个 Agent 业务

Shared Core + Runtime

独立 Harness，增加公共 Skill Registry、Run API 和调度体系。

---

**阶段四：Agent PaaS**

目标：平台化、自助化、规模化

增加多租户、资源配额、权限治理、成本管理、弹性扩容和统一评估。

这里最核心的思想是：**逻辑架构可以提前规划，物理架构应该随业务规模逐步演进。**

---

### 与 Kubernetes 的工程类比

Kubernetes 的部分控制面和资源管理概念可用于比较 Agent 平台设计。

| Kubernetes | Agent Platform |
|--------|--------|
| Pod Definition | Agent Definition |
| Pod Instance | Agent Run（概念类比） |
| API Server | Agent API Server |
| Scheduler | Agent Scheduler |
| Controller | Run Lifecycle Manager |
| Worker Node | Agent Worker |
| Container Runtime | Sandbox Provider |
| Persistent Volume | Persistent Workspace |
| Resource Quota | Token / CPU / Memory Budget |
| RBAC | Agent / Tool Permission |
| Namespace | Tenant / Project |
| Job / CronJob | Agent Task / Scheduled Run |
| Operator | Agent Lifecycle Controller |

甚至可以设计类似声明式的 Agent 配置：

```yaml
apiVersion: agents.example.com/v1
kind: Agent

metadata:
  name: legal-crawler

spec:
  harness: crawler-harness

  model:
    provider: anthropic

  environment:
    sandbox: microvm

  resources:
    cpu: 2
    memory: 4Gi

  budget:
    maxTokens: 200000
    maxDuration: 30m

  workspace:
    persistence: true

  retryPolicy:
    maxAttempts: 3
```

然后通过类似 Controller 的机制管理 Agent Run 的期望状态和实际状态。

不过，Agent 与普通容器最大的区别在于：**Agent 的执行路径具有非确定性。**

Kubernetes 主要管理计算工作负载，而 Agent Platform 不仅管理计算资源，还需要管理模型决策、上下文、Skill、工具执行副作用和任务质量。

因此，Agent Runtime 不能完全照搬 Kubernetes。

---

### 平台工程难点

以下维度用于评估各模块的工程复杂度。

| 工程能力 | 相对难度（满分 10，定性估计） |
| --- | ---: |
| 基础 Agent Loop | 2 |
| Model Adapter | 4 |
| Tool Registry | 3 |
| Skill Management | 6 |
| Context Engineering | 8 |
| Agent Evaluation | 9 |
| Sandbox Infrastructure | 9 |
| Distributed Runtime | 9 |
| Durable Execution | 10 |
| Security & Multi-tenancy | 10 |

模型和工具调用构成相对精简的执行核心。

平台的主要难点是同时支持多种长任务、故障恢复、跨用户数据隔离、资源与成本控制，以及业务结果质量。

这些问题才是 Agent Runtime 和 Agent Infrastructure 的核心技术壁垒。

### 架构判断

| 架构 | 最适合的目标 | 主要风险 |
|--------|--------|--------|
| 简单 Agent Loop | Demo、技术验证 | 缺少生产级能力 |
| 五层架构 | 生产级业务 Agent | 通用能力和业务行为存在一定耦合 |
| 六层架构 | 多 Agent 执行平台 | 过度抽象、维护成本上升 |
| 分布式 Agent Platform | 企业级 Agent PaaS | 分布式一致性、治理和运营复杂度 |

该方向涉及 Python、Go、Docker、Kubernetes、CI/CD、微服务和大模型平台，也可以通过 Crawler Agent、Sandbox、S3 与 IAM 的现有工作开展验证。

后端工程能力在此对应接口、调度、持久化、执行隔离和治理等职责。

从零实现可以采用以下演进顺序。

**六层逻辑架构 + 模块化单体 Core/Harness + 独立 Sandbox Service + 可逐步分布式化的 Execution Runtime。**

先保证业务可用，再逐步平台化，而不是直接开发一套大而全的通用框架。

架构目标集中在三个方面。

**Agent 行为可以定制，Agent 执行可以复用，Agent 基础设施可以规模化。**
