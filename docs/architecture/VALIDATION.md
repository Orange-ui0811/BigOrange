# 文档核查与测试记录

[返回首页](../../README.md#validation) · [客服 C](CUSTOMER_AGENT.md) · [检索](HYBRID_RETRIEVAL.md)

## 1. 第一轮业务测试基线

- 日期：2026-12-03 14:37；以下业务测试属于第一轮，第二轮图示优化未重跑。
- 代码基线：`cb451d4427083c49a54ebc73f4a4f2774c0dadf9` 加当前本地未提交的 C 等开发增量，**不是一个纯净提交可完整复现的测试快照**。
- 环境：Windows 11、Java 21.0.7、Maven 3.9.12；本次文档整理没有修改业务代码。
- 展示分支只接收文档，不把工作区已有开发改动一起发布。公开分支没有 C 新增测试类，以下命令需在完整本地开发版本执行。

## 2. 第一轮实际执行的业务测试

```bash
mvn -B -pl orange-server -am \
  -Dtest=CustomerKnowledgeTest,CustomerJudgeTest,CustomerMainAgentTest,CustomerUnderstandingTest,RagBFusionScorerTest,RagBProjectEvidenceScorerTest,RagBRerankerTest,SystemTaskServiceTest \
  -Dsurefire.failIfNoSpecifiedTests=false test
```

| 测试类 | 执行数 | 范围 |
| --- | ---: | --- |
| CustomerKnowledgeTest | 18 | 项目计数、窗口、初筛、证据与回退等 |
| CustomerJudgeTest | 17 | 数量路由、追问、快照与未完成状态 |
| CustomerMainAgentTest | 6 | 主 Agent 与受控工具、卡片约束 |
| CustomerUnderstandingTest | 9 | 结构化理解和更新校验 |
| RagBFusionScorerTest | 3 | 通用融合规则与名称匹配，不代替 C 全链路效果 |
| RagBProjectEvidenceScorerTest | 5 | 正文证据评分边界 |
| RagBRerankerTest | 14 | 重排响应、异常和保序回退 |
| SystemTaskServiceTest | 1 | 任务服务单元行为，不是多 Worker 故障演练 |
| **合计** | **73** | **0 失败、0 错误、0 跳过** |

Maven 最终输出 BUILD SUCCESS。编译和测试有既有的注解处理、弃用 API、unchecked、动态代理等警告，不能称为零警告构建。数据、模型与索引主要由替身或本机测试服务提供，本次没有调用真实云模型、执行数据库迁移或发布服务。

## 3. 可继续核对的测试与 CI

| 领域 | 入口 | 第一轮是否完整执行 |
| --- | --- | --- |
| 业务权限 | [AuthorizationGuardsTest](../../orange-server/src/test/java/com/orangejd/server/service/impl/AuthorizationGuardsTest.java) | 否；保留源码入口供后续复核 |
| WebSocket | [注册与断开行为](../../orange-server/src/test/java/com/orangejd/server/websocket/WebSocketServerRegistrationTest.java) | 否 |
| 索引集成 | [Redis Stack 测试](../../orange-server/src/test/java/com/orangejd/server/ragb/retrieval/RagBRedisStackIntegrationTest.java) | 否；73 项不是本次真实 Redis 召回评测 |
| 持久化 | [图持久化测试](../../orange-server/src/test/java/com/orangejd/server/customer/CustomerGraphPersistenceTest.java) | 否；没有把旧验收数算成本次结果 |
| 结构演进 | [CI 隔离库任务](../../.github/workflows/ci.yml) | 否；不连接业务数据库做演练 |
| 架构治理 | [ArchitectureGovernanceTest](../../orange-server/src/test/java/com/orangejd/server/architecture/ArchitectureGovernanceTest.java) | 否；不放宽原有基线 |
| 前端与页面 | [用户端检查脚本](../../orange-web/package.json)、[管理端检查脚本](../../orange-admin/package.json) | 未重跑完整前端和真实页面验收 |

## 4. 文档验收与剩余事项

第一轮对 README 与 7 份详细文档检查了 182 处内部链接／锚点，在展示分支文件集上全部通过。使用本地 Mermaid 11 与浏览器实际解析、渲染 21 个图块（含首页与详细文档的重复展示图），未发现语法错误。第二轮进一步优化图示，见下节；两轮记录均为本地验证，不冒充 GitHub 线上页面截图验收。

没有获取客服 C 的可公开实机截图，不使用旧客服图片替代；首页、榜单和管理端的新截图也应在确认环境、账号与敏感信息后补充。没有登录生产服务器，不确认其版本、开关、数据规模或性能。

后续评测应分别覆盖需求更正、窗口外漏召回、证据覆盖与时效、来源故障和真实模型延迟。召回率、推荐质量、吞吐量和提升比例没有本次测量结果，不给出推测数字。

## 5. 第二轮图示与文档验收

本轮以展示分支 `codex/readme-platform-tour-20261203` 的 `0baaa305` 为修改基线，只调整 README、架构文档和配图；不修改业务代码，不发布本地 C 增量，也未重新执行第 2 节的业务测试。

- **阅读结构：** 总体架构后直接进入全栈业务、客服 C、混合检索、后台任务和部署；技术栈与取舍后置。每张核心图配关键说明和源码／开发版索引，完整 C 流程保留在详细文档。
- **总体架构：** 程序化 SVG 采用五层结构，后端三个模块等宽等高；Nginx 静态资源、浏览器请求与后端内部逻辑边界分开表达，交付支撑不画成请求节点。
- **配图交付：** 总体架构、混合检索、部署对照分别提供深浅两版，共 6 个 SVG。`.gitignore` 仅为这 6 个文件设置例外，其余资产仍沿用忽略规则，避免后续提交时漏掉 README 配图。
- **检查方式：** 对 README 和 7 份详细文档检查内部链接及锚点、图片引用；用本地 Mermaid 11 在深浅主题下实际渲染所有图块。SVG 逐项检查文字边界、不含脚本或外部图片依赖，并人工查看配图预览。
- **最终结果：** 212 处内部链接／锚点、9 处 HTML 图片引用通过；23 个 Mermaid 图块完成深浅两种主题渲染，0 解析或渲染错误；6 个 SVG 的 196 个文字元素均在对应容器内。`git diff --check` 通过。
- **主题选择：** 在接近 GitHub 桌面阅读宽度的本地预览中，三组 `<picture>` 均加载成功并按深浅模式选择正确文件；这不是 GitHub 在线页面验收。
- **本地预览：** 首页 8 个 Mermaid 图均已预渲染，打开预览文件无需联网加载脚本；深浅模式图片加载及页内目录跳转均已检查。该预览只用于本机查看，不随公开文档提交。

本轮不提供真实云模型效果、生产可用性、数据库迁移成功或端到端产品截图的证明。C 新增源码、V47/V48 迁移及配套索引未发布，具体范围见总体架构文档第 6 节；不能仅打开开关就把本展示分支当作完整 C 运行版本。
