# GitHub 采集与持久化后台任务

[返回 README](../../README.md) · [MySQL 任务队列决策](../adr/0002-持久化后台任务.md)

## 1. 数据从哪里来？

**问题：** 榜单需要定期更新，网络调用、README 获取和翻译可能失败；这些长任务不应占用用户页面请求，也不应仅存在于进程内存。

**设计：** Spring Scheduler 或其他刷新入口创建持久化任务，Handler 协调采集，保存榜单快照和阶段结果。项目目录的规则评分是另一条具体业务处理，不把所有榜单都说成采用同一种评分。

```mermaid
flowchart LR
    trigger["定时 / 管理入口 / 启动补齐"] --> queue[("MySQL 持久化任务")]
    queue --> handler["任务执行器与 Handler"]
    handler --> github["GitHub REST API"]
    github --> branch{"业务类型"}
    branch --> board["榜单记录与快照"]
    branch --> catalog["项目目录处理与规则评分"]
    board --> enrich["描述翻译与可用时的 README 获取"]
    board --> db[("MySQL")]
    catalog --> db
    enrich --> db
    db --> web["目录与榜单页面"]
```

### 1.1 榜单的实际含义

[LeaderboardRefreshCoordinator](../../orange-server/src/main/java/com/orangejd/server/service/leaderboard/LeaderboardRefreshCoordinator.java) 依次处理 15 个主题和汇总主题的 `all / new / week` 快照。已有当天快照时跳过；翻译在抓取之后执行并使用内容哈希、用途和模型标识的缓存；清理早于保留日期的快照与适用 README。

[LeaderboardSnapshotRefresher.searchUrl](../../orange-server/src/main/java/com/orangejd/server/service/leaderboard/LeaderboardSnapshotRefresher.java) 请求 `/search/repositories`，按 stars 降序，`per_page=20`。**此榜单路径没有翻页遍历全部结果。** 返回的 `total_count` 不等于已经采集的仓库数。

- `all`：主题与星标条件下的总星标排序。
- `new`：增加创建时间条件，再按总星标排序。
- `week`：筛选近期有代码推送且 stars 大于 10 的仓库，再按**总星标**排序。虽然代码／界面沿用“涨星”名称，当前没有计算一周星标增量，不能作为精确周涨星榜介绍。

### 1.2 API 故障与刷新时间

[GithubApiClient](../../orange-server/src/main/java/com/orangejd/server/foundation/external/GithubApiClient.java) 的普通采集 GET 使用公平锁节流，默认最小请求间隔 450 ms（下限 100 ms），连接／读取超时 10／20 秒，最多尝试 3 次。凭据被拒绝时可在后续尝试中降为匿名；429、耗尽额度的 403、服务端异常按其分支等待或失败。该请求级重试与持久化任务级重试是两层机制，不能混算成“任务总共只请求三次”。

| 任务 | 注解／配置的默认调度 | 条件 |
| --- | --- | --- |
| 榜单全量刷新 | 周一 02:00 | `orange.leaderboard.refresh-cron`；启动时检查本周快照是否缺失。 |
| 新手项目发现 | 周一 04:30 | `orange.beginner-projects.refresh-cron`，受自动刷新开关控制。 |
| 职业项目发现 | 周一 05:00 | `orange.career-projects.refresh-cron`，受自动刷新开关控制。 |
| 开源任务全量刷新 | 周一 03:30 | `orange.open-source.refresh-cron`；执行策略由对应服务检查。 |
| 开源任务核验 | 每天 04:30 | `orange.open-source.verify-cron`。 |

以上注解时区默认 Asia/Shanghai，最终值来自目标环境。榜单可通过默认关闭的 `INGESTION_PIPELINE_V2_ENABLED` 切换是否经采集运行协调层入队；不能把一项任务的 cron 当成整个系统的刷新周期。本地 AI 试验预算开启时，任务派发会直接返回，榜单启动补齐也受此保护。

## 2. MySQL 任务中心

```mermaid
flowchart TB
    scheduler["Spring Scheduler / 业务入口"] --> enqueue["enqueue：任务类型 + 业务键"]
    enqueue --> table[("system_task")]
    poll["Dispatcher：扫描到期记录"] --> table
    table --> claim["条件 UPDATE：成功领取"]
    claim --> pool["orangeTaskExecutor"]
    pool --> worker["SystemTaskHandler"]
    worker --> result["结果 / 错误 / 下次运行时间"]
    result --> table
    heartbeat["30 秒心跳，续租 120 秒"] --> table
    recovery["60 秒检查过期租约"] --> table
```

[SystemTaskService](../../orange-server/src/main/java/com/orangejd/server/foundation/task/SystemTaskService.java) 默认每 2 秒扫描，单批最多 20 条；[线程池](../../orange-server/src/main/java/com/orangejd/server/foundation/task/TaskExecutionConfiguration.java) 核心 2、最大 4、队列容量 100，由 Spring 管理。线程池拒绝时将记录放回 RETRY_WAIT，10 秒后再领取。

### 2.1 幂等入队不等于业务只执行一次

[V16 迁移](../../orange-server/src/main/resources/db/migration/V16__architecture_governance_foundation.sql) 定义唯一键 `(task_type, business_key)`。重复提交同键使用：

```sql
INSERT INTO system_task (...)
VALUES (...)
ON DUPLICATE KEY UPDATE id = LAST_INSERT_ID(id);
```

这复用原任务 ID，不会自动创建一个新任务，也不会自动重置已经失败的任务。[IngestionCoordinatorService.retry](../../orange-server/src/main/java/com/orangejd/server/foundation/ingestion/IngestionCoordinatorService.java) 的人工重试创建新的运行标识与业务键，语义不同。

领取用条件更新，而非“先查到一行，再无条件改成运行中”：

