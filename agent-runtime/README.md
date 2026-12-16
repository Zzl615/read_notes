# Agent Runtime

这组笔记按选型、架构和实践组织，整理自围绕 Crawler Agent 的五轮讨论。示例、部署结构和实验条件用于架构研究与原型设计。 [《Agent 框架演进》](https://chatgpt.com/share/6b20779a-0cd8-83ec-997b-bb8540071e8f)

| 阅读顺序 | 笔记 | 内容 |
| --- | --- | --- |
| 1 | [Agent 框架选型与轻量 Runtime](./frameworks-and-runtime.md) | Pi、Hermes Agent、LangGraph 与 LlamaIndex 的定位，自研成本、上下文工程以及外层工作流与内层 Agent 的配合。 |
| 2 | [Agent Runtime 的五层与六层架构](./runtime-architecture.md) | 有状态执行、Sandbox 与 Workspace、架构先例、接口、部署、成本和故障恢复。 |
| 3 | [用 Crawler Agent 验证 Runtime 的最小原型](./crawler-runtime-prototype.md) | Research Agent 接口实验、Crawler Agent 中断恢复实验、验收条件和代码目录参考。 |
| 4 | [Neon Serverless PostgreSQL 与 Agent 状态存储](./neon-postgres.md) | 存算分离、数据库分支、AWS 产品对比，以及 Crawler Agent 的状态与文件存储分工。 |

关于运行时上下文的来源、校验和组装，见 [Context Engine](../rag/context-engine.md)。
