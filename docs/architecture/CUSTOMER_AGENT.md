# Customer Agent C：需求状态、条件路由与受控取证

[返回项目首页](../../README.md) · [混合检索实现](HYBRID_RETRIEVAL.md)

本文依据 2026-12-03 本地工作区代码说明客服 C。实现包含尚未发布的增量；可点击源码链接指向分支内已有的基础文件，不代表其中已经包含 C 方法。本地新增类仅标识名称，目录为 `orange-server/src/main/java/com/orangejd/server/customer/`，测试位于对应 `src/test/java`。下述能力是开发实现，不代表生产环境已启用；发布边界见[总体架构](SYSTEM_ARCHITECTURE.md)。

## 1. 问题与职责分工

一次项目咨询需要处理三个不同的问题：用户到底改变了什么要求；当前资料是否足够开始推荐；候选项目是否真的满足要求。客服 C 将它们分配给不同职责，而不是让一个提示词同时决定全部事情。

| 部分 | 主要职责 | 不负责什么 |
| --- | --- | --- |
| U1：指代与需求理解 | 从本轮原话提出结构化变更，Java 校验并应用。 | 不凭历史摘要新增要求，不直接给出推荐。 |
| U2：项目检索与初筛 | 查询规划、三路召回、项目去重、可选重排、初筛及快照。 | 不把文档命中数量当作项目数量，不把初筛当成最终制卡。 |
| Java 路由 | 根据意图、候选数、完成状态和快照版本选择下一步。 | 不把检索失败解释成没有匹配项目。 |
| 判断 Agent | 候选较多时选一个有价值的问题；查空时说明范围或建议调整。 | 不修改用户条件，不负责证明项目功能。 |
| Main Agent 与工具执行器 | 在限定项目内读取原文，核验陈述与条件，提交正式卡或待核实备选。 | 不允许模型任意指定未授权的项目或凭空制造引用。 |

### 执行流程

图中的 U1、U2 是业务阶段；“Java”表示程序执行的确定性分流；GitHub 搜索和核验由主 Agent 的受控工具路径完成，不是独立部署的服务。

```mermaid
flowchart TD
    U["用户输入或回答上一问"] --> C["U1：解析指代，更新本任务的五类需求"]
    C --> R{"本轮如何继续"}
    R -->|"找项目，新增或更改条件"| K["U2：重新检索、按项目去重、初筛"]
    R -->|"先看看，需求未变且快照有效"| TOP["按原排序交接前五"]
    R -->|"零结果后明确全部保留"| KEEP["确认保留条件，结束本轮"]
    R -->|"项目详情或其他意图"| OLD["沿用详情、澄清或引导流程"]

    K --> N{"Java：截断前候选数与检索状态"}
    N -->|"超过 5 个"| JM["判断 Agent · 多候选：检查五类信息缺口与候选差异"]
    JM -->|"有值得补充的信息"| ASK["只问一个问题，保存待回答事项"]
    JM -->|"先看结果、已问两轮或没有有用问题"| TOP
    TOP --> MAIN["Main Agent：按项目取证、核验、出卡"]
    N -->|"1 至 5 个"| MAIN
    N -->|"库内正常零命中"| JH["判断 Agent · 库内零命中：写一句内部范围说明，保留原条件"]
    JH --> MAIN
    N -->|"零个已确认，检索未完成"| ERR["说明未完成原因，保留条件"]

    MAIN -->|"取得正式卡或待核实备选"| OUT["返回一次最终结果并保存"]
    MAIN -->|"库内已查完，允许 GitHub 兜底"| GH["GitHub 搜索与仓库原文核验"]
    GH -->|"取得正式卡或待核实备选"| OUT
    MAIN -->|"仅查库内，正常查完仍无结果"| JF["判断 Agent · 最终无结果：决定是否建议调整一项条件"]
    GH -->|"正常查完仍无可展示项目"| JF
    GH -->|"限流、超时或资料未取全"| ERR
    JF --> OUT
    ERR --> OUT
    ASK --> OUT
    KEEP --> OUT
```

“前五”是交给主 Agent 的名单，不承诺输出五张卡。候选数量只代表本轮检索窗口中已确认的项目；`atLeast`、`pending`、`unchecked` 描述尚未核查的范围。`PARTIAL` 且已确认 1–5 个时仍可以核验这些项目，但不能宣称其余资料已经查完。

