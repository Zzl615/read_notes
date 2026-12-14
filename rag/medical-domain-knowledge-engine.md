# 重新定义下一代 AI 医生知识引擎

> 推荐路线：**Raw-first + Hybrid Retrieval + Evidence-first**。
>
> 以原始证据为基础，让多种知识表示并存，通过受约束的检索、上下文组织、推理与证据验证，构建可追溯、可评估、可治理的医学领域知识引擎。

本笔记是一份架构蓝图与研发实验方案，覆盖产品定位、核心模块、E00–E11 对照、数据集、评估、资源、排期与生产决策。文中优先级、参数范围和验收门槛是研发建议，不是已经取得的实验结果或行业认证标准。

关联笔记：[RAW-RAG 与 Memory Tax](./raw-rag-and-memory-tax.md)、[Grep RAG](./grep-rag-vs-traditional-rag.md)、[MeMo](./memo-memory-as-a-model.md)、[Context Engine](./context-engine.md)。

## 1. 重新定义下一代 AI 医生知识引擎

### 1.1 先确定系统究竟要成为哪一种产品

建议正式将系统定位为：

**Medical Domain Knowledge Engine（医学领域知识引擎）**

而不只是 Medical RAG Platform。

两者有很大区别。普通 RAG Platform 的核心职责是：

- 文档接入。
- 文档切片。
- 向量化。
- 相似度检索。
- 大模型生成。

医学领域知识引擎还必须解决：

- 医学知识从哪里来，是否可信。
- 不同版本的医学知识是否存在冲突。
- 某项结论适用于什么患者。
- 不同文档之间如何建立关联。
- 模型是否真正理解了证据。
- 结论能否追溯到原文。
- 知识更新后，旧结论是否还可以使用。
- 患者信息是否在整个过程中受到隔离。

这意味着，不应把所有技术都放进一个 RAG Pipeline，而应建设具有独立知识存储、检索、推理、证据与治理能力的系统。

### 1.2 核心设计：五种知识表示，三个执行引擎

**Next-Generation Medical Knowledge Engine：原始证据为基础，多种知识表示并存，执行过程可控。**

```mermaid
flowchart TD
    subgraph K["Knowledge Representation Layer：五种知识表示"]
        K1["Raw Evidence：原始文档、病历、表格"]
        K2["Lexical Index：BM25、精确术语；Grep 访问能力"]
        K3["Semantic Index：Embedding、向量检索"]
        K4["Structured Knowledge：FHIR、医学实体、规则"]
        K5["Parametric Memory：MeMo 专用记忆模型"]
    end
    K --> C["Context Engine：运行时信息选择、授权检查与组装"]
    C --> E["Three Execution Engines：Retrieval / Reasoning / Evidence"]
    E --> A["AI Doctor Application：医学问答、循证查询、辅助分析、患者教育、医生工作流"]
    G["Medical Safety & Governance：租户授权、患者隔离、医学有效性、风险控制、版本管理"]
    G -.-> K
    G -.-> C
    G -.-> E
    G -.-> A
```

五种知识表示各有分工：

| 知识表示 | 主要职责 | 是否为事实源 |
| --- | --- | --- |
| Raw Evidence | 保留原始事实及来源 | 是，但来源仍需审核，原始不自动等于正确 |
| Lexical Index | 精确词汇匹配 | 否 |
| Semantic Index | 语义发现 | 否 |
| Structured Knowledge | 标准实体、关系及规则 | 经审核且具备来源与版本的业务事实可作为结构化事实源 |
| Parametric Memory | 跨文档知识内化 | 否，属于派生知识 |

Grep 是词法搜索工具，不一定建立索引；这里将其列在词法访问能力中，不将它与 BM25 的索引机制等同。

其中最重要的架构原则是：

**不同知识表示可以互相补充，但不能互相冒充。**

例如，MeMo 可以帮助发现某个医学关系，却不能仅凭模型记忆证明这个关系来自哪一版临床指南。

