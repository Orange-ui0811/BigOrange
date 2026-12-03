# 部署与工程交付

[返回项目首页](../../README.md) · [系统架构](SYSTEM_ARCHITECTURE.md) · [客服 C](CUSTOMER_AGENT.md)

本页依据当前工作区的 Compose、发布脚本、Nginx 模板和生产运维手册整理。配置文件描述的是可用部署方案；本次文档核查未连接生产服务器，不能据此确认线上版本、功能开关或健康状态。客服 C 包含尚未提交的本地开发代码，不能将当前 Git 提交号当作全部工作区内容的版本凭证。

## 1. 本地环境：五个服务与两种访问路径

**问题：** 本地机器上已有数据库或其他项目时，如何尽量减少环境冲突，并让两个前端连接同一个后端？

**设计：** [compose.local.yml](../../compose.local.yml) 用默认 Compose 网络组织五个服务；MySQL 和 Redis 不映射宿主机端口，后端通过服务名连接它们。浏览器运行在容器外，前端发起的 API 请求使用宿主机映射地址，而不是容器服务名。

```mermaid
flowchart LR
  browser["本机浏览器"] -->|"15173"| web["web：Vite 用户端"]
  browser -->|"15174"| admin["admin：Vite 管理端"]
  browser -->|"18080：API 与 WebSocket"| backend["backend：Spring Boot dev"]
  subgraph composeNet["Compose 默认网络"]
    web
    admin
    backend -->|"mysql:3306"| mysql[("mysql：MySQL 8.4")]
    backend -->|"redis:6379"| redis[("redis：Redis Stack")]
  end
  mysql --- mysqlData["MySQL 命名卷"]
  redis --- redisData["Redis 命名卷"]
```

| 服务 | 当前定义 | 启动和数据行为 |
| --- | --- | --- |
| `mysql` | `mysql:8.4` | 创建开发库；数据挂载到 `orangejd-mysql-data`。有 `mysqladmin ping` 健康检查。 |
| `redis` | `redis/redis-stack-server:latest` | 含搜索／向量能力；数据挂载到 `orangejd-redis-data`。有 `redis-cli ping` 健康检查。 |
| `backend` | Maven 3.9.9、Temurin 21 镜像 | 源码挂载到容器，先 `clean install -DskipTests`，再以 `dev` 启动；Maven 缓存使用命名卷。 |
| `web` | Node.js 22 Alpine | `npm ci` 后运行 Vite；源码绑定挂载，`node_modules` 使用独立命名卷。 |
| `admin` | Node.js 22 Alpine | 同样运行开发服务器，使用另一份依赖命名卷。 |

后端等待 MySQL、Redis 健康后启动；两前端仅依赖后端容器启动，**没有等待后端 API 健康**。首次启动时页面已经可打开但 API 尚未就绪，并不一定是代理错误。Compose 的后端构建跳过测试，也不等于完成了发布验收。

当前 Compose 不使用项目 Dockerfile 构建生产镜像，而是在官方开发镜像内编译／运行源码。Redis 镜像使用 `latest`，因此它方便开发，但不是严格可重复的镜像版本锁定方案。

### 启动、账号与关闭

在仓库根目录创建本地配置。已有 `.env.local` 时保留原文件，不要覆盖自己的配置。

```bash
cp .env.local.example .env.local
docker compose --env-file .env.local -f compose.local.yml up -d
```

| 入口 | 本地地址 |
| --- | --- |
| 用户端 | http://localhost:15173 |
| 管理端 | http://localhost:15174/admin/ |
| Swagger | http://localhost:18080/swagger-ui/index.html |

普通账号使用注册流程。开发模式的[邮件服务](../../orange-server/src/main/java/com/orangejd/server/service/impl/DevMailServiceImpl.java)将验证码写到本地后端日志；生产模式应配置真实邮件发送。

空库没有默认管理员。[AdminBootstrapRunner](../../orange-server/src/main/java/com/orangejd/server/identity/infrastructure/AdminBootstrapRunner.java)仅在不存在有效管理员时读取 `ORANGE_ADMIN_BOOTSTRAP_USERNAME` 与 `ORANGE_ADMIN_BOOTSTRAP_PASSWORD`：用户名至少 3 字符、密码至少 12 字符，写入 BCrypt 哈希；创建成功后应移除一次性凭据。不要把生产密码、令牌或本地环境文件提交到仓库。

```bash
docker compose --env-file .env.local -f compose.local.yml logs --tail=100 backend
docker compose --env-file .env.local -f compose.local.yml down
```