取得备选不必然终止：允许外查、当前交接名单完成核验且无正式卡时，仍会尝试 GitHub；图中“库内已查完”指本轮交接名单，不表示初筛窗口或全库已经穷尽。

### 图中的阶段对应什么代码？

| 阶段 | LangGraph4j 节点 | 关键实现 |
| --- | --- | --- |
| 恢复会话和指代依据 | `load_context`、`resolve_references` | `CustomerConversation.Turn.load`、`CustomerReferenceResolver.resolve`、`CustomerContextSupport.recover` |
| U1 | `c_coreference`、`c_understanding`、`c_apply` | `CustomerUnderstanding.reference/apply`；合法变更由 Java 应用。 |
| U2 | `c_query_plan`、`c_knowledge` | `CustomerKnowledge.plan/search`；`CustomerJudge.route` 根据结果分支。 |
| 多候选判断 | `c_judge_many` | `CustomerJudge.decideMany`：问题上限、用户跳过、信息缺口与候选差异。 |
| 库内查空交接 | `c_judge_empty` | `CustomerJudge.handoffEmpty`：只说明本轮范围，不预判外部结果。 |
| 主 Agent | `c_main_agent` | `CustomerMainAgent.run`：受控工具循环，随后由 `CustomerJudge.afterMain` 判断是否结束。 |
| 最终查空 | `c_judge_final` | `CustomerJudge.finishEmpty`：只在检索正常完成后建议下一步。 |

实际 C 图注册在 [LangGraphCustomerEngine](../../orange-server/src/main/java/com/orangejd/server/customer/LangGraphCustomerEngine.java)，条件执行在 [CustomerConversation](../../orange-server/src/main/java/com/orangejd/server/customer/CustomerConversation.java)。当前图版本为 `customer-c-graph-judge-v2`，状态 schema 为 8，见 `CustomerVariant`（本地新增）。

`CustomerStore.submit` 为 C 会话固定选择 `LANGGRAPH4J`。虽然平台保留通用执行引擎配置，不能据此声称把配置改成 `LEGACY` 就会切换 C 的运行路径。

## 2. 多轮状态：模型提出变更，后端拥有状态

### 五类信息与三种强度

| 维度 | 含义 | 示例 |
| --- | --- | --- |
| `PURPOSE` | 使用目的 | 为学习工程部署选择项目。 |
| `DIRECTION` | 要解决的实际场景或项目方向 | 公司 PDF 手册问答。 |
| `TECHNOLOGY` | 技术、组件或具体型号 | Java、MCP、ESP32-C3。 |
| `FEATURE` | 独立功能 | 支持文件上传和引用定位。 |
| `COMPATIBILITY` | 运行与使用条件 | 文档不能出内网、必须离线。 |

`HARD` 表示明确硬条件，`SOFT` 表示偏好，`BACKGROUND` 表示用户背景；“我会 Java”和“只接受 Java”不是同一个限制。维度不是必填表单，不要求五项全部回答才开始搜索。

以下是状态变化示意，不是实际测试输出。只有表达了真实新增、替换或撤销时才增加 `requirementVersion`；重新强调相同要求不会因为多聊一轮就升版本。

```mermaid
flowchart LR
  first["只接受 Python 的 Agent 项目"] --> v1["v1：Python 硬条件；Agent 方向"]
  v1 --> second["还必须支持 MCP"]
  second --> v2["v2：保留前项；新增 MCP 硬条件"]
  v2 --> third["语言改成 Java"]
  third --> v3["v3：替换语言；保留 Agent 和 MCP；旧匹配失效"]
```

### 服务端如何拦住错误更新

`CustomerUnderstanding`（本地新增） 的 `apply/update` 校验模型输出：

1. `intent`、维度、强度和状态只能取允许值；新增或变更的 `quote` 必须是本轮 `message` 的连续原文。
2. 修改已有条件时，`id` 和 `key` 必须与服务端记录对应；模型不能发明一个旧条件 ID。
3. 条件更新保留原版本历史和来源消息；真正改变条件才增加版本、标记 `matchesStale`、清除过期的选中项目并追加 `REQUIREMENTS_CHANGED` 事件。
4. 切换任务必须给出本轮原话 `switchQuote`；旧任务归档，新任务只携带明确声明的新要求。普通更正不会自动换任务。
5. 指代从服务端保存的列表、焦点项目和明确名称解析；多个对象不能唯一确定时先澄清。

