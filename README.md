# OrangeVC · AI 项目发现与开发实践平台

面向 AI 创作者、开发者与需求方的一站式项目发现、内容发布、沟通交易及智能推荐平台。

采用 Java 21 + Spring Boot 3 + Vue 3 前后端分离架构，结合 Spring AI、LangGraph4j 与 Redis Stack，实现可控式对话推荐、混合检索、持久化后台任务及完整的工程交付流程。

核心技术特点

模块化单体架构：实现用户、内容、交易、审核和实时消息等完整业务模块。

对话式推荐 Agent：支持多轮需求管理、查询规划、条件检查与证据核验。

混合检索系统：基于 HNSW、正文词法检索、项目名称检索及加权 RRF，实现多通道候选召回。

持久化任务调度：通过 MySQL 任务队列实现幂等入队、原子抢占、失败重试与异常恢复。

工程化交付：支持 Docker Compose 本地开发、Nginx + HTTPS 生产部署及 Flyway 数据库版本管理。

[项目与运行入口](#overview) · [总体架构](#architecture) · [全栈业务](#business) · [客服 C](#agent) · [三路检索](#retrieval) · [后台任务](#tasks) · [部署](#deployment) · [技术栈](#stack) · [测试](#validation) · [启动](#quickstart) · [文档索引](#docs)

<a id="overview"></a>

## 01 / 项目介绍与运行展示

| 产品入口 | 使用场景 | 实现入口 |
| --- | --- | --- |
| 项目榜单与目录 | 从榜单、新手项目和职业项目发现练习对象 | [Leaderboard.vue](orange-web/src/views/Leaderboard.vue) |
| 作品发布与管理 | 保存草稿、提交审核、展示内容和交流 | [作品 API](orange-server/src/main/java/com/orangejd/server/controller/app/AppWorkController.java) |
| 大赛与岗位参考 | 选择实践场景，对照岗位能力要求 | [CareerCenter.vue](orange-web/src/views/CareerCenter.vue) |
| 客服 C | 多轮找项目、补充条件、查看项目依据 | [完整架构与开发版案例](docs/architecture/CUSTOMER_AGENT.md) |

四项核心技术分别是：**全栈业务分层、状态化 Agent 与混合检索、可恢复后台任务、可追溯工程发布**。下面四个核心章节按这一路径展开，每节都有设计图、实现入口和边界。

**版本与运行状态：** 本文于 2026-12-03 核对当前本地代码。平台有生产部署手册，但本次未登录服务器核实在线状态；客服 C 的实现与部分迁移仍是本地开发增量，本展示分支只更新文档，不包含这些代码。默认关闭的功能不因文档更新而自动开放。当前未找到可安全公开并确认属于 C 的实机截图，因此不使用旧界面或生成图片替代运行结果。

<a id="architecture"></a>

## 02 / 总体系统架构

下图是**一个 Spring Boot 应用内部的逻辑分工**，不是把每个方框部署成微服务。HTTPS 接入与生产服务形态依据运维文档；C 部分标明的是开发版能力。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture/system-overview.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/architecture/system-overview-light.svg">
  <img alt="OrangeVC 五层系统架构：访问、浏览器前端、模块化单体、数据与外部服务、工程交付；客服 C 为开发版" src="docs/assets/architecture/system-overview.svg" width="100%">
</picture>

- **接入路径：** 通过 Nginx 提供 HTTPS 接入和前端静态资源服务。前端使用 Vue 3，分别开发了用户端和管理后台，通过 REST API 和 WebSocket 与后端进行通信。
- **逻辑边界：** 后端使用 Java 21 和 Spring Boot 3，主要可以分为三个模块。
  
  第一个是核心业务模块，主要包括用户与权限管理、作品发布与审核、项目目录展示以及实时消息。我们采用 Controller、Service、Mapper 的分层架构，通过 MyBatis 完成数据库访问。Controller 处理 HTTP 路径、参数绑定、响应；Service 执行业务规则、权限、状态转换及事务；Mapper 负责 SQL 与对象映射。

  第二个是 AI 推荐模块，也是我接下来重点介绍的部分。我们通过 Spring AI 接入大模型和 Embedding 能力，使用 LangGraph4j 编排多轮推荐任务，并通过 Redis 的向量与文本检索能力实现混合召回、候选筛选和证据核验。
 
  第三个是后台任务模块。由于平台需要持续从 GitHub 获取项目数据，所以我们使用 Spring Scheduler 进行定时调度，并构建了基于 MySQL 的持久化任务队列，支持任务的幂等入队、原子抢占、失败重试和异常恢复。。
- **工程支撑：** 图底的 Compose、Flyway、发布和检查支撑交付，不是每次业务请求必须经过的节点。

源码入口：[WebMvcConfiguration](orange-server/src/main/java/com/orangejd/server/config/WebMvcConfiguration.java) · [业务服务](orange-server/src/main/java/com/orangejd/server/service) · [任务中心](orange-server/src/main/java/com/orangejd/server/foundation/task) · [客服 C 版本边界](docs/architecture/CUSTOMER_AGENT.md)

采用模块化单体是已有[架构决策](docs/adr/0001-采用模块化单体.md)：当前规模下减少服务拆分、分布式调用和部署维护成本，同时通过分层和模块边界控制耦合。代价是共享进程的资源与故障边界，不能据此宣称已经具备多实例高可用。[展开模块职责与数据流 →](docs/architecture/SYSTEM_ARCHITECTURE.md)

<a id="business"></a>

## 03 / 核心技术一：全栈业务开发

**业务问题：** 页面隐藏按钮不能代替权限控制；保存草稿、提交审核和展示结果也不应混为一次数据库写入。

### 3.1 作品发布：从页面到数据库

**技术设计：** Vue API 层发送 HTTP 请求，JWT 拦截器恢复身份，Spring MVC 将请求映射到 Controller 并接收 DTO，Service 检查当前账号、作品归属和状态，Mapper 执行 SQL；Entity 表达持久化数据，VO 表达页面需要的结果。

```mermaid
flowchart LR
  vue["Vue / Axios"] -->|"HTTP 请求"| jwt["JWT 拦截器"]
  jwt --> controller["Controller / DTO"]
  controller --> service["Service"]
  service --> mapper["Mapper"]
  mapper --> mysql[("MySQL")]
  mysql --> vo["VO / Result"]
  vo --> vue
```

用户在前端填写作品信息之后，Vue 通过 Axios 向后端发送 HTTP 请求，同时携带用户登录时获取的 JWT。请求到达后端后，首先经过 JWT 拦截器进行身份验证。验证成功后，服务端获取当前用户的身份信息，再进入对应的 Controller。Controller 主要负责接收请求参数，通过 Spring MVC 将 JSON 请求绑定到 DTO 对象，然后调用 Service 层执行具体的业务逻辑。完成业务校验后，通过 MyBatis Mapper 执行 SQL，将数据写入 MySQL，最后通过 VO 和统一的 Result 对象向前端返回结果。

源码：[Controller](orange-server/src/main/java/com/orangejd/server/controller/app/AppWorkController.java) · [Service](orange-server/src/main/java/com/orangejd/server/service/impl/WorkServiceImpl.java) · [Mapper](orange-server/src/main/java/com/orangejd/server/mapper/WorkMapper.java) · [DTO](orange-pojo/src/main/java/com/orangejd/pojo/dto/WorkCreateDTO.java) · [Entity](orange-pojo/src/main/java/com/orangejd/pojo/entity/Work.java) · [VO](orange-pojo/src/main/java/com/orangejd/pojo/vo/WorkDetailVO.java)

### 3.2 实时消息：认证、持久化与在线推送
当用户发送消息时，前端通过 HTTP 请求调用消息接口，后端首先进行业务权限校验，将消息持久化到 MySQL，然后根据接收方的用户 ID 查找对应的 WebSocket Session，如果用户在线，就进行实时推送。
如果用户离线，消息仍然保存在 MySQL 中，用户重新登录后可以查询历史消息。

```mermaid
sequenceDiagram
    participant Receiver as 接收方浏览器
    participant API as HTTP API
    participant Redis as Redis
    participant WS as WebSocketServer
    participant Sender as 发送方浏览器
    participant DB as MySQL
    Receiver->>API: JWT 换取短时 ticket
    API->>Redis: 保存账号绑定，TTL 30 秒
    API-->>Receiver: 返回 ticket
    Receiver->>WS: 建立连接，携带 ticket
    WS->>Redis: Lua 核对账号并一次性消费
    WS->>WS: 有效则写入 ConcurrentHashMap Session
    Sender->>API: POST /app/message
    API->>DB: 校验参与方，写消息并更新会话
    API->>WS: sendToUser，仍在事务方法内
    opt 接收方在线
        WS-->>Receiver: 推送消息类型与会话 ID
    end
    API->>DB: 方法正常返回后，由 Spring 提交事务
    API-->>Sender: HTTP 结果
    Receiver->>API: 断线重连后，按会话读取历史
    API->>DB: 校验归属并分页查询
    API-->>Receiver: 返回历史消息
```

- ticket 绑定账号、仅使用一次，避免把长期 JWT 放进 WebSocket URL；无效 ticket 关闭连接。
- `ConcurrentHashMap` 只保存当前 JVM 的在线 Session；离线不另建队列，历史消息以 MySQL 为准。
- 推送发生在事务方法内部，不是 afterCommit；客户端可能早于提交刷新消息，也没有可靠投递回执。图中“推送后提交”体现这个现有边界。

源码：[ticket](orange-server/src/main/java/com/orangejd/server/service/WebSocketTicketService.java) · [Session 与推送](orange-server/src/main/java/com/orangejd/server/websocket/WebSocketServer.java) · [消息事务](orange-server/src/main/java/com/orangejd/server/service/impl/MessageServiceImpl.java)

| 模块 | 核心入口 | 职责 |
| --- | --- | --- |
| 认证 | [JwtTokenAppInterceptor](orange-server/src/main/java/com/orangejd/server/interceptor/JwtTokenAppInterceptor.java) | 验证请求身份 |
| 作品 | [WorkServiceImpl](orange-server/src/main/java/com/orangejd/server/service/impl/WorkServiceImpl.java) | 归属、状态与业务写入 |
| 消息 | [MessageServiceImpl](orange-server/src/main/java/com/orangejd/server/service/impl/MessageServiceImpl.java)、[WebSocketServer](orange-server/src/main/java/com/orangejd/server/websocket/WebSocketServer.java) | 历史记录与在线通知 |

[展开请求参数、SQL、WebSocket 认证和时序图 →](docs/architecture/BUSINESS_MODULES.md)

<a id="agent"></a>

## 04 / 核心技术二：Customer Agent C 与混合检索

**业务问题：** 用户可能只知道技术方向，也可能在下一轮修改硬条件。直接“检索一次再生成答案”无法处理候选快照是否失效、应该追问什么、以及推荐理由有没有原文依据。

**技术设计：** U1 管需求，U2 管检索，Java 管条件路由，判断 Agent 选择值得补充的信息，Main Agent 在限定项目内取证。模型提出结构化建议，服务端校验后才更新状态或接受卡片。

### 4.1 客服 C 执行架构（开发版）

```mermaid
flowchart TB
  input["用户输入 / 回答上一问"] --> u1["U1：解析指代并更新需求"]
  state[("本任务需求版本与历史")] <--> u1
  u1 -->|"条件新增或修改"| u2["U2：查询、召回与项目初筛"]
  u1 -->|"先看看；条件未变且快照有效"| snapshot["复用原快照前五"]
  u2 --> route{"Java：数量与完成状态"}
  route -->|"超过5项 / 正常零命中"| judge["判断 Agent"]
  judge -->|"多候选：只问一个有效问题"| ask["保存待回答事项"]
  judge -->|"不追问则交接前五 / 零结果范围说明"| main["Main Agent：按项目取证与核验"]
  route -->|"1至5项"| main
  snapshot --> main
  route -->|"零项且未完成"| error["说明未完成；保留条件"]
  main -->|"满足收束条件"| result["正式卡 / 待核实备选 / 范围说明"]
  main -->|"无正式卡且允许外查"| github["GitHub 搜索与原文核验"]
  github --> result
  ask -->|"用户下一轮回答"| input
```

- **状态先行：** U1 只应用经 Java 校验的需求变更；条件不变且快照有效时，“先看看”复用原名单。
- **按候选分流：** 1–5 项直接取证；超过 5 项才考虑追问，每次只问一项。正常零命中做范围交接，未完成则保留条件并说明原因。
- **结果分级：** Main Agent 限定项目核验，区分正式卡和待核实备选；只有备选时，仍可能按权限转 GitHub。
- **图示范围：** 本图聚焦推荐主路径；详情、保留全部条件、最终查空判断及完整异常分支见[完整 C 流程图](docs/architecture/CUSTOMER_AGENT.md)。图中的“交接”不表示穷尽全库。

实现：`CustomerUnderstanding`、`CustomerKnowledge`、`CustomerJudge`、`CustomerMainAgent` 属于未发布的本地 C 增量；[节点与源码索引](docs/architecture/CUSTOMER_AGENT.md)区分这些增量与分支已有基础代码。

### 4.2 多轮状态与上下文

五类信息分别是**使用目的、项目方向、技术或组件、功能、使用条件**，并区分 HARD、SOFT、BACKGROUND。它们不是必须填满的表单。“我会 Java”是背景，“只接受 Java”才是硬限制。

```mermaid
flowchart TB
  first["推荐 Python Agent 项目"] --> v1["需求 v1：Python + Agent"]
  v1 --> second["还需要支持 MCP"]
  second --> v2["需求 v2：新增 MCP；v1 候选失效"]
  v2 --> third["将 Python 改为 Java"]
  third --> v3["需求 v3：Java + Agent + MCP；v2 候选失效"]
```

- **版本变化：** 这是逻辑示例，不是实机对话结果；有效条件改变才递增版本。第三轮替换语言但保留 MCP，旧版本快照失效。
- **候选复用：** “先看看”没有新增条件且快照有效时，不增加需求版本，也不重做全库查询。
- **状态边界：** 最近原话、摘要、待回答问题、需求事件和候选快照各有职责；图检查点不等于完整业务状态，重启后当前恢复路径会将未完成运行标为中断。

实现：本地 C 增量 `CustomerUnderstanding / CustomerStore`；[展开源码状态、需求字段与状态图 →](docs/architecture/CUSTOMER_AGENT.md)

<a id="retrieval"></a>

### 4.3 混合检索与项目取证

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture/hybrid-retrieval.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/architecture/hybrid-retrieval-light.svg">
  <img alt="客服 C 开发版混合检索：上方离线知识构建，下方三路块级召回、项目融合与重排、初筛计数、交接和证据核验" src="docs/assets/architecture/hybrid-retrieval.svg" width="100%">
</picture>

- **两种粒度：** 三条逻辑路线召回的是文档块，按仓库身份聚合后才计算项目分；当前三路调用顺序执行，不宣称并发提速。
- **真实顺序：** C 在项目级融合之后进行可选代表片段重排，再进入窗口初筛；取证阶段还可单独重排片段。
- **融合公式：** `R(vector) + 0.2 × R(BM25) + nameBonus`；`R(r)=1/(60+r)`，缺失路线贡献 0。明确点名、身份匹配且 NAME 命中时 `nameBonus=0.1`，不是旧公式里的名称名次加权项。
- **数量与证据：** 初筛计数在交接前截断之前完成，交接至多 5 项不等于最终 5 张卡；名称、相关性分值不能证明功能，未知条件必须保留未知。

C 实现入口是本地 `CustomerKnowledge → RagBRedisStackRepository.customerRoutes`。[共享 Redis 适配器](orange-server/src/main/java/com/orangejd/server/ragb/retrieval/RagBRedisStackRepository.java)和[重排器](orange-server/src/main/java/com/orangejd/server/ragb/retrieval/RagBReranker.java)在分支内可查看，但 C 新方法未发布；完整公式、索引准备和引用字段见[混合检索详解](docs/architecture/HYBRID_RETRIEVAL.md)。

| 层次 | 核心实现 | 代码状态与阅读入口 |
| --- | --- | --- |
| 图编排与状态 | `LangGraphCustomerEngine`、`CustomerStore`、`CustomerWorkflow` | [节点与状态索引](docs/architecture/CUSTOMER_AGENT.md)；C 增量尚未随文档发布 |
| 检索与初筛 | `CustomerKnowledge`、`CustomerKnowledgeMapper` | [检索设计与公式](docs/architecture/HYBRID_RETRIEVAL.md)；本地新增实现 |
| 判断与取证 | `CustomerJudge`、`CustomerMainAgent`、`CustomerUnderstanding` | [受控工具与验证](docs/architecture/CUSTOMER_AGENT.md)；本地新增实现 |
| 共享知识基础设施 | [RagBRedisStackRepository](orange-server/src/main/java/com/orangejd/server/ragb/retrieval/RagBRedisStackRepository.java)、[RagBReranker](orange-server/src/main/java/com/orangejd/server/ragb/retrieval/RagBReranker.java) | 包名为实现标识；展示分支不包含本地 C 新增方法 |

**取舍与边界：** 更多校验带来模型调用和延迟；窗口内初筛不是穷尽全库，推荐也不是软件能力认证。C 固定选择 LangGraph4j，不能通过通用 LEGACY 配置切换为另一条 C 执行路径。暂停、恢复、比较等尚未作为当前 C 的完整操作能力展示。

其他推荐模块仍各司其职：

| 路径 | 输入与候选来源 | 排序／输出 |
| --- | --- | --- |
| 新手项目目录 | GitHub 快照、README 与依赖信号 | 技术与编辑规则评分、发布资格 |
| 职业项目目录 | 仓库工程信号与岗位样本 | 岗位维度规则分和能力参考 |
| 趋势推荐 | 显式画像、已发布目录、可选检索 | 目录匹配、来源绑定、模型建议 |
| 客服 C | 多轮有效需求、本库及允许的 GitHub 来源 | 项目初筛、交接、原文核验和逐条件结果 |

详细规则和历史评测见[推荐系统说明](docs/RECOMMENDATION_SYSTEM.md)与[推荐评测](docs/RECOMMENDATION_EVALUATION.md)。历史文档有独立基线，不用于解释当前 C；上述路径均不应描述成已训练的协同过滤或 Learning-to-Rank。

<a id="tasks"></a>

## 05 / 核心技术三：数据采集与持久化后台任务

推荐系统需要使用 GitHub 上的项目数据，并且项目的活跃度、README 和榜单都会不断变化，所以需要定期进行数据采集和更新。
通过 Spring Scheduler 进行定时触发，通过 GitHub REST API 获取项目数据，经过处理后更新项目目录和榜单快照。
设计了一个基于 MySQL 的持久化任务中心。Scheduler 触发之后，并不是直接执行整个采集过程，而是首先将任务写入 MySQL 的 system_task 表，并通过任务类型和业务键实现幂等入队。
随后，Dispatcher 定期扫描已经到达执行时间的任务，默认每两秒扫描一次，每批最多扫描 20 条。
在真正执行之前，通过带有任务状态条件的 UPDATE SQL 原子地抢占任务，只有数据库返回影响行数为 1，才说明当前 Worker 成功获得了任务执行权。
成功抢占之后，再将任务提交给 Spring 管理的 Executor 线程池，由对应的 TaskHandler 完成 GitHub 数据采集、处理以及结果写入。

### 5.1 领取与执行

```mermaid
flowchart TB
    scheduler["Scheduler / 业务入口"] --> enqueue["幂等入队：类型 + 业务键"]
    enqueue --> table[("MySQL system_task")]
    table --> dispatcher["Dispatcher：到期扫描"]
    dispatcher --> claim["条件 UPDATE 原子抢占"]
    claim --> executor["Executor 线程池"]
    executor --> handler["TaskHandler"]
    handler --> github["GitHub REST API"]
    github --> records[("MySQL 项目与榜单快照")]
    handler --> result["记录结果与任务状态"]
    result --> table
```

- 唯一业务键避免重复入队；找到待办并不等于领取成功，只有条件 UPDATE 影响一行才提交到线程池。
- Dispatcher 默认 2 秒扫描，单批 20 条；线程池负责执行，Handler 负责具体采集与结果写入。
- 榜单请求和持久化任务各有自己的重试策略；入队去重不能保证外部副作用恰好一次。

源码：[调度与线程池提交](orange-server/src/main/java/com/orangejd/server/foundation/task/SystemTaskService.java) · [原子抢占 SQL](orange-server/src/main/java/com/orangejd/server/foundation/task/SystemTaskMapper.java) · [线程池配置](orange-server/src/main/java/com/orangejd/server/foundation/task/TaskExecutionConfiguration.java)

### 5.2 心跳、过期恢复与失败退避

```mermaid
flowchart TB
    worker["Worker 执行"] --> heartbeat["心跳续租"]
    heartbeat --> lease["RUNNING 租约有效"]
    worker --> crash["异常退出 / 停止心跳"]
    crash --> expiry["租约过期"]
    expiry --> scan["过期任务扫描"]
    scan --> retry["RETRY_WAIT"]
    worker -->|"可重试异常"| backoff["记录错误与退避时间"]
    backoff --> retry
    retry --> dispatch["到期重新领取"]
    dispatch --> worker
```

- 30 秒心跳将当前 Worker 所属任务的租约续至 120 秒；60 秒恢复扫描处理过期且未请求取消的任务。
- 失败退避为 `min(1800, 15 × 2^min(attempts,7))` 秒；领取已递增 attempts，因此首次失败通常等待 30 秒。
- 恢复意味着重新执行 Handler，不是恢复其任意内部指令；当前缺少完成写入的 fencing，旧 Worker 恢复后仍有重复副作用风险。

源码：[heartbeat / recoverStaleTasks](orange-server/src/main/java/com/orangejd/server/foundation/task/SystemTaskService.java) · [heartbeatWorker / recoverStale](orange-server/src/main/java/com/orangejd/server/foundation/task/SystemTaskMapper.java)

<details>
<summary>任务状态机：成功、重试、失败与取消</summary>

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> RUNNING: 到期，抢占成功
    RETRY_WAIT --> RUNNING: 到期，重新抢占
    RUNNING --> SUCCEEDED: 正常完成且未取消
    RUNNING --> RETRY_WAIT: 可重试异常、过期租约或线程池拒绝
    RUNNING --> FAILED: 尝试耗尽或缺少 Handler
    PENDING --> CANCELLED: 请求取消
    RETRY_WAIT --> CANCELLED: 请求取消
    RUNNING --> CANCELLED: 执行前检测或异常收尾
```

- 六个状态均来自真实任务表；“重试等待”和“最终失败”不是同一状态。
- 运行中取消是合作式处理，不强制终止已经发出的外部请求。
- 当前存在“Handler 正常返回后才发现取消，采集运行结束但任务行仍 RUNNING”的分支；不能把图中的取消边理解成所有取消都已完整收尾。

源码：[状态更新 SQL](orange-server/src/main/java/com/orangejd/server/foundation/task/SystemTaskMapper.java) · [执行与取消分支](orange-server/src/main/java/com/orangejd/server/foundation/task/SystemTaskService.java)

</details>

采集节奏仍按任务分别配置：榜单默认上海时区周一 02:00；“week”是近期推送仓库按总 stars 排序，不是周增星差值。其他目录刷新周期与重试次数见[后台任务详解](docs/architecture/BACKGROUND_TASKS.md)。

| 模块 | 源码 | 职责 |
| --- | --- | --- |
| 采集入口 | [LeaderboardRefreshTask](orange-server/src/main/java/com/orangejd/server/task/LeaderboardRefreshTask.java) | 定时刷新与缺失快照补采 |
| 外部请求 | [GithubApiClient](orange-server/src/main/java/com/orangejd/server/foundation/external/GithubApiClient.java) | 外部 API 调用与错误处理 |
| 调度与恢复 | [SystemTaskService](orange-server/src/main/java/com/orangejd/server/foundation/task/SystemTaskService.java) | 派发、线程池、心跳、退避 |
| 原子状态变更 | [SystemTaskMapper](orange-server/src/main/java/com/orangejd/server/foundation/task/SystemTaskMapper.java) | 抢占、过期恢复与结果 SQL |

**取舍与边界：** MySQL 队列减少额外中间件，但轮询、争锁和共享数据库限制扩展；入队幂等不是副作用恰好一次。当前完成／失败 SQL 未绑定领取者 fencing，运行中取消也存在未完整收尾的分支。[展开采集周期、关键 SQL 与任务状态机 →](docs/architecture/BACKGROUND_TASKS.md)

<a id="deployment"></a>

## 06 / 核心技术四：部署与工程交付

**业务问题：** 本地能运行不等于服务器能重复部署；应用包回退也不等于数据库回退。

**技术设计：** 本地 Compose 编排五个服务；生产按手册使用 Nginx、HTTPS 与 systemd。构建生成版本清单与哈希，安装前检查资源和配置，再替换应用并执行健康验证；Flyway 管理结构版本。

### 6.1 本地与生产部署对照

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture/deployment-comparison.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/architecture/deployment-comparison-light.svg">
  <img alt="左侧为本地五服务 Docker Compose，右侧为生产 Linux 运维方案；区分浏览器直连与 Nginx 代理" src="docs/assets/architecture/deployment-comparison.svg" width="100%">
</picture>
前端构建后生成的静态文件由 Nginx 提供访问，用户发起的 API 请求和 WebSocket 请求通过 Nginx 反向代理到 Spring Boot 后端，后端以 JAR 包的形式运行，并通过 systemd 进行进程管理。
在版本更新方面，通过发布脚本完成后端构建、前端构建、发布包校验、应用备份和服务更新。
数据库结构则通过 Flyway 进行版本管理。例如后续新增一个业务表或者增加一个字段，不需要开发人员每次手动登录服务器修改数据库，而是通过新增版本迁移文件，使数据库结构能够跟随应用版本进行演进。
发布完成之后，再通过健康检查验证后端服务、MySQL 和 Redis 等关键依赖是否正常。
这样就形成了从本地开发、业务实现到生产部署和持续版本更新的一套完整工程流程。
- 本地五个容器是 web、admin、backend、mysql、redis；浏览器从 Vite 获取页面后，自行向映射的后端地址发请求，不由 Vue 静态服务执行请求。
- 生产图依据运维手册，Nginx 提供静态资源并代理 API/WS，systemd 管理 JAR；本次没有实时验证生产机器。
- MySQL/Redis 的存储卷、原生系统服务和应用文件备份分别有不同生命周期；安装脚本备份应用文件，不自动备份或回滚数据库。

源码：[Compose](compose.local.yml) · [Nginx](nginx.conf) · [systemd](scripts/orangejd.service) · [运维手册](docs/当前生产部署与运维手册.md)

### 6.2 版本发布

```mermaid
flowchart LR
  verify["构建与验证"] --> pack["发布包"]
  pack --> preflight["校验 / 备份"]
  preflight --> start["替换 / 启动"]
  start --> flyway["Flyway"]
  flyway --> health["健康检查"]
  health --> success["成功"]
  health -->|"失败"| restore["应用恢复"]
```

- **可追溯发布：** 构建产物包含版本清单与哈希，安装前执行资源、配置和包校验；启动后检查服务健康。
- **启动不等于就绪：** 本地只有 MySQL、Redis 配置了健康检查，前端等待后端容器启动，不保证 API 已就绪。
- **恢复边界：** 数据库备份是独立前置操作；安装脚本备份应用文件，不自动备份或回滚数据库。

| 入口 | 实现职责 |
| --- | --- |
| [compose.local.yml](compose.local.yml) | 服务名解析、端口、数据卷和开发联调 |
| [build-release.sh](scripts/build-release.sh) | 验证与构建可追溯发布包；默认拒绝脏工作区 |
| [install-release.sh](scripts/install-release.sh) | 安装校验、应用备份、启动与检查 |
| [迁移目录](orange-server/src/main/resources/db/migration) | Flyway 版本与结构变更 |

**取舍与边界：** 此流程适合当前单体部署；没有执行本次生产发布或实时服务器检查，不将部署手册当作在线验收报告。[展开本地、生产与发布架构 →](docs/architecture/DEPLOYMENT.md)

<a id="stack"></a>

## 07 / 技术栈与项目结构

| 层次 | 当前实现 |
| --- | --- |
| 后端与数据访问 | Java 21、Spring Boot 3.3.5、MyBatis 3.0.3、Flyway |
| Agent 与模型 | Spring AI 1.0.0、LangGraph4j 1.8.27；C 固定走图引擎 |
| 数据与检索 | MySQL；本地 Redis Stack，生产手册记载 Redis 8 系统服务；bge-m3 1024 维 |
| 前端 | Vue 3.5、Element Plus 2.14、Vite 8、Pinia、Axios |
| 交付 | Docker Compose、Nginx、HTTPS、systemd、Maven、前端自动检查 |

版本以 [pom.xml](pom.xml) 和两端 [用户端](orange-web/package.json) / [管理端](orange-admin/package.json) 依赖文件为准。本地 Compose 使用 MySQL 8.4，不能与生产手册、CI 中的 MySQL 8.0 混写。

```text
orange-common/   共享结果、异常、身份上下文与工具
orange-pojo/     Entity、DTO、VO
orange-server/   API、业务、客服、检索、任务、SQL 与数据库迁移
orange-web/      用户端
orange-admin/    管理后台
docs/architecture/   本文对应的详细设计与验证记录
scripts/        构建、安装、系统服务与维护工具
```

<a id="tradeoffs"></a>

## 08 / 技术选型与设计取舍

除已有 ADR 外，下表是基于当前实现的工程分析，不声称是当初决策的逐字记录。

| 选择 | 解决的问题 | 代价或替代方案 |
| --- | --- | --- |
| 模块化单体而非微服务 | 减少调用和部署复杂度 | 进程级故障隔离较弱 |
| MyBatis 而非隐藏 SQL 的数据访问方式 | 抢占与范围过滤 SQL 可审查 | 手工维护映射与查询；没有证据表明做过 JPA 性能对比 |
| WebSocket 而非反复轮询 | 及时通知在线用户 | 连接路由与投递可靠性需要额外设计 |
| 状态化 Agent 而非单次 RAG | 支持条件变更、指代与候选交接 | 状态版本和工具权限更复杂 |
| 混合召回 + RRF | 兼顾语义与术语，减少原始分值尺度影响 | 权重启发式，需消融验证 |
| Redis 搜索而非另设向量库 | 复用索引与运维基础设施 | 依赖搜索模块能力与索引一致性 |
| MySQL 任务队列而非专业 MQ | 持久化、恢复且无需新增 broker | 吞吐、隔离与投递语义有限 |
| Flyway 而非手工改库 | 结构变更可追踪、可校验 | 迁移兼容和数据恢复仍需人为设计 |
| 本地容器 + 生产系统服务 | 开发隔离和现有生产维护方式兼容 | 两套环境需要分别验证 |

<a id="validation"></a>

## 09 / 测试、评测与系统验证

前一轮（2026-12-03 14:37）在 **Java 21.0.7 / Maven 3.9.12** 下，对本地工作区执行 8 个选定测试类：**73 项通过，0 失败、0 错误、0 跳过**。覆盖 C 的判断、初筛、主 Agent、理解校验，以及融合公式、重排回退和任务服务。依赖主要使用替身或本机测试服务，不能用这些结果证明真实模型推荐质量或生产性能。

测试基线为 `cb451d44` 加本地未提交的 C 增量，不等于展示分支提交可直接复现全部 C 测试。命令、各类结果、CI 与未执行范围见[验证记录](docs/architecture/VALIDATION.md)。本轮只优化图示与文档，未重跑业务测试；上述 73 项仍是前一轮记录，不将架构图称为部署证明。

<a id="limits"></a>

## 10 / 已知局限与优化方向

- **检索质量：** 窗口、分块、代表片段和启发式权重可能遗漏资料；后续需要分场景标注集与消融，不先写效果提升百分比。
- **证据时效：** 引用可追溯到版本，不代表上游仓库当前仍保持同一能力；需持续更新并检测变化。
- **上下文与延迟：** 多轮理解仍可能出错，多次模型核验增加耗时；需要按实际会话评估，而不是把模拟测试速度当上线延迟。
- **任务与消息：** 旧 Worker、重复副作用、取消收尾和单 JVM Session 是已识别的边界；fencing、事务后事件或消息代理是改进方向，不是已完成功能。
- **生产验证：** C 的生产启用、真实负载、端到端页面验收与可公开运行截图尚未在本次确认。

<a id="quickstart"></a>

## 11 / 快速启动

安装 Docker（包含 Compose），从仓库根目录复制配置并启动：

```bash
cp .env.local.example .env.local
docker compose --env-file .env.local -f compose.local.yml up -d
```

| 服务 | 本地地址 |
| --- | --- |
| 用户端 | http://localhost:15173 |
| 管理端 | http://localhost:15174/admin/ |
| API 文档 | http://localhost:18080/swagger-ui/index.html |

空库首次创建管理员需在本地环境中提供 `ORANGE_ADMIN_BOOTSTRAP_USERNAME` 和强密码 `ORANGE_ADMIN_BOOTSTRAP_PASSWORD`，创建后移除一次性凭据；不使用仓库固定密码。模型密钥仅放本地或服务器环境文件。

停止服务：`docker compose --env-file .env.local -f compose.local.yml down`。不要为普通停机增加删除数据卷的参数。

以上是**此分支的平台基础环境启动**。客服 C 需要尚未发布的代码与迁移、访问授权、模型配置、兼容活动知识代际及中文词法索引；仅修改开关不能在本展示分支获得完整 C。[配置与部署细节](docs/architecture/DEPLOYMENT.md)

<a id="docs"></a>

## 12 / 详细技术文档与源码索引

| 文档 | 进一步查看 |
| --- | --- |
| [总体架构](docs/architecture/SYSTEM_ARCHITECTURE.md) | 命名、模块边界、数据流和实现状态 |
| [全栈业务](docs/architecture/BUSINESS_MODULES.md) | 真实作品调用链、DTO/VO、鉴权与消息时序 |
| [客服 C](docs/architecture/CUSTOMER_AGENT.md) | 完整图、节点、状态、工具和证据 |
| [混合检索](docs/architecture/HYBRID_RETRIEVAL.md) | 原文版本、离线构建、三路融合、公式和回退 |
| [后台任务](docs/architecture/BACKGROUND_TASKS.md) | 采集周期、状态机、租约、SQL 和重试 |
| [部署交付](docs/architecture/DEPLOYMENT.md) | 本地 Compose、生产手册、构建安装与恢复 |
| [验证记录](docs/architecture/VALIDATION.md) | 本次测试、文档校验和未验证项 |

## 13 / License

沿用项目原 README 的 MIT 标注。当前仓库未发现独立 LICENSE 文件；正式对外分发前应补齐许可证正文和正确的版权归属，不在本次文档整理中代填版权人。
