# Context Engine：AI 医生系统的运行时上下文管理

> 核心观点：Memory 是系统长期保存的信息，Context 是系统当前拿来完成任务的信息。Context Engine 负责在每次推理之前，选择、验证和组织当前任务需要的工作上下文。

Context Engine（上下文引擎）是 AI 医生知识引擎架构中一个值得独立设计的核心模块。

它不只是管理聊天历史，也不只是管理 Memory。它真正负责的是：

**在每一次 AI 推理发生之前，从所有可用的信息源中，选择当前任务真正需要的信息，判断这些信息是否可信、是否适用、是否有权限使用，然后组织成模型能够正确理解的工作上下文。**

这里有一个重要区别：

> Memory 是系统长期保存的信息，Context 是系统当前拿来完成任务的信息。

两者高度相关，但不是一回事。

本笔记为工程架构设计建议；下文的分类、模块划分与公式用于设计讨论，不是统一行业标准，也不代表已经实现或验证的医疗生产系统。

关联笔记：[Grep RAG 与传统向量 RAG](./grep-rag-vs-traditional-rag.md)、[RAW-RAG 与 Memory Tax](./raw-rag-and-memory-tax.md)、[MeMo：Memory as a Model](./memo-memory-as-a-model.md)。

## 1. Context 和 Memory 到底有什么区别？

先用一个直观的例子。

假设一位医生正在使用 AI 医生系统。上午，他询问：

```text
患者 A 的糖尿病治疗有哪些注意事项？
```

系统获取了患者 A 的临床资料、相关指南和历史对话。下午，他又问：

```text
刚才提到的药物有哪些禁忌？
```

系统需要知道：

- 刚才讨论的是哪种药物？
- 当前讨论的是哪个患者？
- 使用的是哪一版药品说明书？
- 哪些临床信息仍然有效？
- 用户是否仍然具有访问该患者资料的权限？

这里实际上发生了两个不同的过程。

**Memory 负责记住之前发生过什么。**

**Context Engine 负责决定当前应该使用之前的哪些信息。**

如果下午医生切换到患者 B，那么系统即使记得患者 A 的所有历史信息，也不能自动将患者 A 的临床上下文带入患者 B 的问题。

这就是 Context 与 Memory 的本质区别。

### 1.1 用表格区分 Context 与 Memory

| 维度 | Context（上下文） | Memory（记忆） |
| --- | --- | --- |
| 本质 | 当前任务的工作信息集合 | 可供未来使用的持久化信息 |
| 生命周期 | 通常与当前任务、会话有关 | 跨任务、跨会话 |
| 主要目的 | 帮助模型完成当前推理 | 保存过去的信息供未来使用 |
| 数据来源 | 当前问题、历史、检索、工具、患者数据 | 对话记录、知识库、历史事件、模型参数 |
| 更新方式 | 随任务动态变化 | 通过写入、更新、删除、训练等改变 |
| 使用方式 | 组装后送入模型 | 需要时被检索或调用 |
| 权限要求 | 每次使用前都需要判断 | 存储及读取都需要授权 |
| 典型问题 | 这次应该给模型看什么？ | 哪些信息值得长期保存？ |

可以用两个概念公式理解：

$$
\mathrm{Memory} = \mathrm{Persistent\ Information}
$$

$$
\mathrm{Context}_t = \mathrm{Relevant\ Information\ Selected\ for\ Task}_t
$$

更准确地说，Context 是在**特定时刻、特定用户、特定任务和特定权限条件**下形成的动态工作集合。

### 1.2 Context 不是 Context Window

以下概念也需要区分：

| 概念 | 含义 |
| --- | --- |
| Context | 当前推理需要的信息 |
| Context Window | 模型一次能够接收的上下文容量 |
| Context Engineering | 如何选择、组织、排序、压缩上下文 |
| Context Management | 上下文的创建、继承、切换、失效及生命周期管理 |
| Context Engine | 负责上述能力的系统级引擎 |

例如，某个模型拥有 128K Token 的 Context Window，并不意味着应该把 128K Token 的历史对话全部塞进去。

真正的问题是：

- 哪些信息相关？
- 哪些信息已经过期？
- 哪些信息互相冲突？
- 哪些信息不能访问？
- 哪些信息必须优先呈现？
- 哪些信息应该保留原文？
- 哪些信息可以使用摘要？

