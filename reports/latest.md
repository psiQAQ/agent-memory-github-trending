# Agent Memory 简报｜2026-12-09

OpenViking 合入了 OVPack 覆盖恢复修复。写入开始后若中断，目标可能只恢复了一部分，可以用原包重跑。
Hindsight 调整了时间窗召回的评分。Claude-Mem v17.2.6 在 OpenCode V2 压缩完成后提醒保存工作状态。
覆盖重要 OpenViking 数据前先备份目标，恢复后等索引任务完成再恢复业务写入。

## 已确认合并/发布的变更

| 项目 | 变化 | 状态 | 影响与行动 |
| --- | --- | --- | --- |
| [OpenViking](https://github.com/volcengine/OpenViking/commit/c603ed3a424dd3c8ec19593368b1f3e7d629618b) | OVPack 校验后再覆盖，写入中断可用原包重跑 | 已合并，发行待核实 | 已有数据的目标在覆盖前需要独立备份。恢复后确认索引任务也已成功。 |
| [Hindsight](https://github.com/hindsightai/hindsight/commit/3685ffa086bd806a5ca9423961a6db782da72707) | 按事实日期到时间窗的距离计算时序分 | 已合并，发行待核实 | 日期事实与当天的其他事实获得相同的时间匹配分。升级后可用相同的日期查询检查排序。 |
| [Claude-Mem](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.6) | OpenCode V2 压缩完成后提醒保存工作状态 | 已发布 v17.2.6 | 依赖工作状态连续性的用户可检查下一次请求里写工具是否成功。 |

单文件和分卷导入或恢复会先检查包完整性和向量兼容性，再按冲突策略处理。默认 `fail`，需显式选择 `overwrite`。在该分支中，替换可跳过内容相同的文件，清理已替换范围内包里没有的旧路径。写入中断可能同时影响文件和索引，需从同一包重新发起覆盖。向已有账户恢复整包时需要 ROOT 或 ADMIN。

PostgreSQL 的时序召回在查询得到时间窗且该分支启用时计算这一分数。窗内任意时刻得 1 分，窗外从最近边界线性衰减，到半个窗长降至 0。无日期的种子和邻居分别保留 0.5 和 0.3 的回退分，邻居最终时序分还会考虑传播分。

OpenCode V2 插件收到成功压缩事件后，在后续请求的上下文中提醒调用 `work_state_write`。`CLAUDE_MEM_WORK_STATE_ENABLED` 默认开启。一次压缩最多给两次提醒，观察到写工具返回非错误时清除待提醒状态。工作状态仍取决于后续工具执行；压缩期间只生成摘要。

## Star 变化

观测时刻均为 UTC。相邻两次观测相距约 24.07 小时，7 日基线的实际跨度约 167.99 小时，30 日基线约 719.78 小时。表中只列本轮审读的项目。

| 项目 | 前次观测 | 本次观测 | 本次 Stars | 相邻净变化 | 7 日基线及净变化 | 30 日基线及净变化 |
| --- | --- | --- | ---: | ---: | --- | --- |
| OpenViking | 12-07 16:01:09 | 12-08 16:05:21 | 43,382 | +67 | 12-01 16:06:13，+280 | 11-08 16:18:28，+1,591 |
| Hindsight | 12-07 16:00:50 | 12-08 16:05:02 | 66,767 | +1,422 | 12-01 16:05:49，+2,335 | 11-08 16:18:02，+6,909 |
| Claude-Mem | 12-07 16:00:38 | 12-08 16:04:50 | 122,220 | +112 | 12-01 16:05:35，+1,132 | 11-08 16:17:49，+7,466 |

## 新候选线索对比

| 线索 | 搜索描述所列方向 | 许可证（搜索元数据） | 待核实 |
| --- | --- | --- | --- |
| [Agent Memory Benchmarks](https://github.com/RonsenbergVI/agent-memory-benchmarks) | 开放的 Agent 记忆评测及参考 | MIT | 数据、评分实现及可复现配置 |
| [Alexein Agent Memory Bench](https://github.com/Alexein-AI/agent-memory-bench-alexein) | 公开答卷和评测运行入口，声明使用 NVIDIA 的评分工具 | MIT | 评分器版本、数据边界及 API 依赖 |
| [AgenticMemoryBenchmarkLab](https://github.com/nacmonad/AgenticMemoryBenchmarkLab) | 面向编码 Agent 的 Pi 与 LongMemEval-V2 评测 | MIT | 比较组、模型配置及费用约束 |
| [Group Chat Memory Benchmark](https://github.com/agentmsgr/group-chat-memory-benchmark) | 一人和多个 Agent 的群聊记忆评测 | MIT | 数据划分、评分规则及榜单可复核性 |
| [琅嬛分层记忆](https://github.com/tanbopiao/langhuan-memory) | 工作窗、会话史、语义摘要与检索四层会话记忆，描述称无第三方依赖 | MIT | 持久化、摘要生成及检索实际依赖 |

元数据、HEAD 和完整增量 Release 各覆盖 24 个仓库。两条无 Star 门槛的查询分别返回 20 条和 4 条，前一条只查了第一页。五条候选按描述初筛，登记池共 50 项。源码审读未运行上游程序或评测，Star 变化只记录关注度。

<details markdown="1"><summary>证据与时间</summary>

- 批次 `20261208T160411Z-local`，观测截止 2026-12-08 16:05:54.094 UTC。 [本轮快照](../data/snapshots/2026/12/20261208T160411Z-local.json)
- OpenViking · `code_inspected` · 合入 2026-12-08 09:53:38 UTC，源码观测 2026-12-08 16:09:03 至 16:09:58 UTC。 [路由](https://github.com/volcengine/OpenViking/blob/c603ed3a424dd3c8ec19593368b1f3e7d629618b/openviking/server/routers/pack.py) · [冲突默认值](https://github.com/volcengine/OpenViking/blob/c603ed3a424dd3c8ec19593368b1f3e7d629618b/openviking/storage/ovpack/format.py#L187) · [覆盖实现](https://github.com/volcengine/OpenViking/blob/c603ed3a424dd3c8ec19593368b1f3e7d629618b/openviking/storage/ovpack/overwrite.py#L221) · [恢复指南](https://github.com/volcengine/OpenViking/blob/c603ed3a424dd3c8ec19593368b1f3e7d629618b/docs/zh/guides/09-ovpack.md#L351)
- Hindsight · `code_inspected` · 合入 2026-12-08 10:42:54 UTC，源码观测 2026-12-08 16:08:16 至 16:10:43 UTC。 [调用入口](https://github.com/hindsightai/hindsight/blob/3685ffa086bd806a5ca9423961a6db782da72707/hindsight-api-slim/hindsight_api/engine/memory_engine.py#L10486) · [距离函数](https://github.com/hindsightai/hindsight/blob/3685ffa086bd806a5ca9423961a6db782da72707/hindsight-api-slim/hindsight_api/engine/memories/pg/recall.py#L330) · [回归用例](https://github.com/hindsightai/hindsight/blob/3685ffa086bd806a5ca9423961a6db782da72707/hindsight-api-slim/tests/test_temporal_window_proximity.py)
- Claude-Mem · `code_inspected` · 发布 2026-12-07 19:10:42 UTC，剥离发行 tag 并读取固定源码于 2026-12-08 16:09:07 至 16:10:01 UTC。 [事件与提醒入口](https://github.com/thedotmack/claude-mem/blob/e84edc8b6a02eefe1faf6d7323d117b4bea5b62a/src/integrations/opencode-plugin/v2.ts) · [提醒次数](https://github.com/thedotmack/claude-mem/blob/e84edc8b6a02eefe1faf6d7323d117b4bea5b62a/src/integrations/opencode-plugin/compaction-save.ts) · [开关](https://github.com/thedotmack/claude-mem/blob/e84edc8b6a02eefe1faf6d7323d117b4bea5b62a/src/shared/work-state-setting.ts)

</details>
