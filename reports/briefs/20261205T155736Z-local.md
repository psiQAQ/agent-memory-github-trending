# Agent Memory 简报｜2026-12-06

Claude-Mem v17.2.4 的手动相关性搜索可以让更早的记录参与排序。
Cognee MCP 固定了核心库版本。OpenViking React 0.4.0 增加了每周编译排程辅助函数。
Claude-Mem 用户可用已知旧记录复查手动搜索。使用 Cognee MCP 源码安装时，先核对 Python 版本。

## 已确认合并/发布的变更

| 项目 | 变化 | 状态 | 影响与行动 |
| --- | --- | --- | --- |
| [Claude-Mem](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.4) | 手动相关性搜索的 Chroma 路径跳过默认近期窗口 | 已发布 v17.2.4 | 使用 Chroma 搜索旧观察记录时，可用已知样本复查结果。 |
| [Cognee MCP](https://github.com/topoteretes/cognee/commit/351fc3274bd7697307e5caec3cd487fdcac62329) | 项目清单和锁文件固定 Cognee 1.6.12 | 已合并，MCP 发行待核实 | 从源码安装时核对 Python 版本和锁文件。 |
| [OpenViking React](https://github.com/volcengine/OpenViking/releases/tag/react%400.4.0) | 客户端导出每周编译排程的缺省值辅助函数 | 已发布 react@0.4.0 | 接入每周编译排程时，检查调用端是否显式传入星期参数。 |

Claude-Mem v17.2.4 中，带查询文本的手动相关性搜索在 Chroma 可用时跳过默认近期窗口，较旧记录可以参与排序。提示词自动注入仍沿用配置的近期窗口，默认 90 天，设为 0 时关闭。Chroma 查询失败时，手动搜索回退到 FTS5。

Cognee MCP 的 `pyproject.toml` 和 `uv.lock` 都固定依赖 Cognee 1.6.12。使用该提交从源码安装的用户受此约束，清单要求 Python 3.10 至 3.13。核心库的 v1.6.12 已发行，包含这次锁定的 MCP 包仍待确认。

`@openviking/react` 0.4.0 从 `/client` 子路径导出 `resolveCompileScheduleWeekday`。宿主调用这个每周编译排程辅助函数时，`null` 或 `undefined` 回到数值 `1`，显式传入的数值原样返回。

## Star 变化

观测时刻为 UTC。三行各自的相邻间隔约 22.63 小时，7 日实际间隔约 6.996 日。30 日目标时刻的 ±6 小时范围内没有合格观测。

| 项目 | 前次观测 | 本次观测 | 本次 Stars | 相邻净变化 | 7 日基线及净变化 | 30 日 |
| --- | --- | --- | ---: | ---: | --- | --- |
| Claude-Mem | 12-04 17:20:16 | 12-05 15:58:21 | 121,832 | +99 | 11-28 16:03:29，+1,498 | — |
| Cognee | 12-04 17:20:54 | 12-05 15:58:57 | 33,854 | +19 | 11-28 16:04:06，+167 | — |
| OpenViking | 12-04 17:20:45 | 12-05 15:58:49 | 43,231 | +21 | 11-28 16:03:58，+257 | — |

## 新候选线索对比

| 线索 | 搜索描述所列方向 | 许可证（搜索元数据） | 待核实 |
| --- | --- | --- | --- |
| [dream](https://github.com/dullroar/dream) | 按仓库审查 Coding Agent 记忆，提出清理建议 | MIT | 证据输入、建议是否自动落盘 |
| [stale-recall-bench](https://github.com/alchimestre/stale-recall-bench) | 用固定 SWE-bench 任务评测陈旧记忆 | MIT | 数据版本、模型、评分协议 |
| [mem-agents](https://github.com/drly77/mem-agents) | Claude Code 记忆检索，描述列出 SQLite FTS5、bge-m3 和重排 | MIT | 索引更新方式与模型依赖 |

三类来源各覆盖 24 个仓库。两条无 Star 门槛的搜索共返回 32 条，广泛搜索只取首页，新建仓库查询返回全部 12 条。三项技术变化来自固定源码审读，候选按描述初筛，本轮未新增收录。未运行上游代码或评测。

<details markdown="1"><summary>证据与时间</summary>

批次 `20261205T155736Z-local`，来源观测截至 2026-12-05T15:59:18.880Z。

- **Claude-Mem** v17.2.4 于 2026-12-04T19:34:44Z 发布。附注标签指向提交 `3717fbc32edd8ec0a3bc54f39ece6de21b0190a5`，固定源码观测截至 2026-12-05T16:02:52.529Z，证据 `code_inspected`。[发行](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.4) · [时间窗修复](https://github.com/thedotmack/claude-mem/commit/5f7c82586a3786777dfb79141a4d7d2491d813ef) · [手动搜索分支](https://github.com/thedotmack/claude-mem/blob/3717fbc32edd8ec0a3bc54f39ece6de21b0190a5/src/services/worker/SearchManager.ts#L576-L615) · [注入入口](https://github.com/thedotmack/claude-mem/blob/3717fbc32edd8ec0a3bc54f39ece6de21b0190a5/src/services/worker/http/routes/SearchRoutes.ts#L702-L720) · [关键词融合](https://github.com/thedotmack/claude-mem/blob/3717fbc32edd8ec0a3bc54f39ece6de21b0190a5/src/services/worker/search/SearchOrchestrator.ts#L175-L198)。
- **Cognee MCP** 于 2026-12-04T20:21:23Z 合入依赖固定，锁文件正文通过 Git blob 取得，观测截至 2026-12-05T16:01:27.261Z，证据 `code_inspected`。[合入提交](https://github.com/topoteretes/cognee/commit/351fc3274bd7697307e5caec3cd487fdcac62329) · [依赖清单](https://github.com/topoteretes/cognee/blob/351fc3274bd7697307e5caec3cd487fdcac62329/cognee-mcp/pyproject.toml#L1-L19) · [锁文件版本](https://github.com/topoteretes/cognee/blob/351fc3274bd7697307e5caec3cd487fdcac62329/cognee-mcp/uv.lock#L990-L994) · [核心库发行](https://github.com/topoteretes/cognee/releases/tag/v1.6.12)。
- **OpenViking React** 的 `react@0.4.0` 于 2026-12-04T23:34:13Z 发布，标签直接指向提交 `2b68740280312dd372c7a4ca1708aca20a8ab658`，固定源码观测截至 2026-12-05T16:01:28.867Z，证据 `code_inspected`。[发行](https://github.com/volcengine/OpenViking/releases/tag/react%400.4.0) · [包入口](https://github.com/volcengine/OpenViking/blob/2b68740280312dd372c7a4ca1708aca20a8ab658/frontend/packages/react/package.json) · [客户端导出](https://github.com/volcengine/OpenViking/blob/2b68740280312dd372c7a4ca1708aca20a8ab658/frontend/packages/react/src/client/index.ts#L1-L2) · [默认值实现](https://github.com/volcengine/OpenViking/blob/2b68740280312dd372c7a4ca1708aca20a8ab658/frontend/packages/react/src/client/compile-schedule.ts#L1-L6)。
- 五个变动 HEAD 取得 compare。OpenViking 文件清单达到 300 项，审读限定在已发行客户端的导出与参数默认值。其余变化按待办记录。

</details>