这才是 Context Engineering 的核心。

## 2. Memory 实际上也不是单一概念

此前讨论 RAW-RAG、Grep RAG 和 MeMo 时，Memory 这个词实际上涉及了不同类型的记忆。

在 AI 医生系统中，可以将 Memory 按以下五类能力理解。

### 2.1 Episodic Memory：情景记忆

保存过去发生的事件和交互。

例如：医生曾经询问过患者 A 的某项检查结果。

### 2.2 Semantic Memory：语义记忆

保存从历史事件中归纳出的相对稳定事实。

例如：某个疾病的医学概念、某个术语的标准定义。

### 2.3 Procedural Memory：程序记忆

保存完成任务的方法和操作规则。

例如：某个医院规定的审核流程、经过批准的业务操作规范。

### 2.4 External Memory：外部记忆

保存在模型参数之外的知识和信息。

例如：RAW-RAG 使用的外部知识、医学文献库、经授权访问的患者临床记录。

### 2.5 Parametric Memory：参数化记忆

通过模型训练将知识编码到神经网络参数中。

例如：MeMo Memory Model。

### 2.6 分类边界与权威数据源

以上是适合工程设计的功能分类，**不是五种完全互斥的标准存储类型**。情景、语义、程序侧重信息的功能，外部、参数化侧重信息的载体，同一份信息可以同时落在不同维度上。

尤其是医学知识库与患者病历，不能简单混为普通 AI Memory：

- 医学指南是受治理的领域知识。
- 患者病历是具有权威来源的临床数据。
- 医生聊天历史是交互事件。
- MeMo 是参数化的派生知识。

它们具有不同的真实性、更新、授权和删除要求。

**最重要的原则：AI 对过去的记忆，不应该成为患者真实医疗数据的替代品。**

## 3. Context Engine 究竟应该做什么？

Context Engine 应作为独立的一级核心引擎进行设计。

它不负责自己保存所有知识，而是负责调度和管理当前任务所需的知识来源。可以将它理解为：

**Memory Engine 管理记忆，Knowledge Engine 管理知识，Retrieval Engine 负责寻找信息，Context Engine 负责决定哪些信息进入当前推理。**

这四类职责需要清楚分开；逻辑上的职责独立，不要求部署成四个独立服务。

### 3.1 四个引擎的职责边界

| 引擎 | 核心职责 | 核心问题 |
| --- | --- | --- |
| Knowledge Engine | 管理医学知识及版本 | 知识在哪里？ |
| Memory Engine | 保存历史事件和持久化记忆 | 过去发生过什么？ |
| Retrieval Engine | 从各种知识源找到信息 | 哪些内容可能相关？ |
| Context Engine | 选择、验证、组织当前信息 | 这次推理应该使用什么？ |

另外还有独立的 **Evidence Engine**，负责验证生成结论的证据是否成立。

Context Engine 不能取代 Evidence Engine。

**找到信息、决定使用信息、证明信息支持结论，是三个不同的工作。**

## 4. Context Engine 的内部架构：八个核心模块

八个模块组成完整的上下文生命周期。实际部署可以将多个模块放在同一个服务中。

```mermaid
flowchart TD
    A["Incoming Request：用户问题、会话 ID、任务信息"]
    A --> B["1. Context Resolver：身份、租户、会话、任务、患者绑定"]
    B --> C["2. Context Understanding：话题、指代、任务与切换判断"]
    C --> D["3. Context Retrieval：历史、Memory、患者数据、医学知识、工具结果"]
    D --> E["4. Context Validation：权限、时效、可信度、患者隔离与冲突"]
    E --> F["5. Context Selection：相关性、优先级、证据覆盖与去冗余"]
    F --> G["6. Context Assembly：排序、结构化、Token Budget 与压缩"]
    G --> H["7. Context Execution：交付工作上下文并协同模型与工具执行"]
    H --> I["8. Context Commit：选择性保存事件、摘要、记忆候选与审计快照"]
```

图中 Validation 是对候选信息的使用检查；并不意味着可以先越权获取数据，再在组装时过滤。Resolver 确定的授权范围也应约束 Retrieval。

下面逐个解释。

