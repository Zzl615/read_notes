# Grep RAG 与传统向量 RAG：原理、对比与架构设计

> 核心观点：两类典型实现的差异主要体现在知识检索方式和检索过程的控制方式。检索机制与 Agent 控制是两个独立维度，可以自由组合。

## 1. 核心概念

**传统向量 RAG** 通常提前将文档切片、向量化并建立索引，在用户提问时通过语义检索获取相关内容。

**Grep RAG** 主要通过关键词、正则表达式、文件目录和按需读取原文来获取知识。在典型的 Agentic 实现中，Agent 动态决定搜索什么、读取什么，以及是否继续搜索。

严格来说，Grep RAG 仍然属于广义的 RAG：通过检索外部知识增强大模型生成。它可以不依赖向量检索，也不意味着完全替代其他 RAG 方案。

本文将 Grep RAG 用作 Grep-like Retrieval 的工程性统称；第 5 节中的 **GrepRAG** 则特指同名论文提出的方法。

### 1.1 传统向量 RAG：预处理与索引检索

```text
离线准备
原始文档 → 文档解析 → Chunk 切片 → Embedding → 向量索引

在线查询
用户 Query → Query 向量化 → Top-K 检索 → Rerank → LLM 生成答案
```

核心思路：**提前组织知识，让机器快速找到相关内容。**

### 1.2 Grep RAG：按需搜索与动态探索

```text
知识准备
原始文档 → 可搜索文本及结构 → 文件系统
（不强制切片、Embedding 或向量索引）

在线查询
用户 Query → Agent 分析问题 → Glob / Grep / Regex
                               ↓
                        Read 原始内容
                               ↓
                    判断证据是否充分
                     ├─ 否：调整搜索并继续读取
                     └─ 是：LLM 生成答案
```

核心思路：**为大模型提供主动搜索、阅读和探索知识的能力。**

这里比较的是典型实现。向量 RAG 同样可以由 Agent 动态控制，Grep RAG 也可以采用固定检索流程。

## 2. Grep、BM25、向量检索与 Agentic Search

| 技术 | 核心机制 | 主要能力 |
| --- | --- | --- |
| Grep | 字符串及正则匹配 | 精确定位 |
| BM25 | 通常基于倒排索引，按词频等信号计算相关性 | 大规模关键词召回和排序 |
| Dense Retrieval | 向量相似度 | 语义召回 |
| Agentic Search | LLM 动态调用搜索与读取工具 | 多步知识探索与检索调度 |

以“糖尿病肾病”为例：

- **Grep**：查找包含指定字符串或匹配正则的文本。
- **BM25**：根据分词、词频、逆文档频率等因素排序。
- **Dense Retrieval**：发现语义相关内容，即使原文使用其他表达。
- **Agentic Search**：根据已有结果决定是否扩展术语、读取章节或调用其他工具。

前三者属于检索机制，Agentic Search 属于组织和调度检索的方式，四者可以组合。

## 3. 核心技术对比

| 对比维度 | 传统向量 RAG | Grep RAG |
| --- | --- | --- |
| 检索原理 | 向量语义相似度 | 关键词、正则、文本匹配 |
| 文档切片 | 通常需要 | 不强制需要 |
| Embedding | 向量检索通道需要 | 纯词法方案不需要 |
| 向量数据库 | 需要向量索引，不一定是独立数据库 | 不需要向量索引 |
| 索引构建 | 提前构建 | 可直接搜索文件 |
| 查询理解 | Embedding、Query Rewrite，也可由 LLM 规划 | 可由 LLM 分析并扩展搜索词 |
| 检索次数 | 可固定，也可动态 | Agentic 实现通常动态多次 |
| 精确术语匹配 | 纯向量检索可能不足，可补充关键词检索 | 擅长精确匹配 |
| 同义词匹配 | 通常较有优势，取决于模型与领域 | 依赖查询扩展或词典 |
| 上下文完整性 | 依赖切片与扩展策略 | 可按需读取完整章节，仍需主动检查 |
| 数据更新 | 需要同步索引 | 可直接读取最新文件；解析副本仍需同步 |
| 小规模搜索 | 通常较快 | 通常较快 |
| 超大规模搜索 | 索引检索具有优势 | 全量扫描成本较高 |
| 在线延迟 | 固定流程下相对可控 | 受搜索轮数与读取量影响 |
| 离线处理成本 | 包含解析、向量化和索引维护 | 可减少向量化和索引维护成本 |
| 在线推理成本 | 固定流程下相对可控 | 多轮模型调用可能增加成本 |
| 可解释性 | 需记录召回、排序和引用链路 | 搜索词、路径和行号直观，仍需日志 |
| 典型应用 | 企业知识库、文档问答 | Coding Agent、文件分析 |