```sql
UPDATE system_task
SET status = 'RUNNING',
    locked_by = #{workerId},
    locked_at = NOW(),
    lease_until = DATE_ADD(NOW(), INTERVAL 120 SECOND),
    attempts = attempts + 1
WHERE id = #{id}
  AND status IN ('PENDING', 'RETRY_WAIT')
  AND next_run_at <= NOW();
```

只有受影响行数为 1 的执行器进入线程池。SELECT 找到待办不是所有权，UPDATE 成功才是本次领取的判据。

### 2.2 状态、失败与恢复

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> RUNNING: 到期且条件更新成功
    RETRY_WAIT --> RUNNING: 到期重新领取
    RUNNING --> SUCCEEDED: 正常结束且未请求取消
    RUNNING --> RETRY_WAIT: 可重试异常
    RUNNING --> RETRY_WAIT: 租约过期且未取消
    RUNNING --> RETRY_WAIT: 线程池拒绝，10 秒后再试
    RUNNING --> FAILED: 尝试耗尽或没有匹配 Handler
    PENDING --> CANCELLED: 请求取消
    RETRY_WAIT --> CANCELLED: 请求取消
    RUNNING --> CANCELLED: 执行前检测取消或异常收尾
```

异常时退避秒数来自真实实现：

```text
delay = min(1800, 15 × 2^min(attempts, 7))
exhausted = maxAttempts > 0 且 attempts >= maxAttempts
```

`attempts` 在领取时递增，因此第一次执行失败通常等待 30 秒，而不是 15 秒。上限是“总尝试次数”，不是“首次之后再重试多少次”。

| 经采集协调层入队的任务 | maxAttempts |
| --- | ---: |
| 新手／职业项目各处理模式 | 3 |
| 榜单全量刷新 | 1 |
| README 重试任务 | 5 |
| 开源任务刷新／核验／翻译 | 8 |

同一类型也可能有其他入口，数值以入队调用为准。榜单的 1 次任务尝试，并不关闭其内部 GitHub 请求重试。

心跳只续租属于当前 workerId、RUNNING 且未请求取消的任务。宕机后心跳停止，恢复扫描将过期任务改回 RETRY_WAIT。扫描不把整个 Handler 的内部执行位置恢复出来，而是让该任务重新执行；已成功业务步骤是否能跳过，要靠具体 Handler 的快照／状态逻辑。

### 2.3 取消与并发边界

取消是合作式的，不会强制杀死正在执行的外部请求。等待中的任务直接进入 CANCELLED；运行前检测和异常收尾有取消落库分支。**当前 Handler 正常返回后发现取消的分支只结束采集运行记录，没有调用 `markCancelled`；该任务行可能仍处于 RUNNING。** 不能把“提出取消”直接等同“所有任务行已经终止”，这是当前实现待补齐的边界。

另外，完成／失败 SQL 只按任务 ID、状态等条件写入，没有用 workerId 或 fencing token 证明当前租约所有权。旧 Worker 长暂停后恢复，可能与重新领取的 Worker 发生交错。因此：

- 业务键保证的是入队去重，不是业务副作用恰好一次。
- 租约提供故障恢复，不保证严格 exactly-once。
- 目录或快照写入仍需要自己的幂等与冲突处理。
- 当前使用数据库扫描队列，吞吐、锁竞争及任务隔离的生产上限尚未在本文中证明。

[ADR 0002](../adr/0002-持久化后台任务.md) 记录了当前规模先用 MySQL、避免引入额外消息队列的选择。需要更强的吞吐与隔离时再评估迁移，不应将未来消息系统当作已有能力。

## 3. 源码与验证入口

| 关注点 | 核心源码 | 测试 |
| --- | --- | --- |
| 调度与启动补齐 | [LeaderboardRefreshTask](../../orange-server/src/main/java/com/orangejd/server/task/LeaderboardRefreshTask.java) | [LeaderboardRefreshTaskTest](../../orange-server/src/test/java/com/orangejd/server/task/LeaderboardRefreshTaskTest.java) |
| 榜单数据语义 | [LeaderboardSnapshotRefresher](../../orange-server/src/main/java/com/orangejd/server/service/leaderboard/LeaderboardSnapshotRefresher.java) | [LeaderboardSnapshotRefresherTest](../../orange-server/src/test/java/com/orangejd/server/service/leaderboard/LeaderboardSnapshotRefresherTest.java) |
| API 节流与异常 | [GithubApiClient](../../orange-server/src/main/java/com/orangejd/server/foundation/external/GithubApiClient.java) | [GithubApiClientTest](../../orange-server/src/test/java/com/orangejd/server/foundation/external/GithubApiClientTest.java) |
| 任务领取与结果 | [SystemTaskService](../../orange-server/src/main/java/com/orangejd/server/foundation/task/SystemTaskService.java)、[SystemTaskMapper](../../orange-server/src/main/java/com/orangejd/server/foundation/task/SystemTaskMapper.java)、[Handler 契约](../../orange-server/src/main/java/com/orangejd/server/foundation/task/SystemTaskHandler.java) | [SystemTaskServiceTest](../../orange-server/src/test/java/com/orangejd/server/foundation/task/SystemTaskServiceTest.java) |
| 采集运行、配置版本与取消 | [IngestionCoordinatorService](../../orange-server/src/main/java/com/orangejd/server/foundation/ingestion/IngestionCoordinatorService.java)、[V19 租约与运行字段](../../orange-server/src/main/resources/db/migration/V19__secure_ingestion_pipeline.sql) | [IngestionRunServiceTest](../../orange-server/src/test/java/com/orangejd/server/foundation/ingestion/IngestionRunServiceTest.java) |

本节只声明源码中存在的测试范围；执行结果以实际测试报告为准。