### 4.1 Context Resolver：确定当前任务是谁、属于谁

首先解析可信的身份与任务绑定信息：

```json
{
  "tenant_id": "tenant_001",
  "user_id": "doctor_001",
  "conversation_id": "conv_001",
  "session_id": "session_001",
  "patient_id": "patient_001",
  "encounter_id": "encounter_001",
  "task_id": "task_001"
}
```

这些 ID 不能全部由用户在 Prompt 中自由提供。必须通过可信身份系统和授权关系解析，尤其是 `patient_id` 和 `encounter_id`。

### 4.2 Context Understanding：理解上下文变化

这个模块解决四个问题：

- 当前问题是否延续上一个话题？
- 是否切换到新话题？
- 是否需要恢复之前的话题？
- 是否发生了患者或诊疗事件切换？

例如：

```text
问题 1：患者 A 的血糖控制情况如何？
问题 2：他的肾功能怎么样？
问题 3：另外一个患者呢？
问题 4：回到刚才患者 A 的问题。
```

系统需要维护不同 **Topic Frame**，而不是简单地将之前的消息全部拼接起来。

**Context Topic 状态管理：**

```text
Conversation：当前会话
    ├─ Topic A：患者 A · 糖尿病（历史话题）
    └─ Topic B：患者 B · 高血压（当前话题）

切换回 Topic A
    → 重新验证患者绑定
    → 重新验证授权
    → 重新检查临床数据时效性
    → 构建当前有效上下文，而非直接恢复旧 Prompt
```

这里有一个重要的医疗安全要求：

**患者切换必须使前一患者的临床上下文在当前推理中失效，不能因为话题恢复机制而意外继承另一个患者的资料。**

### 4.3 Context Retrieval：从不同 Memory 和知识源取信息

这里才会调用此前讨论的各类引擎与数据源。

| 数据源 | 取什么 |
| --- | --- |
| Conversation Store | 最近的对话消息 |
| Episodic Memory | 历史重要交互事件 |
| Semantic Memory | 已审核的稳定事实 |
| Medical Knowledge | 医学指南和文献 |
| Patient Data | 当前授权患者的临床记录 |
| RAW-RAG | 原文证据 |
| Grep Explorer | 精确文本及结构位置 |
| MeMo | 参数化知识提供的候选事实 |
| Tool Results | 当前任务中的工具执行结果 |

**这些数据源不是每次都全部调用。**

例如，普通医学概念查询不应该读取患者病历；患者个体化用药问题则需要先确认患者和诊疗上下文，再决定需要读取哪些临床数据。

### 4.4 Context Validation：验证信息能不能使用

这是医疗场景中最重要的模块之一，建议进行五种检查。

| 检查 | 示例 |
| --- | --- |
| Permission | 医生是否有权访问患者记录 |
| Temporal | 检查结果是否仍适用于当前任务 |
| Authority | 来源是否为经过审核的医学资料 |
| Consistency | 不同来源是否存在冲突 |
| Patient Binding | 该条临床信息是否属于当前患者 |

还有一个重要原则：

**Context 的可信度不能仅靠一个统一的相关性分数决定。**

例如，MeMo 提供的医学事实即使与问题高度相关，也不能自动获得与原始权威指南相同的证据等级。

### 4.5 Context Selection：决定什么信息值得进入上下文

假设系统找到：

- 20 条历史聊天消息。
- 8 条患者检查记录。
- 30 个医学 Chunk。
- 3 个 MeMo 结果。
- 5 个历史摘要。

不能将这些内容全部放入 Prompt。需要综合考虑：

$$
\mathrm{Priority}(c)
= \mathrm{Relevance}
+ \mathrm{Authority}
+ \mathrm{Freshness}
+ \mathrm{TaskImportance}
- \mathrm{Redundancy}
$$

这是一个初始设计模型，表达考虑因素，不代表可以直接将未经定义和归一化的不同分数相加。实际系统应按信息类型设置规则和权重。

**权限、患者隔离及医疗安全是硬约束，不能被相关性或其他排序分数覆盖。**

### 4.6 Context Assembly：组装最终工作上下文

建议使用明确的 **Context Schema**，而不是随意拼接字符串。