> 成本、速度和召回效果取决于语料、硬件、缓存、模型及实现方式，不能仅根据架构名称判断优劣。

## 4. 实例：医疗知识库中的检索流程

以下示例用于解释检索机制，不提供具体用药结论。

### 4.1 知识库结构与问题

```text
knowledge/
├── guidelines/
│   ├── diabetes_2025.md
│   ├── hypertension_2025.md
│   └── kidney_disease.md
├── drugs/
│   ├── metformin.md
│   └── insulin.md
└── hospital/
    ├── clinical_protocol.md
    └── prescription_policy.md
```

用户问题：

> 二甲双胍在肾功能不全患者中有哪些使用限制？

### 4.2 传统向量 RAG 的处理方式

离线阶段（伪代码）：

```python
documents = load_documents()
chunks = split_documents(documents)
vectors = embedding_model.encode(chunks)
vector_db.insert(vectors)
```

在线阶段（伪代码）：

```python
query_vector = embedding_model.encode(query)

chunks = vector_db.search(
    vector=query_vector,
    top_k=20,
)

chunks = reranker.rank(query, chunks)
answer = llm.generate(query, chunks)
```

假设召回以下内容：

| 排名 | 召回内容 | 示例相似度 |
| --- | --- | --- |
| 1 | 二甲双胍使用指南 | 0.94 |
| 2 | 肾功能不全用药限制 | 0.91 |
| 3 | 糖尿病药物治疗 | 0.87 |
| 4 | 肾功能评估标准 | 0.83 |
| 5 | 糖尿病并发症管理 | 0.79 |

这些数值仅为流程示意，不代表实际实验结果，也不代表医学结论正确的概率。

潜在问题：限制条件、表格和脚注可能分布在不同 Chunk 中。如果部分内容未被召回，交给 LLM 的证据就可能不完整。可通过父子块检索、章节扩展和原文读取等方式缓解。

### 4.3 Grep RAG 的处理方式

Agent 先提取核心概念：

```text
药物：二甲双胍
英文：Metformin
临床条件：肾功能不全
关联指标：eGFR
检索目标：禁忌证、使用限制、特殊人群
```

随后逐步搜索。以下为支持 `rg` 和 `sed` 的 Shell 环境中的示例命令：

```bash
# 第一次：定位药品相关内容
rg -n -i "二甲双胍|metformin" knowledge/

# 第二次：查找限制条件
rg -n "肾功能|eGFR|禁忌" knowledge/drugs/

# 第三次：读取命中位置前后各 10 行
rg -n -C 10 "eGFR" knowledge/drugs/metformin.md

# 第四次：读取对应章节范围
sed -n '80,160p' knowledge/drugs/metformin.md
```

如果原文引用其他医学指南，则继续定位指南并读取相应章节，检查限制条件、适用人群、单位和脚注，再整合证据。

典型循环：

```text
Search → Read → Reason → Search Again
搜索     阅读    判断      补充搜索
```

检索到关键词只是定位线索，最终仍需判断证据能否支持回答。

## 5. 为什么 Coding Agent 常用 Grep？

### 5.1 按需加载上下文

Anthropic 在 [Effective Context Engineering for AI Agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) 中介绍了 Just-in-time Retrieval：保留文件路径等轻量引用，通过工具在运行时加载相关内容。文中以 Claude Code 的 Glob、Grep 等能力为例，说明按需探索上下文的方式。

### 5.2 代码具有明确的结构和标识符

例如，定位类定义及其引用：

```bash
# 定位定义
rg "class KnowledgeBaseService"

# 搜索引用
rg "KnowledgeBaseService"
```

对于明确的符号和字符串，词法搜索可以直接定位目标，Embedding 未必带来额外收益。

### 5.3 代码变化频繁

向量检索通常需要维护更新链路：

```text
文件修改 → 检测变化 → 重新切片 → 重新 Embedding → 更新向量索引
```

Grep 可以直接搜索当前工作目录，减少向量索引维护工作。

### 5.4 文件结构支持逐步探索

```text
发现 API Router
    ↓
读取 Service
    ↓
搜索 Repository
    ↓
定位 ORM Model
    ↓
查看数据库迁移
    ↓
检查测试代码
```

Agent 可以沿调用链逐步补充上下文，而不局限于一次检索返回的片段。这种探索方式也可以与向量检索组合。

### 5.5 相关研究与结论边界

**GrepRAG（2026）**