这些检查能约束来源和结构，但不能证明模型对每个句子的语义理解必然正确；否定、复合要求及远距离指代仍需回归测试。

### 真实的数据结构

| 所在位置 | 字段 | 职责 |
| --- | --- | --- |
| `state.workflowV2` | `schemaVersion`、`activeTaskId`、`task`、`archivedTasks` | 会话内当前任务和归档任务。 |
| `task` | `id`、`status`、`requirementVersion`、`requirements`、`questions`、`lists`、`events` | 持久化业务状态；不是独立的 Java `Task` 类。 |
| 需求条目 | `id`、`key`、`dimension`、`normalizedValue`、`strength`、`status`、`source` | 条件内容、强度、来源和修订关系。状态含 `ACTIVE`、`UNRESTRICTED`、`UNKNOWN`、`PENDING`、`REMOVED`。 |
| C 追问状态 | `u4Pending`、`u4Asked`、`u4DirectVersion` | 当前追问、已问事项、该需求版本是否要求直接看结果。 |
| C 来源范围 | `u5Scope` | `LOCAL` 或 `GITHUB` 等来源选择，不当作项目能力条件。 |
| 运行诊断记录 | `judgeSnapshot` | 保存任务 ID、查询计划、需求版本、候选排序、索引代际与引用，供“先看看”校验复用。 |

[CustomerWorkflow](../../orange-server/src/main/java/com/orangejd/server/customer/CustomerWorkflow.java) 初始化的是 `lists`，不是名为 `CandidateLists` 的 Java 对象。不要把逻辑概念名称误当成代码中不存在的类。

### “先看看”为什么不会丢条件？

`CustomerJudge.afterUnderstanding`（本地新增） 只有在任务一致、需求版本未变、问题确为可跳过的追问，且原文版本与索引代际仍有效时，才复用 `judgeSnapshot`。索引或原文版本变化会重新查询。用户同时回答追问并追加硬条件时，需要分别保留选择与新条件，不能把整句话当成“跳过”。

追问次数按任务中的已问事项记录，最多两轮主动追问；不是每个新请求重新拥有两次额度。判断 Agent 只能从程序提供的合法问题事项中选择，非法输出会被拒绝或回退。

## 3. 上下文与持久化不是同一层

### 模型输入从哪里来？

[CustomerContextSupport](../../orange-server/src/main/java/com/orangejd/server/customer/CustomerContextSupport.java) 组合当前任务、当前需求、近期消息、摘要片段以及必要的历史原文。历史工具按账号、会话、任务、需求版本和消息水位限制读取范围。摘要是压缩上下文，不是替代需求原话的授权依据。

出现“之前”“上次”“还记得”等表达或指代不明时，可以受控检索历史；必要时读取原消息片段。回查不能创建任务或授权新的项目操作；历史恢复不可用时记录原因，不能制造已恢复的记忆。

### 两种持久化的区别

| 持久化对象 | 代码与存储 | 能恢复什么 |
| --- | --- | --- |
| 业务状态和最终回复 | `CustomerStore.complete` → `customer_session.state_json`、消息与运行记录 | 页面历史、用户已确认要求、当前任务及本轮结果。 |
| 图检查点与节点诊断 | `CustomerMysqlCheckpointSaver` → `customer_graph_checkpoint` | 节点位置、状态投影与诊断依据；不是完整 Java 执行栈。 |

`CustomerGraphState` 只提供 `next` 等诊断状态读取，完整请求上下文留在当前执行对象与相关存储中。`CustomerTurnSnapshot` 持久化图投影，不应被写成“整个 Agent 内存已序列化”。

业务提交使用 `state_version` 条件更新防止旧状态覆盖新状态。相同请求 ID 和相同输入可复用已有运行；同 ID 不同输入返回冲突。运行结束后仅在成功完成状态转换时写入最终客服消息。