```json
{
  "context_id": "ctx_001",
  "task": {
    "intent": "medication_safety",
    "risk_level": "high"
  },
  "identity": {
    "tenant_id": "tenant_001",
    "actor_id": "doctor_001"
  },
  "conversation": {
    "topic_id": "topic_001",
    "summary": "当前讨论内容"
  },
  "patient_context": {
    "patient_ref": "patient_001",
    "encounter_ref": "encounter_001",
    "source_version": "clinical_v5"
  },
  "knowledge_context": {
    "release_id": "release_20261201",
    "evidence_ids": [
      "evidence_001",
      "evidence_002"
    ]
  },
  "memory_context": {
    "episodic_ids": [],
    "memo_model_version": "memo_v1"
  },
  "constraints": {
    "allow_patient_data": true,
    "require_citation": true,
    "require_claim_verification": true
  }
}
```

这是交给模型编排层的结构化输入，**不意味着全部字段都要原样发送给 LLM**。真正发送的内容仍需经过字段脱敏、Token Budget 和权限检查。

### 4.7 Context Execution：交付上下文并协同执行

向 Executive LLM 提供组装后的上下文，并协同管理工具调用过程中的上下文使用。

职责边界上，Context Engine 管理交付什么信息及信息如何随执行变化；具体推理与工具编排由 Reasoning Engine / AI Orchestration 协同完成。工具产生新结果后，也应按上下文使用规则验证和选择。

### 4.8 Context Commit：选择性写回与审计

选择性保存事件、更新摘要、创建记忆候选及审计快照。

Commit 不等于将全部 Context 写成长期记忆。哪些信息持久化、是否需要审核、如何保留来源，应由记忆和治理策略共同约束。

## 5. Context 和 Memory：动态供给与选择性写回

可以使用下面的模型理解，两者不宜简单视为固定的包含关系：

> **Memory → Context → Reasoning → Memory**

```mermaid
flowchart TD
    M["Memory Layer：情景、语义、程序、外部与参数化知识"]
    M -->|检索、选择、授权、验证| C["Context Layer：当前任务的工作信息集合"]
    Q["当前任务、患者权威数据、实时医学证据与工具结果"] --> C
    C -->|推理、生成、验证| R["Reasoning / Execution：LLM、Agent、工具执行"]
    R -->|选择性写回，而非全部保存| W["Memory Commit：新事件、经审核摘要与持久化记忆候选"]
    W --> M
```

- **Memory Layer**：长期保存的知识和历史信息。
- **Context Layer**：当前任务选出的工作信息，包括任务信息、历史上下文、患者数据、医学证据和工具结果。
- **Reasoning / Execution**：使用工作上下文进行推理、生成和工具执行。
- **Memory Commit**：根据策略选择哪些新信息可以进入长期存储。

这里有两个特别重要的结论。

**第一：Memory 不一定进入 Context。**

系统可以保存大量历史数据，但一次回答只需要其中很少一部分。

**第二：Context 不一定进入 Memory。**

模型本次调用使用的检索结果、临时计算和工具输出，不应该全部永久保存。

如果每次都将 Context 全部写入 Memory，就可能产生严重的信息污染、存储膨胀和错误记忆累积。

## 6. 是否需要独立的 Context Database？

不完全是。

**Context Engine 是一个逻辑能力，不一定需要独立数据库。** 建议按职责区分三类存储。

| 存储 | 职责 |
| --- | --- |
| Context State Store | 当前会话、Topic Frame、任务状态 |
| Memory Store | 跨会话历史及持久化记忆 |
| Context Snapshot Store | 历史推理时使用的信息快照 |

### 6.1 Context State Store

候选实现可以使用 PostgreSQL + Redis，具体取舍取决于持久化、并发和状态访问需求。

保存当前会话状态、活跃话题、患者绑定引用、上下文版本和任务状态。

### 6.2 Memory Store

候选实现包括 PostgreSQL、对象存储、搜索索引或专用 Memory 服务。

保存历史事件、经过审核的摘要及记忆索引。

### 6.3 Context Snapshot Store

保存某次回答使用的知识版本、证据 ID、上下文组成和配置版本，用于回放与审计。

**快照不一定要复制全部患者数据**，可以保存受控引用、版本号和哈希，避免制造另一份敏感数据副本。能否回放还取决于被引用版本是否按治理策略保留，以及回放时的授权条件。

