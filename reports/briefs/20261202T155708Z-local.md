# Agent Memory 简报｜2026-12-03

Claude-Mem v17.2.0 增加了默认关闭的语义距离上限，关键词检索仍可返回精确匹配。
Letta Code v0.34.79 在独立工作树中合并分叉的远程记忆。Hindsight v1.3.1 为单条事实的供应商故障计数设了上限。
调节检索范围时，可用实际查询核对 Claude-Mem 的距离阈值。遇到 Hindsight 整理积压时，可先查供应商状态和待处理事实。

## 已确认合并/发布的变更

| 项目 | 变化 | 状态 | 影响与行动 |
| --- | --- | --- | --- |
| [Claude-Mem](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.0) | 可在融合排序前过滤超出语义距离上限的 Chroma 候选 | 已发布，已核对 v17.2.0 标签源码 | 使用语义检索的团队可在实际查询上比较调整前后的结果。 |
| [Letta Code](https://github.com/letta-ai/letta-code/releases/tag/v0.34.79) | 本地和远程记忆分叉时，在独立工作树中合并和校验 | 已发布，已核对 v0.34.79 标签源码 | 使用可写远程 MemFS 的团队遇到同步阻塞时，可检查本地是否有重叠的未提交改动。 |
| [Hindsight](https://github.com/hindsightai/hindsight/releases/tag/v1.3.1) | 供应商故障时延后整理，按事实累计故障次数 | 已发布，已核对 v1.3.1 标签源码 | 自托管团队可在供应商恢复后检查积压及已标记失败的事实。 |

Claude-Mem 的工作进程启动时读取 `CLAUDE_MEM_SEARCH_MAX_DISTANCE`。空值关闭上限，非负有限值生效，非法值会记录警告并关闭上限。启用后，超限或缺少有效距离的 Chroma 候选会被过滤。按相关性排序时，FTS5 的关键词结果仍可参与融合。Chroma 查询失败时回退到 FTS5。

Letta Code 的同步需要已初始化的 Git 记忆仓库和后端的远程 MemFS 能力。远端仅领先时仍尝试在原目录快进。可写仓库两端分叉时，先在独立工作树合并并验证，再尝试应用到原目录。原目录有重叠的未提交改动时可能阻塞。合并或校验失败且允许修复时，可交给修复代理。再次整合前会检查剩余冲突和未提交文件。

Hindsight 在整理批次缩小到单条事实后，将持续遇到的暂时性错误（例如超时或 HTTP 503）纳入该事实的故障计数。计数低于阈值时保留待整理状态，由 worker 延时重排。达到阈值时，该事实进入失败处理，其余事实可继续。`HINDSIGHT_API_CONSOLIDATION_MAX_OUTAGE_RETRIES` 默认是 5。快速重试在 30 分钟的计数间隔内不会逐次消耗阈值。

## Star 变化

时间均为 UTC。前后两次观测相隔约 23.88 小时。7 日基线相隔约 6.999 日。30 日窗口缺少 ±6 小时内的有效基线。

| 项目 | 前次观测 | 本次观测 | 本次 Stars | 相邻净变化 | 7 日基线及净变化 | 30 日净变化 |
| --- | --- | --- | ---: | ---: | --- | --- |
| Claude-Mem | 12-01 16:05:35 | 12-02 15:58:38 | 121,329 | +241 | 11-25 15:59:37，+1,626 | — |
| Letta Code | 12-01 16:05:46 | 12-02 15:58:47 | 3,952 | +6 | 11-25 15:59:45，+37 | — |
| Hindsight | 12-01 16:05:49 | 12-02 15:58:51 | 64,529 | +97 | 11-25 15:59:48，+1,191 | — |

## 新候选线索对比

| 线索 | 搜索描述所列方向 | 许可证（搜索元数据） | 待核实 |
| --- | --- | --- | --- |
| [RE-call](https://github.com/GiulioDER/RE-call) | SQLite 或 PostgreSQL 记忆，检索可返回置信度、来源和拒答判断 | AGPL-3.0 | 拒答阈值、校准方法和检索实现 |
| [dsh-jiyiti-memory](https://github.com/GuyeQiuchen/dsh-jiyiti-memory) | DeepSeek Harness 的启动记忆和磁盘页，按需召回 | 未核实 | 写入、召回入口和依赖 |
| [keepsake](https://github.com/samir777-eng/keepsake) | Claude Code 插件和 MCP 服务，描述称由人确认后保存长期记忆 | Apache-2.0 | 审批流程、持久化和召回实现 |

本轮覆盖 24 个仓库的元数据、HEAD 及完整增量 Release。两条无 Star 门槛的查询各取首页，共 40 条结果。三项发布变化经静态审读，候选仅按搜索描述初筛。本轮无新增收录。Star 数据反映 GitHub 关注度。本轮未运行上游代码或评测。

<details markdown="1"><summary>证据与时间</summary>

批次 `20261202T155708Z-local`，原始来源观测截至 2026-12-02T15:59:44.619Z。

- **Claude-Mem**。距离上限于 2026-12-01T17:52:42Z 合入。v17.2.0 于 2026-12-02T00:43:18Z 发布，注释标签剥离至 `7cf21292dbd4de396a7d71e8b0ca3daf7623d455`。固定源码观测截至 2026-12-02T16:03:19.714Z。证据等级 `code_inspected`。[合入提交](https://github.com/thedotmack/claude-mem/commit/8722fc8b8ef266fed775bee55df82b949837e749) · [工作进程配置](https://github.com/thedotmack/claude-mem/blob/7cf21292dbd4de396a7d71e8b0ca3daf7623d455/src/services/worker-service.ts#L1379-L1397) · [距离判定](https://github.com/thedotmack/claude-mem/blob/7cf21292dbd4de396a7d71e8b0ca3daf7623d455/src/services/worker/search/types.ts#L42-L53) · [Chroma 候选](https://github.com/thedotmack/claude-mem/blob/7cf21292dbd4de396a7d71e8b0ca3daf7623d455/src/services/worker/search/strategies/ChromaSearchStrategy.ts#L261-L276) · [排序与 FTS5 回退](https://github.com/thedotmack/claude-mem/blob/7cf21292dbd4de396a7d71e8b0ca3daf7623d455/src/services/worker/SearchManager.ts#L590-L655)。
- **Letta Code**。合并于 2026-12-01T20:54:31Z。v0.34.79 于 2026-12-02T06:57:18Z 发布，标签指向 `20ae344846145f5361e9b30d276acded9555b703`。源码观测截至 2026-12-02T16:01:21.004Z。证据等级 `code_inspected`。[合入提交](https://github.com/letta-ai/letta-code/commit/8f41961dc9dc35e2c2585a4cf817cc515c202345) · [回合后入口](https://github.com/letta-ai/letta-code/blob/20ae344846145f5361e9b30d276acded9555b703/src/agent/memory-post-turn-sync.ts#L167-L231) · [同步及工作树合并](https://github.com/letta-ai/letta-code/blob/20ae344846145f5361e9b30d276acded9555b703/src/agent/memory-sync.ts#L330-L479) · [修复结果检查](https://github.com/letta-ai/letta-code/blob/20ae344846145f5361e9b30d276acded9555b703/src/agent/memory-repair.ts#L224-L327)。
- **Hindsight**。供应商故障延后整理的改动于 2026-12-01T18:30:52Z 合入。v1.3.1 于 2026-12-02T14:51:08Z 发布，注释标签剥离至 `931ace5ed911be6e988ed388f115823eb25109f6`，标签源码已包含按事实计数的实现。固定源码观测截至 2026-12-02T16:04:10.163Z。证据等级 `code_inspected`。[合入提交](https://github.com/hindsightai/hindsight/commit/da27ef6c55f486c274d56efd8a26b81c6d052659) · [单条故障判定](https://github.com/hindsightai/hindsight/blob/931ace5ed911be6e988ed388f115823eb25109f6/hindsight-api-slim/hindsight_api/engine/consolidation/consolidator.py#L4335-L4350) · [计数和失败分支](https://github.com/hindsightai/hindsight/blob/931ace5ed911be6e988ed388f115823eb25109f6/hindsight-api-slim/hindsight_api/engine/consolidation/consolidator.py#L2942-L2968) · [配置默认值](https://github.com/hindsightai/hindsight/blob/931ace5ed911be6e988ed388f115823eb25109f6/hindsight-api-slim/hindsight_api/config.py#L2253-L2255) · [任务重新排队](https://github.com/hindsightai/hindsight/blob/931ace5ed911be6e988ed388f115823eb25109f6/hindsight-api-slim/hindsight_api/engine/memory_engine.py#L5515-L5566)。
- 两条查询均有下一页。七个 HEAD 变化取得 compare，Hindsight 和 OpenViking 的文件清单达到 300 条。尚未审读的变化和发行项留在维护待办。

</details>
