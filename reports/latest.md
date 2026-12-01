# Agent Memory 简报｜2026-12-02

Claude-Mem v17.1.2 已把语义召回和关键词召回合并排序，精确标识符可以通过关键词排名进入结果。
Graphiti 修复了多组时间过滤共享参数的问题。Hindsight 和 Agent Memory Benchmark 已迁到 hindsightai，仓库 ID 均未变。
依赖精确标识符检索的 Claude-Mem 用户可核对版本。Graphiti 用户可关注包含该修复的发行版本。

## 已确认合并/发布的变更

| 项目 | 变化 | 状态 | 影响与行动 |
| --- | --- | --- | --- |
| [Claude-Mem](https://github.com/thedotmack/claude-mem/releases/tag/v17.1.2) | 按相关性搜索时合并 Chroma 与 SQLite FTS5 排名 | 已发布，已核对 v17.1.2 标签和源码 | 检索文件名、标识符和精确术语时，可核对生产使用的版本与排序参数。 |
| [Graphiti](https://github.com/getzep/graphiti/commit/912de012ebe64c737b325f2d942584aa4956105d) | 为各组边时间条件分配独立参数 | 已合并，发行包含关系待核实 | 使用多组 OR 时间条件的查询受影响，可按固定版本检查。 |

Claude-Mem 的 worker 在查询有文本、Chroma 可用且按相关性排序时，按结果类型融合两路排名，再分页。默认相关性排序和显式相关性排序都可进入该分支。Chroma 未初始化或查询失败时使用 FTS5，纯条件查询走 SQLite。按日期排序有独立路径。每次提示自动注入可对关键词候选使用时间窗口，主动输入的关键词查询可匹配更早记录。

Graphiti 的边查询按外层条件组及组内条件编号生成参数名，覆盖 `valid_at`、`invalid_at`、`created_at` 和 `expired_at`。需要绑定日期的多组 OR 条件可各用自己的日期，空值判断沿用原分支。上游回归用例针对 Neo4j 的查询文本与参数映射。

## 仓库迁移

[Hindsight](../projects/vectorize-io--hindsight.md) 和 [Agent Memory Benchmark](../projects/vectorize-io--agent-memory-benchmark.md) 的 GitHub 规范名称现分别为 `hindsightai/hindsight` 和 `hindsightai/agent-memory-benchmark`。跟踪继续使用原有 ID 1086419061 和 1179100197，保留同一 Star 序列。迁移的具体发生时间未核实。

## Star 变化

时间均为 UTC。相邻观测相隔约 24.06 小时，7 日基线间隔约 6.996 日。四个项目最接近 30 日的基线相隔约 31 日，超出 ±6 小时容差。

| 项目 | 前次观测 | 本次观测 | 本次 Stars | 相邻净变化 | 7 日基线及净变化 | 30 日净变化 |
| --- | --- | --- | ---: | ---: | --- | --- |
| Claude-Mem | 11-30 16:01:50 | 12-01 16:05:35 | 121,088 | +280 | 11-24 16:11:43，+1,613 | — |
| Graphiti | 11-30 16:01:44 | 12-01 16:05:27 | 33,225 | +25 | 11-24 16:11:37，+168 | — |
| Hindsight | 11-30 16:02:03 | 12-01 16:05:49 | 64,432 | +181 | 11-24 16:11:55，+1,332 | — |
| Agent Memory Benchmark | 11-30 16:02:25 | 12-01 16:06:17 | 173 | 0 | 11-24 16:12:17，+3 | — |

## 新候选线索对比

| 线索 | 搜索描述所列方向 | 许可证（搜索元数据） | 待核实 |
| --- | --- | --- | --- |
| [memory-pr](https://github.com/himanshu748/memory-pr) | 把共享记忆组织为 Git 中的 Markdown 图，并审查提交的关系 | MIT | 写入约束、事实合并与审查实现 |
| [memory-manager](https://github.com/almightie0214/memory-manager) | 本地 MCP 服务，提供嵌入检索和笔记导出 | MIT | 索引持久化、嵌入依赖与更新机制 |
| [Thaladex](https://github.com/Gavinbombay/Thaladex) | 情节与双时间事实分层，描述列有图检索 | Apache-2.0 | 公开实现、宿主接入和评测资产 |

固定观测覆盖 24 个项目的元数据、HEAD 和完整增量 Release。两条无 Star 门槛的查询各取首页，共 37 条结果。两项实现经静态审读，候选仅按搜索描述初筛，本轮没有新增收录。Star 变化反映 GitHub 关注度。上游代码、测试和评测均未执行。

<details markdown="1"><summary>证据与时间</summary>

批次 `20261201T160412Z-local`，原始来源观测截至 2026-12-01T16:06:52.812Z。

- **Claude-Mem**。融合提交于 2026-11-30T21:09:29Z 合入，v17.1.2 于 2026-11-30T22:41:31Z 发布。注释标签剥离至 `8f9f7649fca8e7991056053a476b74a7355d6c5e`，其父链包含融合提交。标签源码观测截至 2026-12-01T17:11:51.626Z。[合入提交](https://github.com/thedotmack/claude-mem/commit/72637708600961837e28fd08f0aec2feed653bf0) · [worker 入口](https://github.com/thedotmack/claude-mem/blob/8f9f7649fca8e7991056053a476b74a7355d6c5e/src/services/worker/SearchManager.ts#L564-L645) · [融合与参数](https://github.com/thedotmack/claude-mem/blob/8f9f7649fca8e7991056053a476b74a7355d6c5e/src/services/worker/search/SearchOrchestrator.ts#L162-L212) · [回归用例设计](https://github.com/thedotmack/claude-mem/blob/170de9d6b1d6df27d0cd6affccb950ef4c100dbb/tests/worker/search/relevance-fusion.test.ts#L81-L149)。证据等级 `code_inspected`。
- **Graphiti**。修复合入于 2026-11-30T20:08:41Z，补充观测截至 2026-12-01T17:10:12.182Z。增量观测未见新的 GitHub Release。[时间条件](https://github.com/getzep/graphiti/blob/912de012ebe64c737b325f2d942584aa4956105d/graphiti_core/search/search_filters.py#L156-L281) · [Neo4j 查询构造用例](https://github.com/getzep/graphiti/blob/912de012ebe64c737b325f2d942584aa4956105d/tests/utils/search/test_temporal_filter_collision.py#L19-L90)。证据等级 `code_inspected`。
- **迁移**。GitHub 通过原登记地址回传相同仓库 ID 和新名称。Hindsight 观察于 2026-12-01T16:05:49.795Z，Agent Memory Benchmark 观察于 2026-12-01T16:06:17.516Z。[Hindsight 元数据](https://api.github.com/repos/hindsightai/hindsight) · [AMB 元数据](https://api.github.com/repos/hindsightai/agent-memory-benchmark)。
- 两条搜索分别返回 17 和 20 条，第二条还有下一页。六个 HEAD 变化范围取得 compare，Memorax Code 的文件清单达到 300 条。其余变化留待审读。

</details>