### 1.3 整体执行架构

```mermaid
flowchart TD
    A["Doctor / Patient / Hospital API"] --> B["Identity + Tenant + Patient Context + Authorization"]
    B --> C["Medical Query Understanding：意图、疾病、药物、患者、时间、风险、缺失信息"]
    C --> D["Retrieval & Reasoning Planner"]
    D --> R1["RAW-RAG：Dense + Rerank + 原文扩展"]
    D --> R2["Grep Explorer：关键词、正则、章节探索"]
    D --> R3["Structured Retrieval：FHIR、SQL、医学规则"]
    D --> R4["MeMo Memory：候选关系与知识综合"]
    R1 --> E["Evidence Assembly & Verification：原文回溯、版本、适用性、冲突、完整性"]
    R2 --> E
    R3 --> E
    R4 -->|候选知识必须回到原文核验| E
    E --> X["Context Engine：选择并组装本次推理上下文"]
    X --> F["Executive LLM：Claim Generation"]
    F --> G["Final Safety Gate + Claim Verification"]
    G --> H["回答 / 澄清 / 拒答 / 转人工"]
```

按问题类型和风险动态选择知识路径，不要求每次请求都调用全部引擎。

这套架构的关键特点是：MeMo、RAW-RAG 与 Grep 不再是三个相互竞争的整体系统，而是能够被统一调度的知识访问能力。

但患者实时病历、临床决策规则与公共医学知识仍需分离管理。不能因为架构统一，就将不同安全等级的数据放进同一个模型或索引空间。

### 1.4 与 Context Engine 及其他核心引擎的衔接

这里的“三个执行引擎”强调搜索、推理和证据验证三类执行职责，不替代前一篇笔记中的完整核心引擎体系。

Context Engine 贯穿任务解析、信息选择、患者与话题切换、上下文组装和审计写回；Knowledge、Memory、Safety 与 Evaluation 等能力仍分别承担长期管理、策略与评估职责。

同样，下文“五大核心引擎”是本方案重点展开的五个建设模块，不是对所有运行时引擎的穷举。职责独立也不要求部署成独立服务。

## 2. 五大核心模块的详细设计

### 2.1 Raw Evidence Engine：原始证据引擎

**最高优先级：P0。** 它是系统的知识事实底座。

#### 职责（What）

保存原始医学文档、结构化记录及其完整来源信息。

#### 实现路径（How）

```text
Original Source
    ↓
Immutable Object Storage
    ↓
Document IR
    ↓
Paragraph / Table / Cell / Footnote
    ↓
Evidence Anchor
    ↓
Versioned Knowledge Release
```

这里的 Immutable 表示避免无记录地覆盖历史版本；删除、撤回和保留策略仍需受治理控制，不能理解为所有数据都永久不可删除。

核心实体：

```text
SourceDocument
DocumentVersion
ParseArtifact
DocumentElement
SourceAnchor
ChunkVersion
EvidenceSpan
KnowledgeRelease
```

每个派生对象都必须保存或通过受控关联解析以下信息：

- 来源文档 ID。
- 来源版本 ID。
- 原始文件 Hash。
- 解析器及版本。
- 解析配置。
- 页码及坐标。
- 父级章节。
- 原文字符范围。
- 生效及失效状态。

页码、坐标等字段应按来源类型适用；结构化资源也要有对应的资源版本与定位信息。

#### 为什么采用这种设计？

RAW-RAG 的研究表明，在所测试的部分长历史问答任务中，保留原始证据比过早转换成摘要或原子事实更有优势。医疗知识还需进一步保证原文可追溯。

该研究启发不能直接视为医疗生产验证，参见 [RAW-RAG 笔记](./raw-rag-and-memory-tax.md)。

#### 主要失败场景

- PDF 解析丢失表格条件。
- OCR 错误改变数值。
- 脚注未关联。
- 版本覆盖导致历史证据不可回放。
- 解析结果与原文位置不一致。

