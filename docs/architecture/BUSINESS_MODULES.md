# 全栈业务：作品发布、身份校验与实时消息

[返回 README](../../README.md) · [总体架构](SYSTEM_ARCHITECTURE.md)

本文核对的是当前工作区实现。业务功能、鉴权、数据访问与实时连接运行在同一个 Spring Boot 进程中；图中的分层不是独立微服务。

## 1. 从作品表单到数据库

**问题：** 用户在页面上看不到“编辑他人作品”按钮，并不代表接口安全。创建者身份、作品归属、可提交状态必须在后端重新判定。

**设计：** Vue 负责表单交互，统一请求实例携带身份；Controller 接收 DTO，Service 执行业务规则，Mapper 读写 MySQL，返回 VO。

```mermaid
flowchart LR
    view["Publish.vue / usePublish"] --> http["Axios：App-Token"]
    http --> auth["JwtTokenAppInterceptor"]
    auth --> api["AppWorkController：WorkCreateDTO"]
    api --> logic["WorkServiceImpl：校验与构造 Work"]
    logic --> mapper["WorkMapper：SQL"]
    mapper --> db[("MySQL")]
    db --> mapper
    mapper --> logic
    logic --> vo["WorkDetailVO + Result"]
    vo --> view
```

### 创建与提交是两个请求

[usePublish.submit](../../orange-web/src/composables/usePublish.js) 根据当前编辑状态调用 `POST /app/work` 或 `PUT /app/work/{id}`；只有点击提交审核，才在保存成功且拿到内容 ID 后继续 `POST /app/work/{id}/submit`。因此不能把“保存草稿”等同“公开发布”。

| 环节 | 当前实现 |
| --- | --- |
| 请求身份 | [request.js](../../orange-web/src/api/request.js) 的请求拦截器从登录 store 获取 token，放入 `App-Token`。 |
| JWT 校验 | [JwtTokenAppInterceptor.preHandle](../../orange-server/src/main/java/com/orangejd/server/interceptor/JwtTokenAppInterceptor.java) 检查黑名单、签名、存在时的 token 类型／签发方／受众、账号 ACTIVE 状态和密码会话版本。校验通过才设置 `BaseContext`；请求结束清理 ThreadLocal。 |
| 参数载体 | [AppWorkController.create](../../orange-server/src/main/java/com/orangejd/server/controller/app/AppWorkController.java) 通过 `@RequestBody WorkCreateDTO` 接收输入。此接口不是靠 Controller 上的 `@Valid` 完成所有校验，重要规则实际在 Service。 |
| 创建作品 | `WorkServiceImpl.create` 校验非空标题，ownerId 取当前认证账号而不是请求中的身份；校验演示链接，构造 `Work`，初始化 `DRAFT / PUBLIC / UNPUBLISHED` 并写入。方法有 `@Transactional`。 |
| 修改作品 | `edit` 先读取作品并核对 ownerId；已通过审核或审核中的作品被修改后回到 DRAFT，需要重新提交。 |
| 提交审核 | `submitForReview` 核对作品存在、当前账号归属，只有 DRAFT 或 REJECTED 可进入 PENDING_REVIEW；随后触发已配置的异步审核入口。 |
| 返回数据 | `Work` 是数据库实体；`WorkCreateDTO` 是输入契约；`WorkDetailVO` 是详情响应。详情通过统一 `Result` 返回，而不是让前端直接操纵持久化实体。 |

**取舍与边界：** 前端检查用于及时反馈，后端检查才是最终边界。业务方法上的事务不意味着一串 HTTP 请求是一个事务；草稿保存成功后，审核提交仍可能失败。提交审核的状态检查与更新也不能凭这段代码就宣称已实现所有并发状态转换的原子保障。

## 2. WebSocket：身份如何建立，消息如何送达？

**问题：** 既需要在线即时提醒，也必须保证断线后能回看历史；不能把长期 JWT 直接放在 WebSocket URL 中。

**设计：** 先以 JWT 调用 HTTP 接口换取短期 ticket，再建立 WebSocket。MySQL 保存消息事实，进程内 Session 表负责定位在线连接。

