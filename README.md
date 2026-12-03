# OrangeVC · 对话式开源项目推荐与 AI 开发实践平台

OrangeVC 帮助学习者回答一个具体问题：**我想练一项技术，哪个开源项目值得做，依据是什么？** 用户可以浏览项目目录、AI 大赛和岗位能力参考，也可以让项目客服根据自己的目标筛选仓库。客服不仅要记住用户刚改了什么条件，还要说明推荐依据来自哪份资料、哪些条件尚未核实。

**从这里开始：** [客服如何决定何时搜索](#customer-b) · [客服 C 的探索模式](#customer-c) · [GitHub 采集与任务恢复](#tasks) · [本地运行](#run)

![OrangeVC 项目客服验收界面：左侧为会话，中间展示 Java 条件、候选项目和待核实信息](docs/images/customer-b-acceptance.png)

*本地界面验收截图，使用构造的 Java 示例项目。卡片分别显示已有分析和待核实条件；示例内容不代表真实仓库的评测结果。*

## 系统架构

后端是 **Java 21 + Spring Boot 模块化单体**：作品、推荐、客服和采集按职责组织，部署为一个应用。两个独立的 Vue 3 前端分别服务学习者和运营人员。

```mermaid
flowchart TB
  Web["Vue 用户端：发现、作品、项目客服"] --> API["Spring Boot：认证与 API"]
  Admin["Vue 管理端：审核、采集、诊断"] --> API
  API --> Content["作品发布与内容审核"]
  API --> Agent["Customer Agent：任务状态与工具路由"]
  API --> Jobs["采集与后台任务"]
  GH["GitHub 项目与 README"] --> Jobs
  Jobs --> DB[("MySQL：业务数据、知识原文与任务")]
  Content --> DB
  Agent --> DB
  Agent --> RAG["RAG-B：候选召回与项目取证"]
  RAG --> Index[("Redis 搜索与向量索引")]
  Agent --> Model["模型服务：意图理解与回答生成"]
```

### 一次作品发布，经过哪些层？

用户保存草稿和提交审核是两个动作：用户端先发 `POST /app/work`，再发 `POST /app/work/{id}/submit`。鉴权拦截器识别调用者；Controller 接收 DTO，Service 检查作品归属和当前状态，Mapper 负责写库。前端拿到的是详情 VO，而不是数据库实体。这样即使绕开页面直接请求，能否修改或提交仍由后端决定。

站内消息走另一条路径：[消息服务](orange-server/src/main/java/com/orangejd/server/service/impl/MessageServiceImpl.java)先写消息、更新会话，再通过 [WebSocket](orange-server/src/main/java/com/orangejd/server/websocket/WebSocketServer.java) 推给在线用户。实时推送用于及时提醒，历史消息以数据库记录为准。

源码：[用户鉴权](orange-server/src/main/java/com/orangejd/server/interceptor/JwtTokenAppInterceptor.java) · [作品 API](orange-server/src/main/java/com/orangejd/server/controller/app/AppWorkController.java) · [作品服务](orange-server/src/main/java/com/orangejd/server/service/impl/WorkServiceImpl.java)

<a id="customer-b"></a>

## 客服 B：从一句话到有依据的推荐

**什么时候可以开始搜？** 在推荐任务里，「我想找个项目」通常会触发追问；已有主题、语言，或已确认的功能／目标要求之一，就具备了初步搜索依据。它并非凑齐固定数量的字段就搜索：未解决的条件冲突优先澄清，普通待答问题可由用户选择「先看候选」跳过；用户只要求记录，或任务已暂停时，不会直接发起检索。首次遇到会显著影响筛选的问题，也可以先问一次。具体判断在 [CustomerTaskService](orange-server/src/main/java/com/orangejd/server/customer/CustomerTaskService.java)。

```mermaid
flowchart LR
  M["本轮消息 + 当前任务"] --> I["理解意图、解析指代、合并条件"]
  I --> Gate{"这轮要做什么？"}
  Gate --> Q["记录条件或追问"]
  Gate --> D["回答问题、查看详情或比较"]
  Gate --> R["可搜索：召回候选"]
  R --> E["在候选项目内取证并核验"]
  E --> A["展示候选、依据和待确认项"]
```

**多轮记忆不是拼接聊天记录。** 以三次连续输入为例，后端保留当前任务的条件、来源原话和修改前后的版本。「改成 Java」只替换语言，不应抹掉上一轮提出的 MCP 要求。

```mermaid
flowchart LR
  A["找 Python 的 Agent 项目"] --> S1["语言 Python；主题 Agent"]
  S1 --> B["还要支持 MCP"]
  B --> S2["保留主题与语言；新增 MCP"]
  S2 --> C["把语言改成 Java"]
  C --> S3["语言 Java；保留 Agent、MCP"]
```

会话按任务组织最近消息、摘要和关键原话；必要时回查历史。候选列表也有自己的记录，后续的「第二个」需要绑定到此前展示的列表。LEGACY 与 LangGraph4j 两种执行路径复用业务步骤；持久化任务和检查点不等于支持在任意一行代码处断点重放。源码：[会话编排](orange-server/src/main/java/com/orangejd/server/customer/CustomerConversation.java) · [需求更新](orange-server/src/main/java/com/orangejd/server/customer/CustomerRequirementService.java) · [推荐步骤](orange-server/src/main/java/com/orangejd/server/customer/CustomerRecommendationSteps.java)

### RAG-B：找到项目和证明项目满足条件，是两次检索

```mermaid
flowchart TB
  Doc["README 等项目资料"] --> Ch["按文档结构分块"]
  Ch --> Enc["bge-m3：1024 维向量"]
  Ch --> Body["正文和项目名称字段"]
  Enc --> Idx[("版本化索引")]
  Body --> Idx
  Ask["本轮查询"] --> Recall["向量 / 正文词法 / 名称召回"]
  Idx --> Recall
  Recall --> Rank["融合、过滤与可选重排"]
  Rank --> Pick["按用途选择候选项目"]
  Pick --> Scope["按候选文档 ID 再检索原文"]
  Scope --> Check["核验引用与需求，输出最多三个候选"]
```

向量检索找语义相近的描述；词法检索补足 MCP 一类精确术语；名称用于找到被点名的仓库。HNSW 混合路径按**各通道名次**而非原始相似度融合正文：令 `R(r) = 1/(60+r)`（未召回为 0），正文分为 `R(向量名次) + 0.2 × R(词法名次) + 明确点名奖励 0.1`。两条正文通道都没命中时，正文分为 0。可选 Reranker 超时或返回不完整时保留原排序。

**为什么还要取证？** 假设用户需要「Java、支持 MCP、能本地部署」，如下是核验示意，不是真实仓库的评测：

```mermaid
flowchart LR
  J["仓库语言元数据是 Java"] --> J1["语言条件有依据"]
  M["README 有 MCP 配置与用法"] --> M1["MCP 条件有原文可引"]
  L["只有仓库名包含 Local"] --> L1["本地部署仍待核实"]
```

即使仓库排在第一，也不能把相关性分数当作功能证明。实现：[Redis 检索](orange-server/src/main/java/com/orangejd/server/ragb/retrieval/RagBRedisStackRepository.java) · [实际正文融合公式](orange-server/src/main/java/com/orangejd/server/ragb/retrieval/RagBProjectEvidenceScorer.java) · [需求核验](orange-server/src/main/java/com/orangejd/server/customer/CustomerRequirementMatcher.java)。新手／职业项目的规则评分、趋势推荐 A 与客服 B 是不同路径，详见[推荐系统说明](docs/RECOMMENDATION_SYSTEM.md)。

<a id="customer-c"></a>

## 客服 C：区分探索、定向搜索和澄清（本地原型）

B 版解决「如何给出可核验的推荐」；C 版进一步处理「用户只有一个模糊方向时，应该怎么帮他找」。**本节描述本地开发版本，C 的实现未包含在本 README 所在分支中，不能用下方快速启动命令复现 C。**

| 用户怎么说 | C 的路由 | 系统为什么这样做 |
| --- | --- | --- |
| 「我刚学 Python，先给我看看」 | 探索（EXPLORE） | 语言和经验足以先看一批候选，不必为了开始浏览就硬编一个功能目标。 |
| 「找一个能把 PDF 转成 Markdown 的工具」 | 定向（TARGETED） | 已有具体用途，可以围绕该功能查资料，逐项核对证据。 |
| 修改要求后出现互斥的硬条件 | 澄清（CLARIFY） | 先确认冲突项，保留已经明确的其他条件，不替用户做取舍。 |

原型按搜索范围选择本地资料或可选的 GitHub 在线检索。它分批核对「项目 × 要求」，遇到关键条件证据不足时，会在时间和次数预算内补查；仍无证据就标为未知。限定「只看本地」时，不会因为结果不足就转去 GitHub。C 不计入下文的 B 版验收数据。

<a id="tasks"></a>

## GitHub 采集：应用重启后，谁来接手未完成的任务？

榜单采集不是在网页请求中同步完成。调度器按业务键入队，Worker 从 MySQL 的 `system_task` 条件抢占到期任务，再在任务线程池调用对应 Handler。榜单刷新代码默认上海时区周一 02:00，实际以环境配置为准；启动时还会检查本周快照是否缺失。不要把榜单的时间当作所有采集任务的时间。

```mermaid
flowchart LR
  Clock["定时刷新"] --> Queue[("MySQL 任务表")]
  Missing["启动时缺少快照"] --> Queue
  Queue --> Worker["Worker 抢占并续租"]
  Worker --> Handler["榜单处理器"]
  Handler --> Source["读取 GitHub 数据，更新快照"]
  Handler --> Report["记录结果或失败原因"]
```

下图是单条任务的生命周期。等待重试是可恢复状态，不等于最终失败：

```mermaid
stateDiagram-v2
  [*] --> PENDING
  PENDING --> RUNNING: 到期并抢占成功
  RUNNING --> SUCCEEDED: 完成
  RUNNING --> RETRY_WAIT: 可重试失败或租约过期
  RETRY_WAIT --> RUNNING: 到期后重新抢占
  RUNNING --> FAILED: 次数耗尽或无处理器
  PENDING --> CANCELLED: 取消
  RETRY_WAIT --> CANCELLED: 取消
  RUNNING --> CANCELLED: 执行器处理取消请求
```

业务键用于抑制重复入队，条件更新用于避免多个 Worker 同时领取同一条待办；心跳续租，异常退出后过期任务可被重新领取。可重试失败按退避时间调度。这提供的是**恢复与重试**，不是对外部副作用「恰好一次」的保证。

源码：[榜单调度](orange-server/src/main/java/com/orangejd/server/task/LeaderboardRefreshTask.java) · [任务执行与心跳](orange-server/src/main/java/com/orangejd/server/foundation/task/SystemTaskService.java) · [状态转换 SQL](orange-server/src/main/java/com/orangejd/server/foundation/task/SystemTaskMapper.java) · [为什么先用 MySQL 队列](docs/adr/0002-持久化后台任务.md)

## 部署与技术取舍

| 设计 | 为什么这样选 | 边界 |
| --- | --- | --- |
| [模块化单体](docs/adr/0001-采用模块化单体.md) + MyBatis | 两个前端共享一套领域逻辑；任务抢占、范围过滤等关键 SQL 可以直接审查。 | 模块按代码划分，不宣称为独立微服务。 |
| MySQL + Redis 搜索索引 | MySQL 保存原文和业务状态；Redis 负责可重建的检索结构。 | 切换嵌入模型需要相容的索引，不能混用不同模型的向量。 |
| 条件编排 + 受控工具 | 同一会话可选择追问、比较或推荐，限定何时能调用检索、能读取哪些项目。 | 模型不负责裁定权限，排序不能替代证据核验。 |
| [Flyway 迁移](docs/adr/0003-Flyway唯一结构来源.md) | 数据结构随版本演进，空库初始化和旧库升级使用同一套迁移。 | 回退应用包不会撤销已执行的数据库变更。 |

本地 Compose 使用 Redis Stack 容器；[生产运维手册](docs/当前生产部署与运维手册.md)记录的是 Nginx 提供 Vue 静态资源并反向代理到由 systemd 管理的 Java 应用，Redis 8 作为系统服务运行。这是两种部署方式，不要求生产照搬本地容器。发布与回退路径如下：

```mermaid
flowchart LR
  Build["构建：JAR + 两端静态资源"] --> Backup["备份现有版本与数据库"]
  Backup --> Install["安装发布包并重启应用"]
  Install --> Migrate["应用启动：Flyway 校验与迁移"]
  Migrate --> Smoke["检查健康、页面与关键接口"]
  Smoke -->|异常| Recover["按影响范围回退应用或恢复数据库"]
```

入口：[构建脚本](scripts/build-release.sh) · [安装脚本](scripts/install-release.sh) · [首次部署指南](docs/GitHub克隆与服务器数据库部署.md)

<a id="run"></a>

## 本地运行

安装 Docker（含 Compose），在仓库根目录执行：

```bash
cp .env.local.example .env.local
docker compose --env-file .env.local -f compose.local.yml up -d
```

打开[用户端](http://localhost:15173)、[管理端](http://localhost:15174/admin/)或 [Swagger](http://localhost:18080/swagger-ui/index.html)。停止服务用 `docker compose --env-file .env.local -f compose.local.yml down`。

**能打开首页不代表已启用 AI。** 新环境默认关闭 `CUSTOMER_ENABLED`、`RAG_B_ENABLED`、`RAG_B_RERANK_ENABLED` 和 `CUSTOMER_ALL_AUTHENTICATED_USERS`。体验客服 B 还需配置访问账号、模型凭据和可用的 B 索引；密钥仅放本地环境文件。参见[配置示例](.env.local.example)、[应用配置](orange-server/src/main/resources/application.yml)和[集成说明](docs/releases/2026-11-02-customer-ragb-integration.md)。

## 验证与已知边界

下表来自 [2026-11-02 客服 B 与 RAG-B 集成验收记录](docs/releases/2026-11-02-customer-ragb-integration.md)，不是本次文档修改重新跑出的结果。

| 验证对象 | 已有证据 | 不应据此推断 |
| --- | --- | --- |
| 后端与状态持久化 | 1058 项中 1053 通过，5 项条件未启用，0 失败／错误；隔离 MySQL、Redis Stack 参与测试。 | 220 次模拟模型对话用于验证状态与资源释放，不代表真实模型吞吐量。 |
| 用户端／管理端 | 分别通过 164／5 项单测；18 项 Playwright 用例通过，使用 API 替身。 | 未启用的真实身份云端验收不计为通过。 |
| 数据库演进 | 在隔离库验证空库迁移至 V46、备份恢复后升级及重复迁移。 | 不代表生产数据库已经升级或做过同样演练。 |

可直接阅读[多轮对话回归](orange-server/src/test/java/com/orangejd/server/customer/CustomerGraphConversationRegressionTest.java)、[会话持久化测试](orange-server/src/test/java/com/orangejd/server/customer/CustomerGraphPersistenceTest.java)和[任务执行测试](orange-server/src/test/java/com/orangejd/server/foundation/task/SystemTaskServiceTest.java)。[推荐效果评测](docs/RECOMMENDATION_EVALUATION.md)单列了样本与比较口径：当前没有证据表明这组融合权重普遍最优，也没有把用户行为训练的排序模型列为已实现能力。

## License

MIT