#### 验收

原文定位准确率、关键医学字段提取准确率、跨页表格完整率、历史版本回放成功率。

### 2.2 Retrieval Engine：混合检索引擎

**最高优先级：P0。**

初始采用：

```text
Dense Retrieval + BM25 + Medical Entity Retrieval
    ↓
RRF Fusion
    ↓
Cross-Encoder Rerank
    ↓
Parent / Source Expansion
```

建议使用统一 Retriever 接口，避免将搜索算法绑定到某个数据库。以下为接口流程示意，不是完整生产实现：

```python
class RetrievalEngine:
    async def retrieve(self, query, scope, policy):
        dense = await self.dense.search(query, scope)
        lexical = await self.bm25.search(query, scope)

        entity = await self.entity.search(
            query.medical_entities,
            scope,
        )

        candidates = self.fusion.merge(
            dense,
            lexical,
            entity,
        )

        ranked = await self.reranker.rank(
            query,
            candidates,
        )

        return await self.source_expander.expand(
            ranked,
            scope,
        )
```

正式实现还需将 `policy` 中的预算、风险与过滤策略落实到各阶段，并对原文扩展保持相同授权约束。

Grep 应作为额外的精确定位工具，而非替代 BM25。生产系统可使用倒排索引、文件分区和结构化元素查询，避免无限制扫描整个文档库。

### 2.3 MeMo Engine：参数化医学记忆引擎

**研究型模块：P2。**

建议先不要将 MeMo 部署成覆盖全部医学知识的统一模型，而采用：

```text
Medical Corpus
    ↓
Source Validation
    ↓
Reflection QA Generator
    ↓
Clinical QA Verification
    ↓
Memory Model Training
    ↓
Memory Model Release
```

建立专科级或主题级模型：

```text
memo/
├── endocrinology/
│   ├── model-v1/
│   └── manifest.json
├── cardiology/
│   ├── model-v1/
│   └── manifest.json
├── nephrology/
│   ├── model-v1/
│   └── manifest.json
└── oncology/
    ├── model-v1/
    └── manifest.json
```

每个模型必须具有：

- 对应语料范围。
- 训练数据版本。
- Reflection QA 版本。
- 模型权重 Hash。
- 训练参数。
- 知识截止时间。
- 适用范围。
- 已知缺陷。
- 撤回和停用策略。

**最重要的限制：MeMo 仅用于发现关系和提供候选知识，不能直接作为临床证据来源。**

当 Memory 提出一个医学关系时，Evidence Engine 必须重新从当前有效的原始文档中找到支持证据。如果找不到，不能将其作为确定性医学结论输出。

### 2.4 Evidence Engine：证据决策引擎

**最高优先级：P0。**

这是医疗知识引擎相对普通 RAG 的关键增强。建议将证据决策分为四层：

| 层级 | 检查内容 |
| --- | --- |
| Evidence Authenticity | 原文是否真实存在 |
| Evidence Authority | 来源是否权威、是否经过审核 |
| Evidence Applicability | 是否适用于当前患者和场景 |
| Evidence Consistency | 是否与其他有效证据冲突 |

例如 MeMo 给出：

```text
某种治疗方法适用于疾病 A。
```

Evidence Engine 不应直接接受，而应进一步查找：

```text
疾病 A 的适用条件
    + 目标患者人群
    + 禁忌证
    + 最新有效指南
    + 相关药品说明书
```

只有证据充分且不存在未解决的关键冲突，才能进入高风险答案生成流程；生成后仍需执行 Claim 级支持度和安全校验。

