# 系统架构与实现状态

[返回 README 架构图](../../README.md#architecture) · [全栈业务](BUSINESS_MODULES.md) · [客服 C](CUSTOMER_AGENT.md) · [部署](DEPLOYMENT.md)

## 1. 命名与边界

BigOrange 是 GitHub 仓库名，OrangeVC 是产品名；`orangejd` 仍用于 Java 包、构建产物和运维标识，不表示三个独立产品。后端由多个 Maven 模块组成，但运行时是一个 Spring Boot 应用。前端用户端与管理端独立构建，生产由 Nginx 提供静态资源。

## 2. 模块和数据所有权

| 模块 | 输入／输出 | 数据权威来源 | 源码入口 |
| --- | --- | --- | --- |
| 身份与业务接口 | HTTP 请求 → 校验身份 → 业务结果 | MySQL 用户、作品和会话记录 | [Controller](../../orange-server/src/main/java/com/orangejd/server/controller)、[Interceptor](../../orange-server/src/main/java/com/orangejd/server/interceptor) |
| 业务对象 | DTO 接收请求、Entity 表达记录、VO 提供展示 | Service 校验后写入 | [orange-pojo](../../orange-pojo/src/main/java/com/orangejd/pojo) |
| 目录与推荐 | 采集快照、规则评分 → 已发布列表或趋势建议 | MySQL 目录，模型建议不能替代真实候选来源 | [service](../../orange-server/src/main/java/com/orangejd/server/service) |
| 客服 C | 用户消息 → 结构化需求、检索、判断、取证和卡片 | 服务端需求版本、证据原文；模型只提出建议 | [开发版设计](CUSTOMER_AGENT.md) |
| 知识基础设施 | 原文版本 → 分块和索引 → 项目证据 | MySQL 原文／版本；Redis 保存可重建索引 | [ragb](../../orange-server/src/main/java/com/orangejd/server/ragb) |
| 后台任务 | 触发 → 幂等入队 → 领取 → Handler → 结果 | MySQL system_task 和 ingestion_run | [foundation/task](../../orange-server/src/main/java/com/orangejd/server/foundation/task)、[foundation/ingestion](../../orange-server/src/main/java/com/orangejd/server/foundation/ingestion) |
| 实时通知 | 持久化消息 → 在线推送 | 历史以 MySQL 为准，Session 只在当前 JVM | [websocket](../../orange-server/src/main/java/com/orangejd/server/websocket) |

MyBatis 是应用内部数据访问组件，不是额外服务。Scheduler、执行器、Agent 节点和工具也运行在当前应用中。逻辑图内分组不应被读作独立部署边界。Nginx 处理 TLS 与转发，不负责判定用户是否有权编辑作品或读取客服会话。

## 3. 为什么保持模块化单体

[ADR 0001](../adr/0001-采用模块化单体.md)记录了当前部署维护成本的取舍。[架构基线](BASELINE.md)定义依赖方向和渐进治理：不能为了让检查通过就不断扩大旧债务白名单。

当前共享数据库与进程降低了联调成本，但也意味着模型调用、采集和业务请求会竞争资源。任务线程池、调用预算与超时是局部约束，不等于多机隔离、自动容灾或高吞吐保证。后续是否引入专业消息队列、独立索引服务或拆分应用，应根据测量结果决定。

## 4. 五种状态不能混写

| 状态 | 当前实例 | 能否据此宣称已上线 |
| --- | --- | --- |
| 已在分支代码中实现 | 基础业务、任务中心、通用知识基础设施 | 不能，仍需环境与部署确认 |
| 已实现但默认关闭 | 客服总入口、共享检索与可选重排等开关 | 不能，配置需单独核对 |
| 本地已测试 | 2026-12-03 的 73 项选定测试 | 仅说明测试范围内的开发快照行为 |
| 有生产运维记录 | Nginx、HTTPS、systemd、原生 Redis 方案 | 只表示手册记录，本次未实时检查 |
| 本地开发／实验 | C 新增类、V47/V48、中文词法准备；README 知识单元实验 | 未随本次文档发布，不将实验管线写成当前正式替换方案 |

## 5. 展示分支的源码阅读约定

本次只发布 README 与设计文档，业务代码仍来自展示分支原基线。所有可点击源码链接均指向该分支实际存在的文件；**存在该文件不代表其中已包含本地 C 新增方法**。

C 专属且尚未发布的文件以代码路径标识，不生成失效链接。图、公式、节点和测试说明基于本地核查；这些资料支持解释设计，但不能代替可复现的 C 代码发布。未来需要另外审核 C 代码、迁移、配置和测试，不能为方便展示把整份未审查的本地工作区直接推送。

## 6. C 开发版尚未发布的配套内容

2026-12-03 第二轮图示复核时，展示分支基线为 `0baaa305`。以下是本地增量与分支代码的主要差别，不是可省略的启动步骤：

| 范围 | 尚未随展示分支发布的内容 |
| --- | --- |
| 理解与项目检索 | `CustomerVariant`、`CustomerUnderstanding`、`CustomerKnowledge`、`CustomerKnowledgeMapper` |
| 判断与主 Agent | `CustomerJudge`、`CustomerQuestionPolicy`、`CustomerMainAgent` |
| GitHub 取证 | `CustomerLiveFallback`、`CustomerGithubProjects`、`CustomerGithubSnapshotMapper` |
| 数据迁移 | `V47__customer_variants.sql`、`V48__customer_github_snapshots.sql` |
| 中文词法索引 | `scripts/prepare-c-lexical-index.ps1` 及 `RagBRedisStackRepository.customerRoutes` 等新增方法 |
| 既有文件中的增量 | `CustomerStore`、`CustomerConversation`、`LangGraphCustomerEngine`、Mapper、配置、API、前端路由与界面中的 C 支持 |

旧原型 `CustomerCRecommendation / CustomerCRequirementCheck / CustomerCSearchMode` 也存在于本地，但不是本页 U1 → U2 → Main 的主链路。不得只上传几个新增类就声称完成 C 发布，仍需审核配套配置、迁移、索引和测试。