**重启边界：** 当前 [CustomerRuns.recover](../../orange-server/src/main/java/com/orangejd/server/customer/CustomerRuns.java) 将未完成运行标为 `INTERRUPTED / SERVER_RESTARTED`，不是从任意 checkpoint 自动续跑。SSE 发送阶段和终态变化，重连可读取运行状态；不能描述成 token 逐字流式输出。

## 4. Main Agent：带范围和预算的工具循环

主 Agent 不是“模型自己完成检索”的黑盒。模型产生 Function Calling 请求；Java 执行器校验工具名称、参数和项目范围，将结果包装为 `ToolResponseMessage`，再交给模型决定下一步。

```mermaid
flowchart LR
  allowed["服务端确定项目名单"] --> model["Main Agent"]
  model --> request["结构化工具请求"]
  request --> guard["名称、参数、范围和预算校验"]
  guard --> read["读取指定项目原文"]
  read --> response["带证据编号的工具结果"]
  response --> model
  guard --> verify["制卡：核验陈述与每项要求"]
  verify --> result["保存正式卡、备选或未完成原因"]
```

| 工具 | 权限与顺序限制 |
| --- | --- |
| `retrieveProjectEvidence` | 只能读取本轮允许的项目；查询前校验索引及原文版本，限制读取次数和输入预算。 |
| `createProjectCards` | 必须引用该项目已读取的证据编号；检查事实支持、用途相关性、硬条件与原文一致性。 |
| `searchGithubProjects` | 仅在允许外查的路径开放；先搜索并保存快照，再对授权名单取证。 |
| `reportSnapshotGap` | 仅外部项目详情场景使用，且必须已经读取项目快照，不能跳过读取直接宣布证据不足。 |

当前每个主 Agent 工具循环最多 4 轮，读取最多 5 次、制卡核验最多 6 次，同时受整轮截止时间与输入预算约束。达到限额保留已取得结果并说明未完成，不承诺无限补查。实现见 `CustomerMainAgent`（本地新增）。

GitHub 兜底受运行创建时固化的开关与 `u5Scope` 约束。用户明确“只查库内”时不外查；外部调用出现限流、超时或资料未取全时不能进入“正常查空”的放宽建议。

## 5. 证据核验：相关不等于满足

用户需要 Java、支持 MCP、能离线运行时，语言字段只能支持语言结论；MCP 和离线需要相应正文。名称含 Local 或向量得分较高均不足以证明离线能力。

```mermaid
flowchart TD
  requirement["要求：Java、MCP、离线"] --> evidence["限定项目读取原文"]
  evidence --> facts["陈述是否被引用支持？"]
  facts --> matches["逐项判定 SATISFIED / PARTIAL / UNKNOWN / CONFLICT"]
  matches -->|"硬条件明确冲突"| exclude["不作为推荐卡；保留反证"]
  matches -->|"用途有据，硬条件尚未知"| alternative["待核实备选"]
  matches -->|"硬条件全部有据满足"| formal["正式卡"]
```

模型负责语义核验建议，Java 再做引用合法性和保守规则检查。资料未提到某项能力属于 `UNKNOWN`，不是 `CONFLICT`；明确反证才允许排除。卡片 `formal=true` 表示当前核验结果满足硬条件，不是产品认证或永远有效的能力保证。

### 引用如何回到原文

库内引用由 `CustomerKnowledge.evidence`（本地新增） 生成：

| 字段 | 含义 |
| --- | --- |
| `documentId`、`versionId`、`chunkId` | 确定知识文档、不可混淆的原文版本与分块。 |
| `hash`、`source`、`section` | 原文内容哈希、来源标识、章节。 |
| `start`、`end`、`quote` | Java 字符串的 UTF-16 区间与连续原文；不是字节偏移。 |
| `cropped` | 是否截取了分块的一部分。 |
| `evidenceId` | 主 Agent 本轮为已读取原文分配的证据编号。 |

外部 GitHub 快照不冒用库内文档 ID，而使用 `sourceVersion`、`blobSha`、`hash`、`source`、`section`、`url` 和原文区间。`CustomerLiveFallback.check` 核对引用是否仍与保存的快照逐字对应。源码：`库内引用`（本地新增） · `GitHub 快照核验`（本地新增）。

## 6. 接入、验证与边界