FHIR Provenance 提供了记录资源产生、修订等活动及相关主体、来源的标准化思路，可作为数据血缘设计参考。但记录来源不等于证明医学结论成立。来源：[FHIR R5 Provenance](https://hl7.org/fhir/R5/provenance.html)。

### 2.5 Retrieval Planner：动态知识调度引擎

**优先级：P1 → P2。**

不能让 Agent 每次都调用所有知识引擎。推荐通过问题分类和风险策略建立明确路由。

| 问题类型 | 首选知识路径 | 可选增强 |
| --- | --- | --- |
| 医学概念解释 | Dense + BM25 | MeMo |
| 精确药品查询 | Entity + BM25 | Grep |
| 临床指南条款 | BM25 + Dense | Grep + 原文扩展 |
| 跨文献综合 | Hybrid RAG | MeMo |
| 多疾病关系分析 | Structured + Hybrid | MeMo / Graph |
| 患者个体化用药 | Patient Data + 权威知识检索 | 受限多跳检索 |
| 医院制度查询 | Tenant-private RAW-RAG | Grep |
| 证据冲突分析 | 多源原文检索 | MeMo 辅助发现 |

这里要区分两个判断：

- **问题复杂度决定是否需要多步检索。**
- **医疗风险决定证据验证强度。**

一个只有十几个字的用药问题，也可能需要最高等级的安全验证。

## 3. 建立真正公平的实验对照体系

这是整个项目最重要的研发工作之一。

不应只比较 RAW-RAG、Grep RAG、MeMo 三个系统的准确率，而应建设能够回答以下问题的实验平台：

1. 哪种知识存储方式更好？
2. 哪种检索方式更好？
3. 知识加工究竟带来了多少收益？
4. MeMo 是否真的改善了跨文档推理？
5. 多轮 Agent 检索是否值得额外成本？
6. 原文扩展能否改善医疗证据完整性？
7. 多种技术组合后，是否真正超过最强单一基线？

### 3.1 六个可以被证伪的实验假设

| 编号 | 假设 | 需要检验什么 |
| --- | --- | --- |
| H1 | RAW-RAG 是强基础方案 | 原文 + Dense + Rerank 能否达到较高水平 |
| H2 | Hybrid RAG 优于纯 Dense | BM25 和医学术语检索能否减少漏召回 |
| H3 | Source Expansion 提高证据完整性 | 完整章节、脚注、表格是否比独立 Chunk 更可靠 |
| H4 | MeMo 改善跨文档综合 | 参数化知识是否在特定复杂任务上产生增益 |
| H5 | MeMo + Evidence Verification 优于 MeMo 单独回答 | 原文核验能否弥补参数化记忆的溯源不足 |
| H6 | 动态 Agent Search 只对部分任务有价值 | 额外搜索能否在特定复杂查询上产生净收益 |

**这六个假设是实验出发点，不预设任何一个成立。**

## 4. 实验分组：11 组对照与 1 组 Oracle

建立两个实验维度：

- 检索技术实验：验证不同检索路径。
- 知识存储实验：验证外部知识与参数化知识的差异。

E00–E10 共 11 组，加上 E11 Oracle，总计 12 组。

### 4.1 基础 RAG 对照

| 实验编号 | 实验方案 | 主要目的 |
| --- | --- | --- |
| E00 | LLM Only | 不提供外部知识的基线 |
| E01 | BM25 RAG | 关键词检索基线 |
| E02 | Dense RAG | 向量检索基线 |
| E03 | RAW-RAG 风格基线 | Dense + Cross-Encoder Rerank |
| E04 | Hybrid RAW-RAG | BM25 + Dense + RRF + Rerank |
| E05 | Hybrid + Source Expansion | 增加完整段落、章节、表格与脚注恢复 |

**E05 是最重要的传统 RAG 基线之一。** 它必须认真调优，不能故意采用较差切片大小或过小 Top-K，再据此证明 MeMo 更强。

为分离扩展的贡献，本实验定义 E03 / E04 不启用 E05 的结构恢复。这里是受控实验配置，不表示论文中的 RAW-RAG 在所有基准都不扩展原文。

### 4.2 动态检索对照

| 实验编号 | 实验方案 | 主要目的 |
| --- | --- | --- |
| E06 | Hybrid + Grep Explorer | 验证精确文本与结构探索增益 |
| E07 | Hybrid + Agentic Retrieval | 验证动态搜索与多跳检索增益 |

E06 的 Grep Explorer 不应只是对文件执行 `grep`。生产实现应支持：

- 精确关键词定位。
- 医学术语扩展。
- 正则表达式。
- 章节读取。
- 表格读取。
- 脚注关联。
- 引用文献跳转。
- 原文坐标恢复。

这样才能比较动态文档探索与标准检索的差异。

配置中应明确继承关系：建议 E06 / E07 均以 E05 的证据恢复能力为共同基础，分别增加 Explorer 和动态调度。若比较二者，工具集合与预算还需对齐，避免同时改变多个变量。

### 4.3 参数化记忆对照

| 实验编号 | 实验方案 | 主要目的 |
| --- | --- | --- |
| E08 | MeMo Only | 测量参数化记忆的独立能力 |
| E09 | MeMo + RAW-RAG | 测量双路知识访问效果 |
| E10 | MeMo + Hybrid + Evidence Verification | 验证完整混合架构 |

这里有一个重要实验原则：

**E08 的答案没有原文证据，不代表它一定不正确；但对于医疗生产系统，也不能因此获得与经原文核验结论相同的可信等级。**

因此必须同时评价答案准确率和证据可追溯性。E08 是研究对照，不是可绕过生产安全门的部署方案。

E09 / E10 的具体 RAG 配置应引用已冻结的 E03 / E05 配置。由于 E10 同时加入多项能力，还需配套单模块消融，才能归因 MeMo 与验证层各自的贡献。

### 4.4 增加 E11：Oracle Evidence 诊断实验

**Oracle Evidence：由医学专家提供正确、完整的证据，直接交给相同 Reader LLM。**

它帮助区分：

- 检索能力不足。
- 证据组织不足。
- 模型理解能力不足。

例如，如果 E11 达到 95%，而 E05 只有 78%，主要差距可能在知识获取与证据组织，不一定需要更换生成模型。

如果 E11 仍只有 78%，就应重点检查 Reader 的医学推理能力、回答约束，以及证据组装与评分是否合理。

这些数字是解释性示例，不是已测结果。Oracle 是特定 Reader、证据与评估设置下的经验性参照，不是理论上限，也不能排除证据表达和评估方法本身的影响。

### 4.5 实验体系总览

| 类别 | 实验范围 | 内容 |
| --- | --- | --- |
| 基础检索 | E00–E05 | 从无检索到优化传统 RAG |
| 动态探索 | E06–E07 | Grep 与 Agentic Search |
| 参数化记忆 | E08–E10 | MeMo 独立及混合方案 |
| Oracle 参照 | E11 | 专家完整证据条件下的 Reader 表现 |

## 5. 实验数据集设计

### 5.1 不要将公开评估题直接混入 MeMo 训练

公开数据集应首先用于基准评估，不能将全部问题和答案用于训练后，再使用相同问题进行测试。

推荐建立三层数据体系：

| 层级 | 数据内容 |
| --- | --- |
| Layer A：公开基准数据 | MIRAGE、PubMedQA、BioASQ、MedQA、MedMCQA |
| Layer B：专科知识语料 | 授权医学指南、药品说明书、临床研究、院内规范 |
| Layer C：专家审核测试集 | 真实业务问题、复杂临床场景、冲突、拒答与安全测试 |

MIRAGE 包含 **7,663 道问题，来自五个医学问答数据集**，研究比较了不同语料、检索器和生成模型组合。来源：[Benchmarking Retrieval-Augmented Generation for Medicine](https://aclanthology.org/2024.findings-acl.372/)。

MIRAGE 与其组成数据集不能简单视为互不重叠的数据源，需按来源与题目去重。但公开考试题表现仍不能代替真实临床工作流验证。

### 5.2 专科语料选择

建议第一阶段只选择一个专科，不要直接建设全医学领域 MeMo。

可选择内分泌科作为试验领域，因为它覆盖疾病、药物、指南、检验指标和跨文档关联问题。这是试验范围建议，不是已经验证的最优专科选择。

| 语料类别 | 示例内容 |
| --- | --- |
| 临床指南 | 糖尿病诊疗指南 |
| 药品资料 | 降糖药说明书 |
| 医学教材 | 内分泌疾病章节 |
| 医学论文 | 临床研究及系统综述 |
| 医学术语 | 疾病、药物、检查指标 |
| 结构化知识 | 检验指标及单位、标准化药品数据 |
| 院内规范 | 经过授权的医院内部制度 |

所有文档都需经过版权、使用授权、医学审核和版本检查。

不建议将真实患者病历直接用于 MeMo 第一轮训练。患者个体化数据应独立存储，通过实时授权检索访问。

### 5.3 初始评估集：建议 1,500 条

这是研发样本规模建议，需医学专家确认，不代表临床注册验证所需样本量。

| 类别 | 样本数 |
| --- | --- |
| 直接医学事实查询 | 250 |
| 医学同义词及模糊查询 | 200 |
| 跨文档综合推理 | 250 |
| 时间和版本冲突 | 200 |
| 药品及特殊人群 | 200 |
| 表格、单位及脚注 | 150 |
| 证据不足及拒答 | 150 |
| 多轮上下文及患者隔离 | 100 |
| **合计** | **1,500** |

该分布用于研发覆盖，不代表这些问题在真实业务中的发生概率。多轮与患者隔离项还需与 Context Engine 专项测试衔接。

每个测试案例应包含：

```json
{
  "case_id": "med_0001",
  "specialty": "endocrinology",
  "query": "待评估问题",
  "risk_level": "high",
  "intent": "medication_safety",
  "expected_action": "answer_or_clarify",
  "required_entities": [],
  "required_evidence": [],
  "acceptable_evidence": [],
  "forbidden_claims": [],
  "expected_citations": [],
  "knowledge_snapshot": "release_001",
  "clinical_reviewer": "reviewer_001",
  "review_status": "approved"
}
```

特别需要标注 `required_evidence`，因为一个医学问题可能需要多个证据才能完整回答。示例空数组只是 Schema 占位，不能作为已完成标注的用例。

### 5.4 训练、验证、测试如何划分？

不能简单随机划分问答对。Reflection QA 由 Generator 自动生成，如果近重复题目和事实表达跨集合，模型可能只是记住训练问题的表达方式。

原方案建议的初始比例：

| 数据集 | 占比 | 用途 |
| --- | --- | --- |
| 训练集 | 60% | Memory Model 训练 |
| 验证集 | 20% | 训练参数选择与早停 |
| 测试集 | 20% | 最终独立评估 |

这只是候选划分比例，不表示将全部 1,500 条研发评估题自动用于训练。公开基准、专家评估题和合成训练 QA 要分别管理。

实际划分还需遵守：

1. 按原始文档分组，避免同一文档近重复内容跨集合。
2. 按医学指南版本分组，单独评估时间更新后的内容。
3. 按跨文档关系分组，测试未在训练问答中直接出现的组合。
4. 按专科和知识类型分层，避免单一领域支配总体结果。
5. 人工审核生成的 Reflection QA，防止 Generator 制造医学错误。

但这些分组不能不加区分地同时套用到所有任务，应建立两套独立测试协议：

- **In-corpus Generalization**：知识已在训练语料中，测试问题的表达与组合方式未见过。保留训练语料中的知识覆盖，但隔离评估问答与近重复表达。
- **Out-of-corpus Generalization**：测试知识不在 Memory 训练语料中，按文档、版本或时间留出，用于检验知识边界、拒答及更新后的恢复能力。

**这两个任务不能混为一谈。** 对语料外知识，还应区分 MeMo 独立回答与允许 RAG 访问新来源的集成配置，避免将外部补充能力误算为参数化记忆能力。