```mermaid
sequenceDiagram
    participant Receiver as 接收方浏览器
    participant Auth as AppAuthController
    participant Redis as Redis Ticket
    participant WS as WebSocketServer
    participant Sender as 发送方浏览器
    participant API as MessageServiceImpl
    participant DB as MySQL
    Receiver->>Auth: POST /app/auth/ws-ticket，携带 App-Token
    Auth->>Redis: 保存 ticket 与账号，TTL 30 秒
    Auth-->>Receiver: 返回短期 ticket
    Receiver->>WS: /ws/{userId}?ticket=...
    WS->>Redis: Lua 核对账号并一次性删除 ticket
    alt ticket 有效
        WS->>WS: SESSIONS.put(userId, session)
    else ticket 无效
        WS-->>Receiver: 关闭连接
    end
    Sender->>API: POST /app/message
    API->>API: 校验内容、会话及参与方身份
    API->>DB: 写消息、恢复双方会话可见性、更新时间
    API->>WS: sendToUser：推送 message 与 convId 提醒
    opt 接收方在线
        WS-->>Receiver: 收到提醒，重新请求会话消息
    end
    API-->>Sender: 方法返回，事务由 Spring 完成提交
    Receiver->>API: 按会话分页获取历史
    API->>DB: 校验会话归属后查询
    API-->>Receiver: 历史消息
```

[WebSocketTicketService](../../orange-server/src/main/java/com/orangejd/server/service/WebSocketTicketService.java) 使用 Redis Lua 原子完成“比较账号并删除 ticket”；ticket 只能消费一次，有效期为 30 秒。[Chat.vue](../../orange-web/src/views/Chat.vue) 每次重连重新换 ticket，消息事件触发重新拉取会话内容。

[MessageServiceImpl.send](../../orange-server/src/main/java/com/orangejd/server/service/impl/MessageServiceImpl.java) 要求内容非空、不超过 5000 字，且发送者是会话参与者；`getMessages` 和 `markAsRead` 也检查参与方身份。在线推送只发消息类型和会话 ID，离线时没有 Session 就不推送；历史由 MySQL 分页接口重新取得，不是另建一套“离线消息队列”。

### 当前边界

- `ConcurrentHashMap<String, Session>` 属于当前 JVM，只保证本进程映射操作的线程安全，不会自动跨实例广播。
- 同一账号只有一个映射；新连接覆盖旧映射，旧连接的 `onClose` 又按账号删除。多设备与旧连接关闭竞态仍需专门改进。
- 推送调用位于 `@Transactional send` 内，发生在数据库操作之后，但**不是 afterCommit 回调**。接收方可能早于事务提交拉取；发送成功与提交成功也不是同一原子事件。
- 当前 `sendToUser` 忽略 IO 异常；没有确认回执和可靠重投。数据库历史与实时提醒需要分别理解。

## 3. 源码与验证入口

| 关注点 | 源码 | 可核对的测试 |
| --- | --- | --- |
| 发布和修改 | [WorkServiceImpl](../../orange-server/src/main/java/com/orangejd/server/service/impl/WorkServiceImpl.java)、[WorkMapper](../../orange-server/src/main/java/com/orangejd/server/mapper/WorkMapper.java) | [作品撤回](../../orange-server/src/test/java/com/orangejd/server/service/impl/WorkWithdrawalTest.java)、[外部链接校验](../../orange-server/src/test/java/com/orangejd/server/service/impl/WorkExternalUrlValidationTest.java) |
| 接口归属校验 | [JwtTokenAppInterceptor](../../orange-server/src/main/java/com/orangejd/server/interceptor/JwtTokenAppInterceptor.java)、[MessageServiceImpl](../../orange-server/src/main/java/com/orangejd/server/service/impl/MessageServiceImpl.java) | [AuthorizationGuardsTest](../../orange-server/src/test/java/com/orangejd/server/service/impl/AuthorizationGuardsTest.java) |
| WebSocket 容器注册 | [WebSocketServer](../../orange-server/src/main/java/com/orangejd/server/websocket/WebSocketServer.java)、[认证桥接](../../orange-server/src/main/java/com/orangejd/server/websocket/WebSocketTicketBridge.java) | [WebSocketServerRegistrationTest](../../orange-server/src/test/java/com/orangejd/server/websocket/WebSocketServerRegistrationTest.java) |
| 前端保存再审核 | [WorkInlineEditor](../../orange-web/src/components/WorkInlineEditor.vue) | [WorkInlineEditor.test.js](../../orange-web/src/components/WorkInlineEditor.test.js) |

这里列出测试入口，不将“有测试文件”视为本轮已经执行通过。