创建会话通过 `POST /app/customer/sessions` 显式传入 `variant: "C"`；提交消息为 `POST /app/customer/sessions/{id}/runs`，读取事件为 `GET /app/customer/runs/{id}/events`。API 从登录上下文取得账号，不能由模型或客户端请求体指定可信 owner。源码：[AppCustomerController](../../orange-server/src/main/java/com/orangejd/server/controller/app/AppCustomerController.java)。

默认 `CUSTOMER_ENABLED=false`、`CUSTOMER_C_ENABLED=false`、`CUSTOMER_C_GITHUB_ENABLED=false`。启用还需要账号访问策略、模型凭据、数据库迁移和兼容的知识索引，不能只改页面路由。当前索引要求 `HNSW_HYBRID`、`bge-m3`、1024 维和 `STRUCTURE_M3_512_768_64_V1`。配置：[application.yml](../../orange-server/src/main/resources/application.yml) · [本地示例](../../.env.local.example)。

| 验证主题 | 真实测试入口 | 主要检查 |
| --- | --- | --- |
| 指代和需求更新 | `CustomerUnderstandingTest`（本地新增） | 原话、强度、修订、撤回与任务切换。 |
| 初筛与原文约束 | `CustomerKnowledgeTest`（本地新增） | 项目去重、证据来源和不完整检索。 |
| 追问及快照复用 | `CustomerJudgeTest`（本地新增） | 数量边界、问题上限、条件修改和旧快照失效。 |
| 工具调用与制卡 | `CustomerMainAgentTest`（本地新增） | 名单范围、引用校验、正式卡和备选分流。 |
| 外部来源与详情 | `CustomerLiveFallbackTest`（本地新增） | 来源限制、项目定位与快照原文。 |
| 上下文持久化 | [CustomerContextMysqlIntegrationTest](../../orange-server/src/test/java/com/orangejd/server/customer/CustomerContextMysqlIntegrationTest.java) | 隔离 MySQL 下的上下文保存与读取。 |

本表列出测试覆盖对象，不把“存在测试文件”等同于本次全部通过。执行结果与条件见项目的验证说明。开发记录中已有服务端会话回读和分支验收，但不能据此宣布前端页面刷新、按钮交互或生产性能都已验收。

目前 C 的理解器仅开放 `FIND_PROJECT`、`PROJECT_DETAIL`、`OTHER` 三类意图。比较、查看条件、暂停、恢复和只记录在当前 C 理解阶段归为 `OTHER` 引导，不将共用状态结构中存在这些概念写成 C 已支持的产品操作。完善这类交互需要新增明确的状态转换与回归案例。

## 7. 关键源码索引

| 模块 | 核心类 | 职责 |
| --- | --- | --- |
| 运行入口 | [CustomerStore](../../orange-server/src/main/java/com/orangejd/server/customer/CustomerStore.java)、[CustomerRuns](../../orange-server/src/main/java/com/orangejd/server/customer/CustomerRuns.java) | 会话归属、请求去重、运行限额、终态与 SSE。 |
| 图编排 | [LangGraphCustomerEngine](../../orange-server/src/main/java/com/orangejd/server/customer/LangGraphCustomerEngine.java) | C 节点注册、条件边和检查点。 |
| 状态 | [CustomerWorkflow](../../orange-server/src/main/java/com/orangejd/server/customer/CustomerWorkflow.java)、[CustomerGraphState](../../orange-server/src/main/java/com/orangejd/server/customer/CustomerGraphState.java) | 业务状态与图诊断状态的分层。 |
| 需求 | `CustomerUnderstanding`（本地新增） | 结构校验、原话校验与变更落地。 |
| 决策 | `CustomerJudge`（本地新增）、`CustomerQuestionPolicy`（本地新增） | 条件路由、问题价值、原快照交接。 |
| 核验 | `CustomerMainAgent`（本地新增） | 工具循环、原文引用、逐项条件核验与制卡。 |
| 持久化 | [CustomerGraphRepository](../../orange-server/src/main/java/com/orangejd/server/customer/CustomerGraphRepository.java)、[CustomerTurnSnapshot](../../orange-server/src/main/java/com/orangejd/server/customer/CustomerTurnSnapshot.java) | 图检查点和运行诊断。 |

[返回项目首页](../../README.md)