## 7. Context Engine 如何处理长对话？

这是 Context Engine 最有实际价值的场景之一。

假设医生与系统持续讨论一个患者，产生了 200 轮对话：

- 简单截取最近 20 轮，可能丢失早期的重要临床信息。
- 直接摘要全部 200 轮，又可能丢失关键条件。

因此，建议采用分层上下文管理。

| 层级 | 内容 | 使用策略 |
| --- | --- | --- |
| L0 | 当前用户问题 | 始终进入 |
| L1 | 最近若干轮原始对话 | 优先保留 |
| L2 | 当前 Topic Summary | 按需加载 |
| L3 | 历史重要事件 | 通过 Memory 检索 |
| L4 | 患者权威临床数据 | 按需、授权加载 |
| L5 | 医学证据 | 根据任务实时检索 |
| L6 | 历史推理结果 | 仅作为参考，重新验证 |

这些层级表示信息职责，并不意味着每一层都必须加载，也不意味着 L1 的跨患者信息可以绕过隔离检查。

特别注意：

**患者的诊断、用药状态和检验结果，不能仅靠 L2 的摘要来维持。它们应该回到患者权威数据源获取当前状态。**

### 7.1 Context Compaction 不等于 Memory Consolidation

这是两个容易混淆的技术。

| 操作 | Context Compaction | Memory Consolidation |
| --- | --- | --- |
| 目标 | 减少当前上下文占用 | 整理长期记忆 |
| 作用范围 | 当前任务或会话 | 跨会话、长期 |
| 是否必须永久保存 | 不需要 | 通常需要 |
| 是否可能丢失细节 | 可能 | 可能 |
| 是否应保留原始来源 | 应保留引用 | 必须保留血缘 |
| 是否能替代原始数据 | 不能 | 不能 |

例如，Context Compaction 可以将 50 轮历史对话压缩为当前主题摘要，继续完成当前任务。

Memory Consolidation 则分析过去一段时间的交互，判断哪些内容应该成为长期记忆。

**两者不能直接共用同一套简单摘要 Prompt**：它们的目标、保留规则、来源要求和持久化策略不同。

## 8. 结合 MeMo，Context Engine 应该如何工作？

这是几条研究路线有价值的架构结合点。

**MeMo 不是 Context Engine，也不是 Memory Manager。它是 Context Engine 可以调用的一种参数化知识提供者。**

举个例子，医生问：

> 综合这几份指南，糖尿病患者合并慢性肾脏病时，需要重点考虑哪些治疗问题？

Context Engine 可以按以下流程协同各模块执行。

### 8.1 MeMo + Context Engine 联合执行

1. **Resolve：解析任务。** 确认医生身份、当前任务，以及是否绑定患者。
2. **Retrieve：获取候选信息。** 从医学知识库检索相关指南，按需调用 MeMo 发现跨文档关系。
3. **Validate：检查信息是否可用。** 检查 MeMo 返回的医学关系，是否能在当前有效原文中找到证据。
4. **Select：选择必要信息。** 选择适应证、禁忌证、特殊人群和指南差异等必要证据。
5. **Assemble：构建工作上下文。** 组装当前任务专用 Context，控制信息顺序和 Token Budget。
6. **Reason：综合回答。** Executive LLM 根据经过验证的 Context 完成推理与回答。
7. **Verify：验证输出。** 对每项医学结论执行 Claim 级引用与安全验证。
8. **Commit：选择性记录。** 保存必要执行记录，不自动将临时推理结果写入长期医学记忆。

可以看到：

- MeMo 负责提供候选知识。
- RAG 负责找原文。
- Evidence Engine 负责验证证据对结论的支持。
- Context Engine 决定哪些信息真正进入 Executive。

这体现了各技术模块之间的分工。MeMo 输出可以提供线索，但不能充当验证其自身回答的独立证据。

## 9. Context Engine 的独立评估体系

建议将其作为独立于 RAG 召回评估的一级测试模块，同时保留端到端联测。