`down` 不带 `-v`，保留命名数据卷。开发配置及验证用凭据仅限本地，不能直接作为生产安全配置。

### 客服 C 不是启动后自动开放

| 前置条件 | 配置或行为 |
| --- | --- |
| 总入口和 C 入口 | `CUSTOMER_ENABLED=true`、`CUSTOMER_C_ENABLED=true`；示例均默认关闭。 |
| 账号权限 | 用 `CUSTOMER_ALLOWED_ACCOUNTS` 指定账号 ID；`CUSTOMER_ALL_AUTHENTICATED_USERS` 默认关闭，不必为了演示向全部用户开放。 |
| 图执行 | [CustomerStore](../../orange-server/src/main/java/com/orangejd/server/customer/CustomerStore.java)创建 C 运行时强制记录 `LANGGRAPH4J`。应用 YAML 与 Compose 的全局引擎默认值不同，但 C 不由这一差异决定执行路径。 |
| 可用资料 | 配置共享检索开关 `RAG_B_ENABLED`、Embedding 服务及兼容的活动索引；字段名 `RAG_B_*` 是既有检索模块的配置标识，不是客服页面版本选择。 |
| 模型 | 配置真实可用的模型端点、凭据和模型名；保持密钥在受控环境文件中。 |
| 外部搜索 | `CUSTOMER_C_GITHUB_ENABLED` 默认关闭；需要时单独启用并遵守用户搜索范围。 |

这些条件不替代索引准备、会话验收和模型可用性检查。访问控制见 [CustomerProperties.canAccess](../../orange-server/src/main/java/com/orangejd/server/customer/CustomerProperties.java)，全部默认值以[应用配置](../../orange-server/src/main/resources/application.yml)、[开发示例](../../.env.local.example)和实际环境变量为准。

## 2. 生产环境：HTTPS 入口与单体应用

**问题：** 同一域名怎样同时提供两套前端、API、实时连接和媒体访问？

**设计：** Nginx 负责 HTTPS、静态资源及代理；后端 JAR 由 systemd 管理。以下基础设施类型来自[现有生产运维手册](../当前生产部署与运维手册.md)，不是本次实时探测结果。

```mermaid
flowchart TB
  user["用户／管理员浏览器"] -->|"HTTPS"| nginx["Nginx"]
  nginx -->|"静态资源"| spa["用户端 / 管理端"]
  nginx -->|"/api/ 去前缀；/ws/ 升级连接"| app["Spring Boot JAR"]
  systemd["systemd：环境文件、进程重启"] --> app
  app --> db[("RDS MySQL：业务和原文")]
  app --> redis[("Redis 8 系统服务：缓存与搜索")]
  app --> oss["OSS：媒体对象"]
  app --> models["外部 LLM / Embedding"]
  app --> github["GitHub API"]
```

| 路径或组件 | 当前实现 |
| --- | --- |
| HTTP / HTTPS | [Nginx 模板](../../nginx.conf)将 HTTP 重定向到 HTTPS，并配置安全响应头。证书路径由安装时配置注入。 |
| 用户端、管理端 | 用户端从主静态目录提供，管理端在 `/admin/`；各自使用 SPA 回退，静态 JS/CSS 不存在时返回 404。 |
| API | `/api/` 反向代理时去除前缀，后端收到 `/app/...` 等实际路径；不能照搬这个行为到任意接口。 |
| WebSocket | `/ws/` 转发保留路径，设置 HTTP 1.1 与 Upgrade 头；业务身份仍由后端验证。 |
| 健康检查 | Nginx 健康入口仅允许本机；安装脚本直接检查后端 `/health/detail`。 |
| Java 进程 | [systemd 模板](../../scripts/orangejd.service)加载服务器环境文件，以 `prod` 启动 JAR；异常退出后重启，并限制可写路径。 |
| 数据与检索 | 运维手册记载 MySQL 8.0 RDS、Redis 8.2.7 APT 系统服务；后者已在该手册记录中验证搜索能力，不是本地 Redis Stack 容器。 |
| 文件 | 手册记载 OSS 私有对象存储；Nginx 还提供受限的本地 `/uploads/` 路径。实际选择由环境和存储配置决定。 |

该图不表示多个独立业务微服务，也不保证部署后自动获得横向扩展或故障隔离能力。不能仅凭 Redis 进程可连接，就推断目标机器已提供所需搜索／向量命令。

## 3. 发布：可追溯产物、应用备份与数据库迁移

**问题：** 如何确认部署的是哪个版本、两套前端资源是否齐全，以及失败后能恢复什么？

