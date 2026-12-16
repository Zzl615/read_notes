# Neon Serverless PostgreSQL 与 Agent 状态存储

Neon 是托管 PostgreSQL 平台。应用可以沿用 PostgreSQL 的 SQL、驱动和 ORM，平台负责数据库基础设施。其主要特点是计算与存储分离、按负载调整计算容量，以及为开发、测试和短期任务创建数据库分支。 [Neon 官网](https://neon.com/) · [开源仓库](https://github.com/neondatabase/neon)

## 计算与存储分离

典型的自建 PostgreSQL 部署由同一实例运行数据库进程并管理数据文件。Neon 将这两项职责拆开。计算节点接收连接、执行 SQL 和处理事务，远端存储系统负责持久化。计算节点将预写日志（WAL）发送到存储侧，存储服务根据日志和已有页面提供相应版本的数据。计算可以暂停、恢复或调整容量，已持久化的数据继续保留。 [Neon 架构文档](https://neon.com/docs/introduction/architecture-overview)

```mermaid
flowchart TD
    A["应用服务 / AI Agent"] --> B["Neon Proxy"]

    subgraph Compute["Compute Layer 计算层"]
        C1["PostgreSQL Compute 1"]
        C2["PostgreSQL Compute 2"]
        C3["PostgreSQL Compute N"]
    end

    B --> C1
    B --> C2
    B --> C3

    subgraph Storage["Storage Layer 存储层"]
        S["Safekeepers<br/>WAL 持久化与复制"]
        P["Pageserver<br/>数据页管理与版本控制"]
        O[("Object Storage<br/>对象存储")]
        S --> P
        P --> O
    end

    C1 -->|WAL 写入| S
    C2 -->|WAL 写入| S
    C3 -->|WAL 写入| S

    P -->|读取数据页| C1
    P -->|读取数据页| C2
    P -->|读取数据页| C3
```

自动扩缩容在配置范围内调整活动计算容量。Scale to Zero 将满足空闲条件的计算端点暂停，后续连接触发恢复。间歇性任务可以利用这一点减少空闲计算支出，同时应把首次连接的恢复延迟计入任务时限。即使计算暂停，存储和历史保留等费用仍按套餐规则计算。 [Neon 定价](https://neon.com/pricing)

### Neon 自动扩缩容机制

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle: Scale to Zero
    Idle --> Active: New Connection
    Active: Compute Running
    Active --> ScaleUp: High Workload
    ScaleUp: Increase CPU and Memory
    ScaleUp --> Active: Scaling Complete
    Active --> ScaleDown: Low Workload
    ScaleDown: Reduce CPU and Memory
    ScaleDown --> Active: Scaling Complete
    Active --> Idle: Inactivity Timeout
```

## 核心能力

| 能力 | 工程含义 |
| --- | --- |
| Serverless | 由 Neon 托管数据库基础设施，应用负责 Schema、查询、连接和访问角色。 |
| Autoscaling | 计算节点在设定的容量区间内随负载调整。 |
| Scale to Zero | 空闲计算端点可以暂停，收到连接后按需恢复。 |
| Database Branching | 从指定父分支的当前或历史状态派生可独立读写的数据库环境。 |
| Copy-on-Write | 初始分支共享已有存储，分支后产生的数据变化独立记录。 |
| PITR | 在可用的历史保留窗口内恢复到指定时间点。 |
| pgvector | 在 PostgreSQL 中存储向量并执行相似度查询，可用于 RAG 检索。 |
| PostgreSQL 兼容 | 使用常规驱动和 ORM。迁移时可检查所需扩展、角色权限及连接模式。 |

[Neon 分支文档](https://neon.com/docs/introduction/branching) · [pgvector 扩展文档](https://neon.com/docs/extensions/pgvector)

### 数据库分支如何工作

以一个 100 GB 的生产数据库为例。创建测试分支时，Neon 可以复用派生时已有的数据页，因此无需先将全部数据复制一遍。测试分支随后独立读写，测试中修改的行和执行的 Schema 变更不会写回生产分支。源分支后续更新也不会自动进入已经派生的测试分支。测试通过后，可以把同一套迁移脚本应用到生产环境。

**Database Branching 数据库分支**

```mermaid
gitGraph
    commit id: "Initial DB"
    commit id: "Production V1"
    branch development
    checkout development
    commit id: "Schema Change"
    commit id: "Test Data"
    checkout main
    commit id: "Production V2"
    branch agent-test
    checkout agent-test
    commit id: "Agent Execution"
    commit id: "Agent Results"
    checkout main
    commit id: "Production V3"
```

图中的节点表示数据库状态或变更。开发分支从 Production V1 派生，Agent 测试分支从 Production V2 派生，各自继续写入。

这里与 Git 相似的是从某个状态派生工作副本。实际使用时还要分清**写入隔离与数据可见性**。从生产数据派生的分支可能包含敏感记录。给 CI、开发人员或 Agent 使用时，应按用途选择测试数据、脱敏数据或仅结构的分支，并为分支设置最小权限与清理策略。 [Neon 分支文档](https://neon.com/docs/introduction/branching)

## 与自建 PostgreSQL、RDS 和 Aurora 的比较

| 维度 | 自建 PostgreSQL | Amazon RDS for PostgreSQL | Neon |
| --- | --- | --- | --- |
| 运维责任 | 团队管理实例、升级、备份和可用性 | AWS 托管实例，团队配置规格与策略 | Neon 托管计算和存储 |
| 部署与存储 | 典型部署由数据库进程管理数据文件，底层可以挂载独立磁盘 | 数据库存储可独立配置和扩容 | PostgreSQL 计算端点与共享的远端持久化存储分离 |
| 计算弹性 | 团队负责扩容和启停 | 常规实例按实例规格供给计算 | 可配置自动计算扩缩容与空闲暂停 |
| 测试数据库 | 可通过备份恢复、快照或自行维护克隆 | 可通过快照或时间点恢复创建实例 | 可从父分支派生写时复制分支 |
| 成本构成 | 服务器、存储及维护成本 | 实例、存储及选用的附加能力 | 计算用量、存储及按套餐适用的其他项目 |

比较弹性计算时，Aurora Serverless PostgreSQL 是更接近的 AWS 对照。符合引擎版本和配置要求的 Aurora Serverless v2 可以自动暂停至 0 ACU。评估两者时，可分别比较分支或克隆流程、唤醒延迟、持续负载下的成本和部署区域。 [AWS Aurora 自动暂停文档](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2-auto-pause.html) · [Neon 定价](https://neon.com/pricing)

## 在 Crawler Agent 中放什么数据

### Neon + AI Agent 应用架构

```mermaid
flowchart TD
    API["FastAPI Backend"] --> AG["Agent Orchestrator"]

    subgraph Sandbox["Sandbox Layer"]
        S1["Crawler Agent 1"]
        S2["Crawler Agent 2"]
        S3["Crawler Agent N"]
    end

    AG --> S1
    AG --> S2
    AG --> S3

    subgraph Neon["Neon PostgreSQL"]
        DB[("Main Database")]
        B1[("Branch 1")]
        B2[("Branch 2")]
        B3[("Branch N")]
        DB -.-> B1
        DB -.-> B2
        DB -.-> B3
    end

    S1 --> B1
    S2 --> B2
    S3 --> B3

    S1 --> OSS
    S2 --> OSS
    S3 --> OSS

    OSS[("AWS S3")]

    OSS --> F1["Skills"]
    OSS --> F2["Browser Workspace"]
    OSS --> F3["Crawler Artifacts"]

    DB --> M1["Agent Metadata"]
    DB --> M2["Task Status"]
    DB --> M3["Checkpoint"]
    DB --> M4["pgvector"]
```

图中每个 Sandbox 使用一个独立分支，适用于需要隔离数据副本的采集实验。虚线表示从主分支派生，随后各分支独立写入。主库记录共享运行状态，S3 保存 Skill、浏览器工作区和采集产物。

### 数据与执行职责

| 数据或能力 | 放在哪里 |
| --- | --- |
| Run 状态、Attempt、Checkpoint 元数据 | PostgreSQL。记录当前阶段、版本、幂等键和产物引用，使用事务提交相关状态。 |
| Agent Memory | 需要结构化查询的长期记录可以放在 PostgreSQL。需要语义召回时，可用 pgvector 存储和检索向量。 |
| RAG | PostgreSQL 可以保存文档元数据、文本片段和向量。原始文档可交由对象存储保存。 |
| HTML、PDF、截图、Workspace 文件 | 使用 S3 等对象存储持久化，由 Workspace 层负责同步或挂载。 |
| 浏览器、Shell 与脚本执行 | 由 Sandbox 执行和隔离。数据库可记录运行结果和恢复位置。 |
| 迁移验证、隔离测试和临时实验 | 可以按任务创建 Neon 分支，任务结束后按策略暂停计算或删除临时分支。两个操作分别影响计算可用性与分支生命周期。 |

普通 Run 可以共用一个业务数据库，通过 `run_id` 区分状态。需要独立 Schema、可修改的数据副本或短期测试环境时，再按 Agent、Sandbox 或测试任务分配数据库分支。与主库派生的临时分支适合试验，长期运行状态需要有明确的保留期限与恢复路径。 [Crawler Runtime 原型](./crawler-runtime-prototype.md)

## Python 接入

从 Neon 控制台获取 PostgreSQL 连接串并注入 `DATABASE_URL`，保留连接串中的 TLS 参数。

```bash
python -m pip install 'psycopg[binary]'
```

```python
import os

import psycopg

with psycopg.connect(os.environ["DATABASE_URL"]) as conn:
    with conn.cursor() as cur:
        cur.execute("SELECT version();")
        print(cur.fetchone())
```

Psycopg、asyncpg、SQLAlchemy 和 Django 可以沿用各自的 PostgreSQL 接入方式。FastAPI 可以在应用生命周期内管理驱动或 ORM 的连接池。高并发、短生命周期的 Worker 可以评估 Neon 的池化端点，并确认依赖会话状态的操作及数据库迁移是否需要使用直连。 [Neon 连接文档](https://neon.com/docs/connect/connect-from-any-app) · [Neon 连接池](https://neon.com/docs/connect/connection-pooling)

## Databricks 与 Lakebase

Databricks 于 2025 年 5 月 14 日宣布拟收购 Neon。路透社当日报道交易估值约为 10 亿美元。Neon 随后加入 Databricks。同年 6 月，Databricks 发布 Lakebase，并明确说明该产品由 Neon 技术提供支持。 [Databricks 收购公告](https://www.databricks.com/company/newsroom/press-releases/databricks-agrees-acquire-neon-help-developers-deliver-ai-systems) · [路透社报道](https://www.investing.com/news/stock-market-news/databricks-to-buy-startup-neon-for-1-billion-wsj-reports-4044202) · [Lakebase 发布公告](https://www.databricks.com/company/newsroom/press-releases/databricks-launches-lakebase-new-class-operational-database-ai-apps)
