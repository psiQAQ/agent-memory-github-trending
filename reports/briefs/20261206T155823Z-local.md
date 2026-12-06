# Agent Memory 简报｜2026-12-07

Letta Code v0.34.93 读取 MemFS v2 的子目录文件时，会提示代理核对笔记中的陈旧信息。
Causal Memory 修正了图检索的共现边权重更新，已合入主分支。
依赖 MemFS 笔记采取行动时，先核对当前来源。固定 Causal Memory 发行版的用户可关注包含此修复的后续版本。

## 已确认合并/发布的变更

| 项目 | 变化 | 状态 | 影响与行动 |
| --- | --- | --- | --- |
| [Letta Code](https://github.com/letta-ai/letta-code/releases/tag/v0.34.93) | Memory 工具读取子目录文件时附加时效核对提醒 | 已发布 v0.34.93 | 代理根据旧记忆改代码或处理工单前，先检查当前状态。 |
| [Causal Memory](https://github.com/JingxuanC/causal-memory/commit/9d1319f1e6c2846ecf4caed92b5bd280fca1b3f1) | 共现边按保留系数更新，恢复重复共同激活的增强效果 | 已合并，发行待核实 | 依赖图检索的用户可用同一组查询核对后续发行。 |

成功读取文件时，工具在正文末尾附加核对提醒。目录浏览走独立分支。根级核心记忆已经在上下文中，直接请求会报错。CLI 摘要先移除末尾提醒，再统计正文。

图检索有种子且启用权重更新时，已有有效共现边先保留旧权重的 99.5%，两个端点都被激活时再加 0.02，上限为 2.0。默认图检索入口启用更新，内部新颖性检测显式关闭。 默认种子权重为 0.2 时，第一次共同激活由旧式的 0.021 变为 0.219。数值来自公式推导，修改作用于内存图中的有效共现边。

## Star 变化

观测时刻为 UTC。相邻观测相隔约 24.012 小时，7 日实际跨度约 6.9995 日。Letta Code 的 30 日实际跨度约 29.9924 日。Causal Memory 的 30 日目标时刻前后各 6 小时没有合格基线。

| 项目 | 前次观测 | 本次观测 | 本次 Stars | 相邻净变化 | 7 日基线及净变化 | 30 日基线及净变化 |
| --- | --- | --- | ---: | ---: | --- | --- |
| Letta Code | 12-05 15:58:29 | 12-06 15:59:13 | 3,971 | +2 | 11-29 15:59:53，+40 | 11-06 16:10:11，+178 |
| Causal Memory | 12-05 15:59:11 | 12-06 15:59:56 | 112 | 0 | 11-29 16:00:36，+1 | — |

## 新候选线索对比

| 线索 | 搜索描述所列方向 | 许可证（搜索元数据） | 待核实 |
| --- | --- | --- | --- |
| [gsnote](https://github.com/gscode1/gsnote) | 通过 MCP 提供 SQLite 笔记、混合检索和本地嵌入 | Apache-2.0 | 检索融合、索引更新和宿主 |
| [Marrow](https://github.com/desikai-lab/Marrow) | 通过 MCP 提供持久任务、版本化文档和语义代码搜索 | MIT | 存储载体与任务恢复路径 |
| [agentdream](https://github.com/mvplab-ai/agentdream) | 基于对话证据整理重复与陈旧记忆 | MIT | 模型依赖、冲突处理和修改确认 |
| [spindle](https://github.com/bordenet/spindle) | 从 Coding Agent 会话提出记忆与技能修订 | MIT | 日志覆盖及建议如何复核 |

元数据、HEAD 和完整增量 Release 各覆盖 24 个仓库。两个无 Star 门槛的查询各取第一页，共返回 40 条。六条线索按描述初筛，登记池仍为 50 项。技术变化来自两项固定源码审读，未运行上游代码或评测。

<details markdown="1"><summary>证据与时间</summary>

批次 `20261206T155823Z-local`，来源观测截至 2026-12-06T16:00:04.665Z。

- **Letta Code**。改动于 2026-12-05T22:59:12Z 合入。v0.34.93 于 2026-12-06T09:18:11Z 发布，标签直接指向 `b644248009b968dc7460c0c1065465f5c132bfe8`。固定源码观测截至 2026-12-06T16:03:44.695Z，证据为 `code_inspected`。[发行](https://github.com/letta-ai/letta-code/releases/tag/v0.34.93) · [PR](https://github.com/letta-ai/letta-code/pull/6165) · [文件与目录分支](https://github.com/letta-ai/letta-code/blob/b644248009b968dc7460c0c1065465f5c132bfe8/src/tools/impl/memory.ts#L288-L387) · [终端摘要](https://github.com/letta-ai/letta-code/blob/b644248009b968dc7460c0c1065465f5c132bfe8/src/cli/helpers/memory-read-summary.ts#L11-L35)。 v0.34.91 的发行日志首次列出该变更。[发行日志](https://github.com/letta-ai/letta-code/releases/tag/v0.34.91)
- **Causal Memory**。修复于 2026-12-06T04:14:48Z 合入默认分支。固定源码观测截至 2026-12-06T16:03:08.517Z，证据为 `code_inspected`。增量查询返回的既有 Release 为 v0.10.0，本次改动的发行包含关系待核实。[合入提交](https://github.com/JingxuanC/causal-memory/commit/9d1319f1e6c2846ecf4caed92b5bd280fca1b3f1) · [图检索入口](https://github.com/JingxuanC/causal-memory/blob/9d1319f1e6c2846ecf4caed92b5bd280fca1b3f1/crates/causal-memory/src/hippocampus/mod.rs#L526-L553) · [调用与参数](https://github.com/JingxuanC/causal-memory/blob/9d1319f1e6c2846ecf4caed92b5bd280fca1b3f1/crates/causal-memory/src/hippocampus/mod.rs#L677-L697) · [权重递推](https://github.com/JingxuanC/causal-memory/blob/9d1319f1e6c2846ecf4caed92b5bd280fca1b3f1/crates/causal-memory/src/hippocampus/mod.rs#L1038-L1054) · [权重上限](https://github.com/JingxuanC/causal-memory/blob/9d1319f1e6c2846ecf4caed92b5bd280fca1b3f1/crates/causal-memory/src/hippocampus/utils.rs#L4) · [回归用例设计](https://github.com/JingxuanC/causal-memory/blob/9d1319f1e6c2846ecf4caed92b5bd280fca1b3f1/crates/causal-memory/tests/advanced_dynamics.rs#L224-L261) · [既有 Release](https://github.com/JingxuanC/causal-memory/releases/tag/v0.10.0)。
- 四个变动 HEAD 取得 compare。Letta Code 文件列表达到 300 项，结论限定在本次读取改动。Hindsight 依赖变动与 Memorax Code 文档检查留待审读。

</details>
