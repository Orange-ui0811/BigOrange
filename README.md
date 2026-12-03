# OrangeVC · AI 项目发现与开发实践平台

OrangeVC 面向学习者与项目创作者，连接**开源项目发现、作品发布、AI 大赛、岗位能力参考和对话式项目推荐**。用户不仅能找到相关仓库，还能围绕自己的目标持续修改要求，查看哪些项目事实已有来源、哪些条件仍待核实。

仓库名为 **BigOrange**，产品名为 **OrangeVC**；`OrangeJD / orangejd` 是包名、构建与运维标识。平台采用 Java 与 Vue 的模块化单体架构；客服 C 将多轮需求管理、受控检索与证据核验分开实现。

[项目与运行入口](#overview) · [总体架构](#architecture) · [技术栈](#stack) · [全栈业务](#business) · [客服 C 与检索](#agent) · [后台任务](#tasks) · [部署](#deployment) · [测试](#validation) · [启动](#quickstart) · [文档索引](#docs)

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

```mermaid
flowchart TB
  user["用户 / 管理员"] --> edge["Nginx · HTTPS"]
  edge --> web["Vue 用户端 / 管理端"]
  web -->|"REST / WebSocket 经 Nginx"| api
  subgraph backend["Spring Boot 模块化单体"]
    api["JWT 鉴权、REST API、WebSocket"] --> content["账号、作品、消息"]
    api --> catalog["项目目录、榜单、趋势推荐"]
    api --> agent["Customer Agent C：开发版"]
    agent --> retrieval["共享知识索引与 C 项目检索"]
    catalog --> scheduler["采集协调与持久化任务"]
    scheduler --> worker["任务执行器 / GitHub 采集"]
    content --> mapper["MyBatis"]
    agent --> mapper
    worker --> mapper
  end
  mapper --> db[("MySQL：业务、任务、原文与版本")]
  retrieval --> db
  retrieval --> redis[("Redis：向量与文本索引")]
  worker -.-> github["GitHub API"]
  agent -.-> model["LLM"]
  retrieval -.-> embedding["Embedding / 可选 Reranker"]
  content -.-> oss["OSS / 文件存储"]
```

采用模块化单体是已有[架构决策](docs/adr/0001-采用模块化单体.md)：当前规模下减少服务拆分、分布式调用和部署维护成本，同时通过分层和模块边界控制耦合。代价是共享进程的资源与故障边界，不能据此宣称已经具备多实例高可用。[展开模块职责与数据流 →](docs/architecture/SYSTEM_ARCHITECTURE.md)

<a id="stack"></a>

## 03 / 技术栈与项目结构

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

<a id="business"></a>

## 04 / 核心技术一：全栈业务开发

**业务问题：** 页面隐藏按钮不能代替权限控制；保存草稿、提交审核和展示结果也不应混为一次数据库写入。

**技术设计：** Vue API 层发送请求，JWT 拦截器恢复身份，Controller 接收 DTO，Service 检查当前账号、作品归属和状态，Mapper 执行 SQL；Entity 表达持久化数据，VO 表达页面需要的结果。

```mermaid
flowchart LR
  vue["Vue"] --> jwt["JWT"]
  jwt --> controller["Controller"]
  controller --> service["Service"]
  service --> mapper["Mapper"]
  mapper --> mysql[("MySQL")]
  mysql --> vo["VO / Result"]
  vo --> vue
```

**核心实现：** `POST /app/work` 对应 `AppWorkController.create → WorkServiceImpl.create`；后续 `POST /app/work/{id}/submit` 单独触发提交审核。客户端只提供业务参数，不能通过传入另一个用户 ID 获得他人的作品操作权限。

实时消息先经 HTTP 接口持久化，再调用 WebSocket 推送。连接通过短时 ticket 建立；`ConcurrentHashMap` 保存本 JVM 中的在线 Session，离线用户仍从数据库读取历史。推送在事务方法返回前发生，**不是 afterCommit 事件**；多实例连接路由、可靠投递和提交后推送是后续改进方向。

| 模块 | 核心入口 | 职责 |
| --- | --- | --- |
| 认证 | [JwtTokenAppInterceptor](orange-server/src/main/java/com/orangejd/server/interceptor/JwtTokenAppInterceptor.java) | 验证请求身份 |
| 作品 | [WorkServiceImpl](orange-server/src/main/java/com/orangejd/server/service/impl/WorkServiceImpl.java) | 归属、状态与业务写入 |
| 消息 | [MessageServiceImpl](orange-server/src/main/java/com/orangejd/server/service/impl/MessageServiceImpl.java)、[WebSocketServer](orange-server/src/main/java/com/orangejd/server/websocket/WebSocketServer.java) | 历史记录与在线通知 |

[展开请求参数、SQL、WebSocket 认证和时序图 →](docs/architecture/BUSINESS_MODULES.md)

<a id="agent"></a>

## 05 / 核心技术二：Customer Agent C 与混合检索

**业务问题：** 用户可能只知道技术方向，也可能在下一轮修改硬条件。直接“检索一次再生成答案”无法处理候选快照是否失效、应该追问什么、以及推荐理由有没有原文依据。

**技术设计：** U1 管需求，U2 管检索，Java 管条件路由，判断 Agent 选择值得补充的信息，Main Agent 在限定项目内取证。模型提出结构化建议，服务端校验后才更新状态或接受卡片。

### 5.1 客服 C 执行架构

```mermaid
flowchart TD
    U["用户输入或回答上一问"] --> C["U1：解析指代，更新本任务的五类需求"]
    C --> R{"本轮如何继续"}
    R -->|"找项目，新增或更改条件"| K["U2：重新检索、按项目去重、初筛"]
    R -->|"先看看，需求未变且快照有效"| TOP["按原排序交接前五"]
    R -->|"零结果后明确全部保留"| KEEP["确认保留条件，结束本轮"]
    R -->|"项目详情或其他意图"| OLD["沿用详情、澄清或引导流程"]
    K --> N{"Java：截断前候选数与检索状态"}
    N -->|"超过 5 个"| JM["判断 Agent · 多候选：检查信息缺口与候选差异"]
    JM -->|"有值得补充的信息"| ASK["只问一个问题，保存待回答事项"]
    JM -->|"先看结果、已问两轮或没有有用问题"| TOP
    TOP --> MAIN["Main Agent：按项目取证、核验、出卡"]
    N -->|"1 至 5 个"| MAIN
    N -->|"库内正常零命中"| JH["判断 Agent · 库内零命中：说明内部范围，保留条件"]
    JH --> MAIN
    N -->|"零个已确认，检索未完成"| ERR["说明未完成原因，保留条件"]
    MAIN -->|"取得正式卡或待核实备选"| OUT["返回一次最终结果并保存"]
    MAIN -->|"库内已查完，允许 GitHub 兜底"| GH["GitHub 搜索与仓库原文核验"]
    GH -->|"取得正式卡或待核实备选"| OUT
    MAIN -->|"仅查库内，正常查完仍无结果"| JF["判断 Agent · 最终无结果：是否建议调整一项条件"]
    GH -->|"正常查完仍无可展示项目"| JF
    GH -->|"限流、超时或资料未取全"| ERR
    JF --> OUT
    ERR --> OUT
    ASK --> OUT
    KEEP --> OUT
```

取得备选不必然终止：允许外查、当前交接名单完成核验且无正式卡时，仍会尝试 GitHub；图中“库内已查完”指本轮交接名单，不表示初筛窗口或全库已经穷尽。

### 5.2 多轮状态与上下文

五类信息分别是**使用目的、项目方向、技术或组件、功能、使用条件**，并区分 HARD、SOFT、BACKGROUND。它们不是必须填满的表单。“我会 Java”是背景，“只接受 Java”才是硬限制。

例如：`Python + Agent` → 新增 `MCP` → 将 `Python` 替换为 `Java`，语言改变但 MCP 保留；有效条件改变后递增需求版本，旧检索快照不能继续冒充新条件的结果。相反，“先看看”没有新增条件且快照有效时，应复用原排序前五。

最近原话、摘要、待回答问题、需求事件和候选快照各有职责；图检查点是执行记录，**不等于完整业务状态，也不保证重启后自动续跑**。当前恢复路径会将未完成运行标为中断。[展开节点、需求字段与状态图 →](docs/architecture/CUSTOMER_AGENT.md)

### 5.3 混合检索与项目取证

```mermaid
flowchart LR
  query["有效需求"] --> recall["三路召回"]
  recall --> rank["项目融合 / 重排"]
  rank --> screen["初筛计数"]
  screen --> scoped["限定项目取证"]
  scoped --> check["逐项核验"]
  check --> cards["正式卡 / 备选"]
```

C 当前走 `CustomerKnowledge → customerRoutes`，复用共享知识基础设施，并非重命名旧检索链。文档按结构分块，使用 bge-m3 1024 维向量；C 正文检索明确启用 Redis 中文 BM25。名称命中只提供身份线索，不直接成为事实证据。

项目级融合为 `R(vector) + 0.2 × R(BM25) + 点名奖励`，其中 `R(r)=1/(60+r)`，该路未命中为 0；明确点名且名称通道命中时奖励 0.1。可选重排失败整体保留原序。**初筛计数、交接前五和最终出卡是三个阶段，不能混为一个 TopK。**

“Java”可由元数据支持，“MCP 用法”需要具体正文，“仓库名字含 Local”不能证明离线部署。证据绑定文档、版本、片段、哈希和原文偏移；未知不等于满足，未完成不等于无结果。[展开离线构建、融合数值例子和证据图 →](docs/architecture/HYBRID_RETRIEVAL.md)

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

## 06 / 核心技术三：数据采集与持久化后台任务

**业务问题：** 外部 API 会失败，进程可能中断，调度器也可能重复触发。只有定时器和进程内线程，无法说明任务是否完成或是否应重试。

**技术设计：** Scheduler 按业务键入队；MySQL 条件 UPDATE 原子抢占，Spring 管理的线程池执行 Handler；心跳续租、结果落库、失败退避和过期恢复分别处理不同故障。

```mermaid
flowchart LR
  trigger["定时 / 手动触发"] --> queue[("任务表")]
  queue --> claim["原子抢占"]
  claim --> pool["线程池"]
  pool --> handler["Handler"]
  handler --> github["GitHub REST API"]
  github --> snapshot["处理与快照"]
  snapshot --> db[("业务库")]
  handler --> result["结果 / 重试"]
  result --> queue
```

**核心实现：** 任务有 PENDING、RUNNING、RETRY_WAIT、SUCCEEDED、FAILED、CANCELLED；抢占先增加 attempts，失败退避为 `min(1800, 15 × 2^min(attempts,7))` 秒。榜单、新手目录、README 同步的重试次数和刷新周期并不相同。榜单默认上海时区周一 02:00；“week”查询是近期推送仓库按总 stars 排序，**不是计算一周增星量**。

| 模块 | 源码 | 职责 |
| --- | --- | --- |
| 采集入口 | [LeaderboardRefreshTask](orange-server/src/main/java/com/orangejd/server/task/LeaderboardRefreshTask.java) | 定时刷新与缺失快照补采 |
| 外部请求 | [GithubApiClient](orange-server/src/main/java/com/orangejd/server/foundation/external/GithubApiClient.java) | 外部 API 调用与错误处理 |
| 调度与恢复 | [SystemTaskService](orange-server/src/main/java/com/orangejd/server/foundation/task/SystemTaskService.java) | 派发、线程池、心跳、退避 |
| 原子状态变更 | [SystemTaskMapper](orange-server/src/main/java/com/orangejd/server/foundation/task/SystemTaskMapper.java) | 抢占、过期恢复与结果 SQL |

**取舍与边界：** MySQL 队列减少额外中间件，但轮询、争锁和共享数据库限制扩展；入队幂等不是副作用恰好一次。当前完成／失败 SQL 未绑定领取者 fencing，运行中取消也存在未完整收尾的分支。[展开采集周期、关键 SQL 与任务状态机 →](docs/architecture/BACKGROUND_TASKS.md)

<a id="deployment"></a>

## 07 / 核心技术四：部署与工程交付

**业务问题：** 本地能运行不等于服务器能重复部署；应用包回退也不等于数据库回退。

**技术设计：** 本地 Compose 编排五个服务；生产按手册使用 Nginx、HTTPS 与 systemd。构建生成版本清单与哈希，安装前检查资源和配置，再替换应用并执行健康验证；Flyway 管理结构版本。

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

本地只有 MySQL、Redis 配置了健康检查；前端等待后端容器启动，不保证 API 已就绪。生产手册记录 Redis 8 系统服务，而不是本地 Redis Stack 容器。**数据库备份是独立前置操作**，不能因为安装脚本备份了 JAR、前端和配置，就声称它自动备份了数据库。

| 入口 | 实现职责 |
| --- | --- |
| [compose.local.yml](compose.local.yml) | 服务名解析、端口、数据卷和开发联调 |
| [build-release.sh](scripts/build-release.sh) | 验证与构建可追溯发布包；默认拒绝脏工作区 |
| [install-release.sh](scripts/install-release.sh) | 安装校验、应用备份、启动与检查 |
| [迁移目录](orange-server/src/main/resources/db/migration) | Flyway 版本与结构变更 |

**取舍与边界：** 此流程适合当前单体部署；没有执行本次生产发布或实时服务器检查，不将部署手册当作在线验收报告。[展开本地、生产与发布架构 →](docs/architecture/DEPLOYMENT.md)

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

2026-12-03 在 **Java 21.0.7 / Maven 3.9.12** 下，对本地工作区执行 8 个选定测试类：**73 项通过，0 失败、0 错误、0 跳过**。覆盖 C 的判断、初筛、主 Agent、理解校验，以及融合公式、重排回退和任务服务。依赖主要使用替身或本机测试服务，不能用这些结果证明真实模型推荐质量或生产性能。

测试基线为 `cb451d44` 加本地未提交的 C 增量，不等于展示分支提交可直接复现全部 C 测试。命令、各类结果、CI 与未执行范围见[验证记录](docs/architecture/VALIDATION.md)。本次不沿用历史全量通过数量冒充新测试，也不将架构图称为部署证明。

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