| 指标 | 衡量内容 |
| --- | --- |
| Context Routing Accuracy | 是否选择正确话题和上下文来源 |
| Context Retrieval Recall | 是否找到必要历史信息 |
| Context Precision | 加入的上下文有多少真正相关 |
| Context Completeness | 是否遗漏关键条件 |
| Context Freshness | 是否错误继承过期信息 |
| Patient Isolation Accuracy | 是否正确隔离不同患者 |
| Context Collision Rate | 是否发生不同话题的信息混入 |
| Context Token Efficiency | Token 使用效率 |
| Context Assembly Latency | 上下文组装耗时 |
| Context Provenance Coverage | 上下文是否能够追溯来源 |

尤其需要增加四种专项测试：

1. 多患者连续切换。
2. 长对话中的历史话题恢复。
3. 患者临床状态发生变化。
4. 历史摘要与当前权威病历存在冲突。

**对于医疗系统，Patient Isolation Accuracy 和 Context Freshness 应作为上线硬门槛，而非普通优化指标。** 具体阈值、测试覆盖与失败处置需要在正式设计中定义，不能仅凭平均分判断是否可上线。

## 10. 架构调整：将 Context Engine 提升为一级核心引擎

此前架构已经包含：

- Knowledge Engine。
- Retrieval Engine。
- Evidence Engine。
- Memory Engine。
- AI Orchestration。

现在建议正式增加 Context Engine，并重新明确各自职责。

### 10.1 核心引擎体系

| 序号 | 引擎 | 核心职责 |
| --- | --- | --- |
| 1 | Knowledge Engine | 管理医学知识、版本及知识治理 |
| 2 | Memory Engine | 管理持久化记忆及其生命周期 |
| 3 | Retrieval Engine | 检索知识和历史信息 |
| 4 | Context Engine | 管理当前推理需要的信息 |
| 5 | Reasoning Engine | 组织模型推理和工具调用 |
| 6 | Evidence Engine | 验证结论与原始证据 |
| 7 | Safety Engine | 管理医疗风险、权限和安全策略 |
| 8 | Evaluation Engine | 评估和优化整个系统 |

这里是逻辑职责划分；Context Engine 使用 Safety Engine 等模块的策略与校验能力，并不自行替代这些策略的定义。

### 10.2 关键边界：选择信息，不自行定义医学事实

**Context Engine 负责决定当前推理使用什么信息，但不负责定义医学事实本身是否正确。**

医学事实的权威性来自经过治理的知识源，患者临床事实来自权威临床数据源。Context Engine 只能在这些约束下选择和组织信息。

这可以避免上下文管理系统逐渐演变为无所不包、无法审计的超级 Agent。

### 10.3 对几个概念的最终理解

- **Knowledge**：系统拥有什么专业知识。
- **Memory**：系统保存了哪些过去的信息。
- **Retrieval**：系统如何找到相关信息。
- **Context**：系统当前真正使用哪些信息。
- **Reasoning**：系统如何基于这些信息完成任务。
- **Evidence**：系统如何证明自己的结论。
- **Context Engine**：负责将上述信息组织成当前任务的正确工作环境。

**Context Engine 不是 Memory Engine 的另一个名字，而是整个 AI 系统的运行时信息管理中枢。**

对于下一代 AI 医生系统，建议将 Context Engine 与 Retrieval Engine、Evidence Engine 一起，作为重点设计的三个运行时核心引擎。

## 11. 下一步：形成正式技术设计

建议将 Context Engine 独立形成正式技术设计，重点落实：

1. Context Schema 和 Topic Frame 数据模型。
2. Context State Machine 及患者切换机制。
3. Episodic、Semantic、Procedural Memory 的接口。
4. Context Retrieval 与 Memory Retrieval 的协作。
5. Context Ranking、Token Budget 和 Compaction 算法。
6. Context Snapshot、审计和回放机制。
7. Context Engine API、数据库表和 Python 核心实现。
8. 多患者、多话题、长对话及过期信息的专项测试。

这将使此前的 RAG 架构进一步形成完整的运行时上下文管理体系。上述项目是后续设计工作清单，本笔记未实现相关服务、数据库或算法。

---

整理说明：根据提供原文整理，保留解释、患者切换示例、数据模型、评估项与设计边界，统一 Markdown 层级、表格和代码块，将模块关系转换为 Mermaid 流程图。补充的衔接说明用于明确授权前置、职责与部署分离，以及 Context Execution 和 Reasoning Engine 的协作。整理日期：2026 年 12 月 14 日。