[GrepRAG: An Empirical Study and Optimization of Grep-Like Retrieval for Code Completion](https://arxiv.org/abs/2601.23254) 研究仓库级代码补全中的轻量词法检索。论文报告，在 CrossCodeEval 上，相比最优对照基线，代码精确匹配（EM）取得 **7.04%–15.58% 的相对提升**。

该方法并非仅调用 grep，还加入了标识符加权重排序、结构感知去重等后处理。

**Is Grep All You Need?（2026）**

[Is Grep All You Need? How Agent Harnesses Reshape Agentic Search](https://arxiv.org/abs/2605.15184) 比较了长对话记忆任务中的 Grep 与向量检索，并考察 Agent 框架和工具结果呈现方式的影响。部分实验中 Grep 表现较好，结果受到框架、模型和工具调用方式影响。

**结论边界**：这些结果说明词法检索具有潜力，不能据此推导其在所有医疗、法律或企业知识库场景中都优于向量 RAG。

## 6. Grep RAG 的主要局限

### 6.1 不具备天然的语义匹配能力

用户可能提问：

> 老年人记忆力越来越差，可能与哪些疾病有关？

相关文档却使用以下术语：

```text
认知功能障碍
阿尔茨海默病
神经退行性疾病
轻度认知障碍
MCI
```

如果只搜索“记忆力越来越差”，就可能漏检。向量检索有机会根据语义召回相关内容；Grep 可通过 LLM 查询扩展或同义词词典补充，但扩展不完整仍会造成漏召回。

### 6.2 大规模全量扫描成本较高

假设知识库包含 100 万份文档、500 GB 可搜索文本，全量扫描与预构建索引的检索成本明显不同。

可通过文件分区、元数据路由、并行扫描及文本索引优化。随着规模增长，方案可能需要引入专业搜索引擎的能力。

### 6.3 多轮搜索增加在线成本

```text
LLM 分析问题
    → Grep 第一次 → Read 第一次
    → LLM 分析证据
    → Grep 第二次 → Read 第二次
    → LLM 判断证据
    → Grep 第三次
    → LLM 生成答案
```

省去离线 Embedding，并不必然降低总成本。多轮模型调用可能增加延迟、推理费用和搜索失败风险。

### 6.4 仍然需要文档智能处理

Grep 适合搜索 Markdown、JSON、TXT 和源代码等文本。

扫描 PDF、图片、复杂表格、公式、Word 和 Excel 仍需要解析、OCR、结构恢复和原文定位。

**Grep RAG 可以减少向量化和索引构建工作，但不能取代 Document Intelligence。**

## 7. 从检索流程到知识引擎

### 7.1 能力形态与组件职责

| 能力形态 | 主要流程 |
| --- | --- |
| Naive RAG | 固定召回 → 生成 |
| Advanced RAG | 混合召回 → Rerank → 生成 |
| Adaptive RAG | 按问题类型选择检索策略 |
| Agentic Search | 模型主动搜索、阅读和补充证据 |
| Knowledge Engine | 多种知识表达、动态检索、证据治理与验证 |

这些是能力形态的示意，不是必须逐级实施的技术路线。

传统 RAG 类似于为 LLM 提前准备参考资料；Grep RAG 则为其提供搜索目录、阅读文件和追踪引用的工具。生产系统可以同时具备这些能力。

各组件的职责可以概括为：

- **向量检索**：发现可能相关的知识。
- **Grep**：精确定位文本线索。
- **Document Explorer**：恢复完整上下文。
- **Agent**：组织检索过程。
- **Evidence Engine**：校验证据来源、适用性及结论支持度。

### 7.2 典型 Agentic Grep RAG 执行流程

下图将前述搜索与阅读循环扩展为包含权限、检索预算、证据验证和审计的执行流程。医疗知识库的混合检索设计见下一节。

```mermaid
flowchart TD
    A(["用户提交 Query"]) --> B["身份认证与权限校验"]
    B --> C["加载会话上下文与知识库范围"]
    C --> D["Agent 理解问题与识别检索目标"]

    D --> E["制定检索计划 Search Plan"]
    E --> F{"检索计划是否符合权限及工具策略"}

    F -->|否| X["拒绝越权操作或重新规划"]
    X --> E

    F -->|是| G["调用搜索工具"]

    subgraph SearchTools["Grep Search Tools"]
        G --> H1["Glob：发现目标文件"]
        G --> H2["Grep：关键词全文搜索"]
        G --> H3["Regex：正则表达式匹配"]
    end

    H1 --> I["合并搜索结果"]
    H2 --> I
    H3 --> I

    I --> J["分析命中片段与搜索结果"]
    J --> K{"是否找到足够的线索"}

    K -->|否| L["Agent 分析检索失败原因"]
    L --> M{"是否还有检索预算"}

    M -->|有| N["调整关键词、同义词、路径及搜索策略"]
    N --> G

    M -->|无| O["返回证据不足或请求澄清"]

    K -->|是| P["Read：读取原文及完整上下文"]

    P --> Q["提取段落、章节、表格及来源位置"]
    Q --> R["证据去重、结构化与关联"]

    R --> S{"证据是否完整且满足问题要求"}

    S -->|否| T["分析缺失证据与矛盾信息"]
    T --> M

    S -->|是| U["Evidence Verification"]

    U --> V{"证据是否通过验证"}

    V -->|否| W["补充检索、澄清或转人工"]
    W --> O

    V -->|是| Y["构建 Grounded Context"]
    Y --> Z["LLM 基于证据生成答案"]

    Z --> AA["Claim 级引用与事实验证"]
    AA --> AB{"最终答案是否通过验证"}

    AB -->|否| AC["有限修正或安全拒答"]
    AC --> O

    AB -->|是| AD["记录检索轨迹与数据血缘"]
    AD --> AE(["返回答案及证据引用"])

    O --> AF["记录失败原因与审计信息"]
```

## 8. 医疗知识库的架构设计思路

对于医疗知识库，可以保留混合检索能力，并引入受约束的 Agent 搜索与原文探索，形成 **Agentic Hybrid RAG**。这是一种待通过业务数据验证的架构方案。

### 8.1 智能混合检索架构

```text
用户 Query
    ↓
Query Understanding
（医学实体、意图、风险、上下文）
    ↓
Authorization + Retrieval Planner
    ↓
按需选择检索工具
    ├─ Dense Search：语义发现
    ├─ BM25 Search：关键词召回
    ├─ Grep / Regex：精确匹配
    ├─ Entity Search：医学实体查询
    ├─ Structured Search：结构化数据
    └─ Graph Search：医学关系
    ↓
候选融合与 Rerank
    ↓
Document Explorer
（章节、表格、脚注、关联文档）
    ↓
Evidence Engine
    ├─ 证据不足：补充搜索 / 请求澄清
    └─ 证据充分：生成 → 验证 → 引用
```

其中，Evidence Engine 指来源、版本、适用性、证据完整性及结论支持度等校验能力的工程组合，并非天然保证可靠性的单一组件。

### 8.2 值得重点研究的模块

- **Agentic Retrieval Planner**：识别问题类型、选择检索工具、制定搜索计划、发现证据缺口。
- **Document Explorer**：突破固定 Chunk 的边界，读取原始文档的章节、表格、脚注和引用关系。

保留 BM25、Embedding、Rerank 等能力，并补充上述模块，比单纯将 Milvus 替换为 Grep 更值得作为架构研究方向。

### 8.3 不同问题的检索策略

以下是检索路由的候选方案，实际选择需通过医疗语料评估：

| 业务问题 | 候选策略 |
| --- | --- |
| 模糊症状及自然语言描述 | Dense Retrieval |
| 精确药名、疾病编码 | BM25 + Grep + Entity |
| 医学指南中特定条款 | BM25 + Grep |
| 数值、单位、限制条件 | Regex 定位 + Structured Search 校验 |
| 完整药品说明书分析 | Document Read |
| 跨疾病、跨学科分析 | Hybrid + Multi-hop |
| 表格、脚注及引用核查 | Document Explorer |
| 多文档综合研究 | Agentic Hybrid RAG |

### 8.4 向 Retrieval Agent 提供受控工具

接口示意：

```python
class RetrievalTools:
    async def semantic_search(self, query, scope):
        ...

    async def keyword_search(self, query, scope):
        ...

    async def grep_search(self, pattern, scope):
        ...

    async def read_document(self, document_id, scope):
        ...

    async def read_section(self, section_id, scope):
        ...

    async def read_table(self, table_id, scope):
        ...

    async def entity_search(self, entity, scope):
        ...
```

`scope` 表示经过服务端授权的知识范围，权限应由服务端强制执行。生产环境中的 Agent 应通过受控接口搜索授权内容，避免直接在整个服务器文件系统中自由执行 Shell 命令。

### 8.5 通过消融实验验证收益

在相同语料、模型和权限范围下，对比纯向量、关键词、Grep 及其混合方案，并评估启用 Planner 和 Explorer 后的变化。

| 评估维度 | 关注问题 |
| --- | --- |
| 召回率 | 能否找到问题所需的证据？ |
| 证据完整率 | 是否保留限制条件、表格和脚注？ |
| 结论支持度 | 生成结论是否有原文依据？ |
| P95 延迟 | 多轮检索的尾部延迟是否可接受？ |
| 总成本 | 离线处理、索引维护和在线推理合计如何？ |

## 9. 参考资料

1. [GrepRAG: An Empirical Study and Optimization of Grep-Like Retrieval for Code Completion](https://arxiv.org/abs/2601.23254)，2026。
2. [Is Grep All You Need? How Agent Harnesses Reshape Agentic Search](https://arxiv.org/abs/2605.15184)，2026。
3. [Effective Context Engineering for AI Agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)，Anthropic，2025。

整理说明：根据提供的原文整理，清除网页图标残留，统一标题、表格和代码块格式，将架构示意转换为文本流程图，并补充可追溯的引用链接。
