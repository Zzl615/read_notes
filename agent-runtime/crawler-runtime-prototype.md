# 用 Crawler Agent 验证 Runtime 的最小原型

六层架构可以先作为接口假设验证。原对话提出两条互补的实践路径。一条用 Python 搭建 Research Agent，验证模型、Harness 和执行环境的可替换性。另一条用法律法规 Crawler Agent 检验跨 Sandbox 持久化、恢复和副作用处理。 [《Agent 框架演进》](https://chatgpt.com/share/6b20779a-0cd8-83ec-997b-bb8540071e8f)

## 原型范围

| 职责 | 第一版实现 |
| --- | --- |
| Application | 定义一个 Research Agent，接收数据文件和分析目标，输出报告与产物引用。 |
| Harness | 提供 System Prompt、Skill Loader 与 Hooks，负责上下文准备和结果验证。 |
| Core | 提供 Agent Loop、Model Adapter 与 Tool Registry，接收模型决策并发起工具调用。 |
| Execution Runtime | 分配 Run ID，记录任务状态，实施超时与取消，记录可恢复的任务边界。 |
| Execution Environment | 使用 Docker Sandbox 执行 Shell 和 Python，提供受控文件读写与 Workspace。 |
| Platform Infrastructure | 用 SQLite 保存运行记录，用本地文件存储持久化 Workspace 与产物。 |

第一版可在同一个 Python 应用中实现，Sandbox 保持独立的执行边界。Kubernetes、Redis、Kafka、多 Agent 调度与复杂分布式机制留待后续扩展。SQLite 和本地存储足以检验接口方案及基本恢复路径。该环境中的结果对应单机原型，跨 Worker 恢复和对象存储行为需在后续验证。

## 两条端到端任务

### Research Agent 的接口实验

给定固定输入数据及分析目标，Agent 自行生成 Python 脚本，在 Sandbox 中执行分析，生成报告并将脚本、结果和报告持久化。为每次运行记录模型和 Harness 版本、工具调用记录、任务状态及产物标识。更换组件后使用同一输入和输出契约比较结果。

### Crawler Agent 的中断与恢复实验

使用固定的样例网页及文档，依次验证以下步骤。

1. Run 启动后，通过浏览器工具读取页面，生成页面索引或采集清单，并把原文和中间产物写入 Workspace。
2. 在采集产物持久化后记录可恢复边界。记录 Run ID、当前阶段、已完成动作标识、Workspace 快照或清单及产物校验信息。
3. 销毁当前 Sandbox，以同一 Run 和新的 Attempt 启动新 Sandbox。恢复 Workspace，读取采集清单及产物，继续执行解析、结果校验和报告生成。
4. 对比持续运行和中断恢复两条路径，检查最终报告、产物引用和调用记录。终态只应提交一次，已完成且可验证的外部动作只应执行一次。

恢复 Workspace 后，浏览器进程、打开的页面和会话仍可能需要重建。实验需记录依赖的是可重建状态还是仍存活的进程，并检验 Sandbox 实际退出后能否恢复。

## 验收条件

| 假设 | 验证方式 | 通过条件 |
| --- | --- | --- |
| Harness 可以独立替换 | 更换 System Prompt、Skill 和 Hooks，重跑 Research Agent。 | 通过配置或注册接入，新 Harness 可运行，Core 源码无需修改。 |
| 模型可以独立替换 | 用第二个 Model Adapter 执行同一任务。 | 业务入口和输出契约保持不变，供应商差异由 Adapter 或可选能力处理。分别记录模型结果质量。 |
| Sandbox Provider 可以独立替换 | 通过同一环境接口接入第二个实现，重跑工具及任务验证。 | Agent Loop 源码无需修改，环境实现满足文件、执行、退出状态和清理协议。 |
| Workspace 可以跨 Sandbox 恢复 | 在已完成采集后销毁 Sandbox，以新 Attempt 恢复。 | 文件与清单校验一致，任务从记录的边界继续，产物发布没有重复。 |
| 超时和取消能够收口 | 在工具执行期间分别触发超时与取消。 | 任务进入对应终态，停止接收后续动作，Sandbox 按生命周期策略清理。 |

进一步测试持久化边界的前后两侧。若工具成功后 Worker 在写入 checkpoint 之前崩溃，恢复流程应查询产物或外部动作记录。可安全重入的动作使用幂等键重复执行。有副作用且结果未知的动作先对账，再决定是否提交或重试。为每个 Attempt 记录状态，避免过期 Worker 覆盖新 Attempt 的结果。

## 原型之后的演进

先用完整任务验证接口，再根据失败记录调整职责。若 Harness 与 Core 的改动总是一起发生，可暂时合并实现。若不同 Agent 已经共享循环、采用不同上下文和验证策略，则保留独立 Harness 接口。

原型通过后可逐步引入通用 Checkpoint、S3 Workspace、Skill Learning 和异步调度。后续工作包括设计更具体的 Agent 应用示例、验证六层架构适用场景，以及基于观测结果复核五层和六层的取舍。服务化阶段与平台成本见 [Agent Runtime 的五层与六层架构](./runtime-architecture.md)。
## Crawler Agent 的模块化实现

对话中的法律法规采集项目涉及以下能力。

- Playwright 自主网页探索。
- Sub Agent 自动生成 Domain Skill。
- AWS Sandbox / MicroVM。
- S3 Workspace 持久化。
- Skill 版本管理。
- 法律法规 TT 和 Obligation 生成。

这些能力构成模块化 Agent Runtime 的实践基础。

可先在现有项目中明确职责边界，待出现第二种 Harness 或跨团队复用需求后再调整平台层次。

以下目录展示一套模块边界的参考布局。



```text
agent_platform/
│
├── applications/
│   ├── crawler/
│   ├── document_parsing/
│   └── obligation/
│
├── harness/
│   ├── base.py
│   ├── context.py
│   ├── skills/
│   ├── memory/
│   ├── hooks/
│   └── crawler_harness.py
│
├── core/
│   ├── agent.py
│   ├── loop.py
│   ├── messages.py
│   ├── events.py
│   ├── providers/
│   └── tools/
│
├── runtime/
│   ├── run_manager.py
│   ├── session_manager.py
│   ├── scheduler.py
│   ├── checkpoint.py
│   ├── lifecycle.py
│   └── policies.py
│
├── environment/
│   ├── sandbox/
│   │   ├── base.py
│   │   ├── docker.py
│   │   └── aws.py
│   ├── workspace/
│   ├── browser/
│   └── shell/
│
├── infrastructure/
│   ├── database/
│   ├── storage/
│   ├── queue/
│   ├── telemetry/
│   └── identity/
│
├── api/
├── workers/
├── evaluation/
└── tests/
```



目录用于解释模块职责。实际项目可以按验证顺序逐步引入。

模块建设可参考以下优先级。

| 优先级 | 模块 | 原因 |
|--------|--------|--------|
| P0 | Agent Core | 建立稳定的执行协议 |
| P0 | Sandbox Provider | 统一计算环境操作 |
| P0 | Workspace Manager | 解决跨 Sandbox 持久化 |
| P0 | Run Manager | 任务状态与生命周期 |
| P0 | Tool Executor | 安全、超时和结果处理 |
| P1 | Skill Manager | 版本、加载与经验复用 |
| P1 | Observability | 定位复杂 Agent 执行问题 |
| P1 | Checkpoint Manager | 长任务故障恢复 |
| P2 | Generic Harness | 多业务行为策略复用 |
| P2 | Multi-agent Scheduler | 多 Agent 协作与调度 |
| P3 | Agent PaaS Portal | 平台产品化 |

---
