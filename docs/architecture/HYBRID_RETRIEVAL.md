# 客服 C：知识构建、混合检索与证据核验

[返回 README](../../README.md#agent) · [客服编排](CUSTOMER_AGENT.md) · [验证范围](VALIDATION.md)

核对日期：2026-12-03。本页描述本地客服 C 当前链路。`ragb`、`RAG_B_*` 是复用的知识基础设施包名和配置名，不代表本文在介绍另一版客服。C 新增方法尚未包含在展示分支的业务代码中；本页明确列出算法，不将历史通用检索路径当作 C 的执行实现。

## 1. 离线构建：保留原文，索引可重建

```mermaid
flowchart TB
  source["GitHub README / 人工资料"] --> input["UTF-8 校验、来源与标题规范化"]
  input --> version["原文、内容哈希、文档版本"]
  version --> chunk["结构分块：标题、段落、代码围栏"]
  chunk --> mysql[("MySQL 原文与片段")]
  mysql --> embedding["bge-m3：1024 维"]
  embedding --> redis[("Redis JSON + HNSW")]
  redis --> publish["可见性检查后发布文档版本"]
  redis --> lexical["同代际中文词法索引"]
```

输入处理不等于删去原文中的所有噪声。当前正式结构分块保留连续原文范围，便于核对引用；README 过滤、知识单元筛选另有实验代码，不能混为已替代当前索引的流程。

| 对象 | 实际实现与意义 |
| --- | --- |
| 输入与文档版本 | `RagBDocumentInputs` 校验 UTF-8 和文件大小，清理标题，计算 SHA-256；`RagBDocumentService` 保存原文版本与片段。 |
| 分块策略 | `STRUCTURE_M3_512_768_64_V1`：目标 512 BGE Token，上限 768，章内重叠预算 64；不是每块固定 512 字或固定重叠 64 字。标题与代码围栏影响自然边界，超限不能静默丢尾部。 |
| 元数据 | 文档 ID、版本 ID、片段 ID、来源、章节路径及原文起止位置。UTF-16 字符偏移不是字节偏移，裁剪会避开代理对中间。 |
| Embedding | C 在查询时检查活动代际必须为 `bge-m3`、1024 维、上述分块策略和 `HNSW_HYBRID`。可用 Gitee 或固定 digest 的 Ollama；不能给旧向量换个模型名继续用。 |
| 索引发布 | `RagBIndexingService.index` 写入向量和代际—片段映射，确认片段数量与向量 key，再事务性标记版本 READY 并发布。失败标 FAILED，不把未完成索引当成已发布知识。 |
| C 中文词法索引 | 对同一 Redis JSON 前缀建立 `orange-rag-c-lex-{generation}-zh-v1`，字段包括正文、标题、来源及文档身份。查询前检查存在、完成索引、失败数和文档数量；失败报 `C_INDEX_NOT_READY`。它不是独立部署的搜索服务。 |

C 的中文词法索引准备脚本属于本地新增文件 `scripts/prepare-c-lexical-index.ps1`，展示分支未发布。该脚本还核对活动片段覆盖；只有有向量索引，不代表 C 的词法检索已经就绪。

## 2. 在线执行顺序

```mermaid
flowchart TD
  plan["有效需求 → 查询规划与标识符校验"] --> routes["customerRoutes"]
  routes --> vector["HNSW 向量召回"]
  routes --> words["中文正文 BM25"]
  routes --> names["项目名称召回"]
  vector --> valid["活动版本校验 → 规范化仓库身份去重"]
  words --> valid
  names --> valid
  valid --> rrf["项目级加权 RRF"]
  rrf --> rerank["可选代表片段重排；失败保序"]
  rerank --> screen["窗口内逐项目初筛；原文核对用途和冲突"]
  screen --> count["计数与保存快照；按数量交接"]
  count --> evidence["限定项目再次取证"]
  evidence --> verify["陈述及逐项需求核验"]
```

当前调用关系是 `CustomerKnowledge.search → RagBRedisStackRepository.customerRoutes`，不是把通用 `RagBSearchService.search` 的每个参数和过滤阶段照搬过来。

- 查询规划先读取有效需求；若改写加入不存在的设备型号、丢失否定条件，回退到原始需求。查询失败也保留可解释的回退状态。
- HNSW 用于近似向量近邻；正文通道补充技术标识符、具体词项。C 的 `rankedLexical` **显式调用 `setScorer("BM25")` 和 `setLanguage("chinese")`**，因此本页可以称其为 Redis 中文 BM25，而不能把整个项目所有词法路线都说成同一套 BM25。
- 每路上限为 `min(128, routeCandidateLimit)`；向量召回阈值 0.55 是该通道阈值，不是推荐可信概率。
- 只有当前可见文档、活动版本和指定项目范围内的片段能进入项目集合。名称命中提供身份线索，但不加入正文证据池。
- 初筛窗口 `REVIEW_LIMIT=12`。已确认数量在前五展示截断之前统计，但不代表整个知识库所有相关项目的总数。`window`、`atLeast`、`pending`、`unchecked` 记录窗口和未完成边界。

## 3. C 实际使用的 RRF 公式

`CustomerKnowledge.Project` 按规范化仓库聚合片段，对每个通道取该项目命中片段的最小名次。设缺失名次贡献为 0：

```text
R(r) = 1 / (60 + r)，r 从 1 开始；该路未召回时 R = 0
score(project) = R(vectorRank) + 0.2 × R(bm25Rank) + nameBonus
nameBonus = 0.1，仅当查询明确点名、项目身份匹配且 NAME 通道命中
```

数值示例仅用于解释算法，不是效果评测：向量第 2、正文第 5、未点名的项目，分数为 `1/62 + 0.2/65 ≈ 0.019206`；明确点名且 NAME 命中时为 `≈ 0.119206`。正文通道未命中则该项为 0。分数不是百分制，也不是“满足要求概率”。

**不要混淆同仓库内的三个公式：**

| 代码位置 | 公式差别 | 在此链路的角色 |
| --- | --- | --- |
| 本地 `CustomerKnowledge.Project.score` | 项目级最佳名次融合，点名常数奖励 | C 当前项目排序 |
| [RagBFusionScorer.score](../../orange-server/src/main/java/com/orangejd/server/ragb/retrieval/RagBFusionScorer.java) | 还含点名时 `3 × R(nameRank)` | 不能把它直接写成 C 的实际公式；C 复用其词法权重常量 |
| [RagBProjectEvidenceScorer.score](../../orange-server/src/main/java/com/orangejd/server/ragb/retrieval/RagBProjectEvidenceScorer.java) | 正文两路都没命中则为 0 | 通用正文评分，不是 C 的项目计数与初筛 |

## 4. 可选重排和失败回退

`CustomerKnowledge.rerankProjects` 为最多 24 个项目取代表正文片段，交给共享 `RagBReranker`。只有状态 APPLIED/SUCCEEDED 才采纳重排；明确点名的项目优先，其余未被重排覆盖的尾部仍保留。限定项目取证时，还可以对该项目片段重排，最多返回 8 条取证片段。

共享重排器默认关闭，默认模型 `bge-reranker-v2-m3`，每批 20 条、整体最多 80 条、整轮 5 秒、并发槽位 2；C 调用者的代表片段数量可能更小。每批响应必须完整、索引合法且分数有限。超时、缺凭据、HTTP 错误、忙碌或无效响应均整体保留原排序；不会拿半批新分数与原分数拼成一个“成功”结果。模型重排分独立保存，不能与 RRF 直接相加。

## 5. 从相关性到证据

```mermaid
flowchart LR
  need["Java + MCP + 本地部署"] --> facts["项目元数据与原文"]
  facts --> java["Java 元数据：语言依据"]
  facts --> mcp["MCP 配置段：功能依据"]
  facts --> local["只有名字含 Local：部署未知"]
  java --> result["逐条件输出，不以排名代替证明"]
  mcp --> result
  local --> result
```

以上为解释性案例，不宣称某一真实仓库通过验收。库内证据由 `CustomerKnowledge.evidence` 从原文版本重新截取：

```text
chunkId / documentId / versionId / hash
source / section / start / end / quote / cropped
```

查询与出卡阶段检查活动 generation、文档版本和哈希，避免拿旧片段支持新版本结论。引用必须属于该项目并能回读原文。`SATISFIED`、`PARTIAL`、`UNKNOWN`、`CONFLICT` 分别表示满足、部分满足、未核实和存在冲突；没提到不等于不存在，通用 ESP32 也不能证明兼容 ESP32-C3。正式卡和备选的资格由主 Agent 之外的校验约束，模型输出不直接取得权威性。

## 6. 源码、测试与版本边界

| 模块 | 可打开的基础实现 | 本地 C 专属实现 |
| --- | --- | --- |
| 文档处理 | [输入](../../orange-server/src/main/java/com/orangejd/server/ragb/service/RagBDocumentInputs.java)、[文档服务](../../orange-server/src/main/java/com/orangejd/server/ragb/service/RagBDocumentService.java)、[分块](../../orange-server/src/main/java/com/orangejd/server/ragb/ingest/RagBTokenChunker.java) | 当前本地分块有增量修正，不能用远端旧快照推断全部行为 |
| 索引 | [发布](../../orange-server/src/main/java/com/orangejd/server/ragb/service/RagBIndexingService.java)、[Redis 适配器](../../orange-server/src/main/java/com/orangejd/server/ragb/retrieval/RagBRedisStackRepository.java) | 适配器的 `customerRoutes`、中文 BM25 属于本地增量 |
| 项目检索 | 共享 [RRF 常量](../../orange-server/src/main/java/com/orangejd/server/ragb/retrieval/RagBFusionScorer.java) | `CustomerKnowledge.java`、`CustomerKnowledgeMapper.java`，位于 `orange-server/src/main/java/com/orangejd/server/customer/` |
| 重排 | [RagBReranker](../../orange-server/src/main/java/com/orangejd/server/ragb/retrieval/RagBReranker.java)、[异常回退测试](../../orange-server/src/test/java/com/orangejd/server/ragb/retrieval/RagBRerankerTest.java) | 项目代表片段选择和取证由 C 控制 |

其他推荐路径的候选、评分和评测可查阅历史[推荐说明](../RECOMMENDATION_SYSTEM.md)与[评测](../RECOMMENDATION_EVALUATION.md)；它们有各自版本基线，不能据其旧客服段落解释当前 C。现有启发式权重没有充分消融证明普遍最优。数据源更新滞后、初筛窗口上限、代表片段遗漏和外部模型延迟，都是后续应测量的误差来源。
