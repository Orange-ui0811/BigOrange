# OrangeVC｜从学习目标到可验证的开源项目

OrangeVC 是一个面向 AI 开发学习者的项目发现平台。用户既可以从 GitHub 榜单、新手项目和岗位能力要求里挑项目，也可以直接问客服 C：**「我想做一个 RAG 项目，公司的 PDF 不能传到外网，有哪个仓库值得试？」** 平台要解决的不只是“搜到哪些仓库”，还包括“用户改了什么条件”和“仓库原文能不能证明它符合要求”。

[产品与系统](#platform)　·　[客服 C 架构图](#customer-c)　·　[真实对话案例](docs/customer-c-walkthrough.md)　·　[采集与恢复](#jobs)　·　[部署与运行](#run)

### 从这里开始展示

| 顺序 | 屏幕上打开什么 | 这一站回答什么问题 |
| --- | --- | --- |
| ① 约 1 分钟 | [平台分工](#platform) | 用户去哪找项目？两个前端和一个 Java 后端如何配合？ |
| ② 约 2 分钟 | [客服 C 架构图](#customer-c) | 跟着一条推荐走：谁记需求，谁决定要不要追问，谁负责给证据？ |
| ③ 约 1 分钟 | [同一轮追问，两种回答](docs/customer-c-walkthrough.md#compare) | 为什么“文档不能出内网”要重搜，而“先看看”不必重搜？ |
| ④ 约 1 分钟 | [任务恢复](#jobs) → [部署](#run) | GitHub 采集中途宕机怎么办？换一个版本如何部署？ |

<a id="platform"></a>

## 01 / 平台：用户从哪里开始选项目？

| 用户要做什么 | 平台怎么支持 | 可展开的实现 |
| --- | --- | --- |
| 没有方向，先找值得做的项目 | 从 GitHub 榜单、新手目录或职业项目目录浏览，而不是从一句空白提示词开始。 | [榜单](orange-web/src/views/Leaderboard.vue) · [新手目录](orange-web/src/views/BeginnerProjects.vue) · [职业项目](orange-web/src/views/CareerProjects.vue) |
| 已有目标，判断项目是否适合自己 | AI 大赛提供练习场景，岗位要求提供能力参照；项目客服把用户自己的要求与仓库资料逐项比对。 | [职业成长入口](orange-web/src/views/CareerCenter.vue) · [推荐案例](docs/customer-c-walkthrough.md) |
| 已经完成项目，展示自己的作品 | 用户保存草稿，再提交审核；后端检查归属和状态，管理端处理审核。 | [作品 API](orange-server/src/main/java/com/orangejd/server/controller/app/AppWorkController.java) · [作品服务](orange-server/src/main/java/com/orangejd/server/service/impl/WorkServiceImpl.java) |

平台采用 **Vue 双前端 + Java 21 / Spring Boot 模块化单体**。用户端负责发现与发布，管理端负责审核与运营。MySQL 保存业务记录和后台任务；Redis 搜索索引用于检索项目资料。这里选择[模块化单体](docs/adr/0001-采用模块化单体.md)，是为了让这些模块共享同一套部署和数据管理流程，而不是为了展示微服务数量。

<a id="customer-c"></a>

## 02 / 客服 C：什么时候问，什么时候搜，谁来证明？

沿着图先看三个节点：**U1 记住用户的要求 → Java 根据初筛结果分流 → Main Agent 回到仓库原文取证**。判断 Agent 只在有必要时介入：候选很多时判断问什么，正常查空时说明范围或建议下一步。它不替用户放宽要求，也不负责证明项目具备某项能力。

```mermaid
flowchart TD
    U["用户输入或回答上一问"] --> C["U1：解析指代，更新本任务的五类需求"]
    C --> R{"本轮如何继续"}
    R -->|"找项目，新增或更改条件"| K["U2：重新检索、按项目去重、初筛"]
    R -->|"先看看，需求未变且快照有效"| TOP["按原排序交接前五"]
    R -->|"零结果后明确全部保留"| KEEP["确认保留条件，结束本轮"]
    R -->|"项目详情或其他意图"| OLD["沿用详情、澄清或引导流程"]

    K --> N{"Java：截断前候选数与检索状态"}
    N -->|"超过 5 个"| JM["判断 Agent · 多候选<br/>检查五类信息缺口与候选差异"]
    JM -->|"有值得补充的信息"| ASK["只问一个问题，保存待回答事项"]
    JM -->|"先看结果、已问两轮或没有有用问题"| TOP
    TOP --> MAIN["Main Agent：按项目取证、核验、出卡"]
    N -->|"1 至 5 个"| MAIN
    N -->|"库内正常零命中"| JH["判断 Agent · 库内零命中<br/>写一句内部范围说明，保留原条件"]
    JH --> MAIN
    N -->|"零个已确认，检索未完成"| ERR["说明未完成原因，保留条件"]

    MAIN -->|"取得正式卡或待核实备选"| OUT["返回一次最终结果并保存"]
    MAIN -->|"库内已查完，允许 GitHub 兜底"| GH["GitHub 搜索与仓库原文核验"]
    GH -->|"取得正式卡或待核实备选"| OUT
    MAIN -->|"仅查库内，正常查完仍无结果"| JF["判断 Agent · 最终无结果<br/>决定是否建议调整一项条件"]
    GH -->|"正常查完仍无可展示项目"| JF
    GH -->|"限流、超时或资料未取全"| ERR
    JF --> OUT
    ERR --> OUT
    ASK --> OUT
    KEEP --> OUT
```

**① 上下文。** U1 区分五类信息：使用目的、项目方向、技术或组件、功能、使用条件。用户说「做公司手册问答，文档不能出内网」，前半句是用途，后半句是使用条件。系统不要求填满五项才开始找；只有答案可能改变候选时，追问才有价值。

**② 路由。** Java 数的是**本轮检索窗口里、截断前、按项目去重并通过初筛的候选**，不是命中文档的条数。恰好 5 个直接进入核验；超过 5 个才判断是否追问。用户说「先看看」，且条件未变、快照仍有效时，交接原排序前五。**交接五个，不代表最终一定展示五张卡。**

**③ 取证。** 项目名里有“本地”不等于支持离线部署。Main Agent 要在该项目原文中找依据；用途有依据但硬条件无法确认时，可以标为待核实备选。库内正常查空且允许外查，才能走 GitHub 兜底；检索超时则应说“没查完”，而不是“没有这样的项目”。

**接下来可以点：** [改条件 vs. 先看看](docs/customer-c-walkthrough.md#compare) · [正常查空 vs. 没查完](docs/customer-c-walkthrough.md#empty)。图与案例来自客服 C 开发版；本展示分支包含讲解资料，不包含 C 的可运行实现。

<a id="jobs"></a>

## 03 / 项目数据：刷新榜单时，服务重启了怎么办？

榜单刷新不是由用户打开页面时临时抓取。调度器将任务按业务键写入 MySQL；Worker 用条件更新领取到期任务，执行时用心跳续租。若 Worker 中途退出，租约过期后任务可以重新领取。这样下次启动能接手旧任务，不必猜上一轮跑到了哪一步。

| 在屏幕上看哪里 | 能看到什么 |
| --- | --- |
| [榜单调度入口](orange-server/src/main/java/com/orangejd/server/task/LeaderboardRefreshTask.java) | 定时刷新，以及启动时检查本周快照是否缺失。 |
| [任务状态 SQL](orange-server/src/main/java/com/orangejd/server/foundation/task/SystemTaskMapper.java) | 哪些状态可以抢占，过期的 RUNNING 如何回到 RETRY_WAIT。 |
| [执行与重试](orange-server/src/main/java/com/orangejd/server/foundation/task/SystemTaskService.java) · [对应测试](orange-server/src/test/java/com/orangejd/server/foundation/task/SystemTaskServiceTest.java) | 心跳、失败退避以及何时停止重试。可恢复不等于外部操作恰好执行一次。 |

<a id="run"></a>

## 04 / 部署与运行

**开发环境**用 Docker Compose 启动两个前端、后端、MySQL 和 Redis Stack。**生产部署**由 Nginx 提供前端静态文件并反向代理到 systemd 管理的 Java 服务；[运维手册](docs/当前生产部署与运维手册.md)记录的是系统服务形式的 Redis 8。Flyway 随应用版本迁移数据库，因此**回退 JAR 不等于回退数据库**。

<details>
<summary>展开：运行此分支的平台基础功能</summary>

```bash
cp .env.local.example .env.local
docker compose --env-file .env.local -f compose.local.yml up -d
```

启动后打开[用户端](http://localhost:15173)、[管理端](http://localhost:15174/admin/)或 [API 文档](http://localhost:18080/swagger-ui/index.html)。以上命令不启动客服 C 开发版。停止服务：`docker compose --env-file .env.local -f compose.local.yml down`。

</details>

[构建脚本](scripts/build-release.sh) · [安装脚本](scripts/install-release.sh) · [数据库迁移设计](docs/adr/0003-Flyway唯一结构来源.md) · [返回客服 C 架构图](#customer-c)

## License

MIT