```mermaid
flowchart TB
  code["代码校验"] --> build["测试与构建"]
  build --> pack["JAR、静态资源、迁移、manifest、归档哈希"]
  pack --> validate["服务器校验归档、资源及配置指纹"]
  validate --> backup["备份应用文件和配置"]
  backup --> replace["检查 Nginx；停服务并替换文件"]
  replace --> start["启动服务；Flyway 处理数据库版本"]
  start --> check["健康、静态资源和安全检查"]
  check --> ok["发布成功"]
  check -->|"失败"| restore["恢复应用文件与 Nginx 配置"]
  dbBackup["数据库备份：独立运维前置"] -.-> replace
```

### 构建阶段

[build-release.sh](../../scripts/build-release.sh)依次执行：

1. 默认拒绝脏工作区；验证公开构建配置并检查代码体积预算。
2. 默认运行 `mvn -B clean verify`。显式设置 `SKIP_TESTS=true` 才跳过后端测试，不能将这类产物标为完整验收通过。
3. 两个前端各自安装锁定依赖、审计生产依赖、执行 lint、类型检查、单测和构建。
4. 检查公开品牌信息、前端包大小，以及用户端和管理端 HTML 引用的资源是否完整打包。
5. 打包 JAR、两套静态资源、配置模板与数据库迁移；生成含 Git SHA／分支／构建时间／文件哈希的 manifest，再输出归档及 SHA-256。

这不是只执行一次 `mvn package`。脚本运行还需要正确的公开站点配置；本页不提供可直接替换生产环境的假配置。

### 安装与故障处理

[install-release.sh](../../scripts/install-release.sh)校验归档结构、前端资源和公开配置指纹，再备份现有 JAR、前端目录、环境文件与 Nginx 配置。传入预期 SHA-256 时才会比较归档哈希，因此正式发布应提供该值。

随后检查新 Nginx 配置、停止 Java 服务、替换 JAR 与静态目录、启动应用，等待健康检查，重载 Nginx，并检查两个前端入口、缺失资源响应、隐藏文件访问以及安全响应头。脚本以既有应用目录为前提，首次部署应另按[部署指南](../GitHub克隆与服务器数据库部署.md)准备服务和目录。

**安装脚本没有自动备份数据库，也没有自动回滚数据库。** 错误处理主要恢复应用文件及 Nginx 配置。已有生产环境文件虽然备份了，但不能把“应用恢复成功”写成“数据已恢复到发布前”。

### Flyway 的职责

[应用配置](../../orange-server/src/main/resources/application.yml)启用 Flyway，迁移来自 [db/migration](../../orange-server/src/main/resources/db/migration)。Flyway 的 `flyway_schema_history` 记录已应用版本和校验信息；应用启动时处理尚未执行的迁移。当前本地工作区包含 V47、V48 的开发变更，不能由此声称远端或生产数据库已到相同版本。

变更前需确认目标库真实版本、保存可恢复备份并演练恢复。配置包含 `baseline-on-migrate`，也不代表任意历史非空数据库都能无检查接入。回退旧 JAR 前必须判断它是否兼容迁移后的结构；需要数据恢复时，应另走受控维护流程。

## 4. 验证入口与边界

| 验证 | 仓库入口 | 能说明什么 |
| --- | --- | --- |
| 后端单元与架构检查 | [CI](../../.github/workflows/ci.yml)、[ArchitectureGovernanceTest](../../orange-server/src/test/java/com/orangejd/server/architecture/ArchitectureGovernanceTest.java) | CI 为 Java 21 提供 Redis Stack，并要求真实检索测试依赖可用。 |
| 空库迁移与持久化 | [CI 的 flyway-empty-database 任务](../../.github/workflows/ci.yml) | SQL 迁移先按版本顺序在隔离空库执行；随后使用独立测试库运行会话、图和上下文持久化测试。不要指向开发业务库或生产库。 |
| 前端交付 | [用户端脚本](../../orange-web/package.json)、[管理端脚本](../../orange-admin/package.json)、[CI](../../.github/workflows/ci.yml) | lint、类型、单测、构建、依赖审计、包大小和 Playwright 是不同检查，不能互相替代。 |
| 生产环境 | [运维手册](../当前生产部署与运维手册.md) | 是部署及恢复操作依据，不是当前线上检查报告。 |

本次整理不执行安装脚本、不启动生产迁移、不改动数据卷，也不把未执行测试算作通过。当前工作区存在未提交的业务开发改动，正式构建前需要先确定发布范围和可追溯版本。
