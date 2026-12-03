# Agent Memory 简报｜2026-12-04

Hindsight 的文档追加在旧分块可核验时保留前序块，只重切旧尾块和新增文本。
Claude-Mem 为语义注入增加同一来源会话的可选上限。OpenViking 的 Item Search 需要 VikingDB。AMB 新增 DolphinBench 的 Hermes + Hindsight 接入。
常做文档增量写入的团队可关注 Hindsight 的发行包含情况。使用 OpenViking 本地索引的团队可继续使用普通搜索。

## 已确认合并/发布的变更

| 项目 | 变化 | 状态 | 影响与行动 |
| --- | --- | --- | --- |
| [Hindsight](https://github.com/hindsightai/hindsight/commit/d8d03e044ce172437dfa99079791947adc7781b4) | 追加文档时保留可核验的前序块，只重切尾块及新文本 | 已合并，发行包含关系待核实 | 使用 append 的团队可关注修改分块配置后的增量写入。 |
| [Claude-Mem](https://github.com/thedotmack/claude-mem/commit/d03b63b9af95e171c05ea535cdd153aeb613829c) | 语义上下文可按来源会话限制注入条数 | 已合并，发行包含关系待核实 | 已启用语义注入的团队可用长会话查询评估候选多样性。 |
| [OpenViking](https://github.com/volcengine/OpenViking/commit/ed367d762ddb2fed535f58291487a25cf6d68004) | Item Search 限定到支持该能力的 VikingDB 集合 | 已合并，发行包含关系待核实 | 接入前核对后端、集合配置及账号分区。 |
| [Agent Memory Benchmark](https://github.com/hindsightai/agent-memory-benchmark/commit/7ac44ddfbbcafffab39af736cc91b40be33dc17c) | 增加 DolphinBench 的 Hermes + Hindsight 评测入口 | 已合并，发行包含关系待核实 | 可核对评测设置，当前提交无新分数可用于比较。 |

Hindsight 的 `update_mode="append"` 要求 `document_id` 和文档原文存储。增量路径核对存量块序号、内容哈希及文档尾部。核对通过时保留前序块，只重切尾块及追加文本。核对失败时走普通重切逻辑。并发冲突会触发重新读取和尝试，达到重试上限后报错。

Claude-Mem 的 `CLAUDE_MEM_SEMANTIC_INJECT_MAX_PER_SESSION` 默认是 `0`。正整数启用上限。工作进程扩大候选池时仍受全局上限约束，随后按 `memory_session_id` 限制条目，再应用单次请求数量。筛选后可能少于请求数量。实验性的语义注入本身默认关闭。

OpenViking 的 `search_as_item` 默认关闭，需要列表模式，且与读取正文、返回来源和事件时间衰减选项互斥。VikingDB 路径还要求相应的账号分区集合和账号过滤条件。上游测试代码断言本地索引在 Item 请求时返回 HTTP 501，普通搜索返回 HTTP 200。

AMB 先向 Hindsight bank 装载指定角色的历史，再让 Hermes 用 Hindsight 插件在模拟应用中完成任务。评测读取工具调用，部分检查需要模型裁判。入口仅接收 `hermes-hindsight`，执行失败、无输出或测试出错时会明确报错。当前提交提供评测入口，已有对照结果采用不同插件和环境。

## Star 变化

时间均为 UTC。相邻两批相隔 24.02 小时。7 日和 30 日基线所用批次分别相隔 6.98 日和 30.00 日，均在 ±6 小时容差内。表中时间为各仓库实际元数据观测时刻。

| 项目 | 前次观测 | 本次观测 | 本次 Stars | 相邻净变化 | 7 日基线及净变化 | 30 日基线及净变化 |
| --- | --- | --- | ---: | ---: | --- | --- |
| Hindsight | 12-02 15:58:51 | 12-03 16:00:01 | 64,614 | +85 | 11-26 16:33:48，+968 | 11-03 16:00:03，+6,224 |
| Claude-Mem | 12-02 15:58:38 | 12-03 15:59:48 | 121,531 | +202 | 11-26 16:33:36，+1,608 | 11-03 15:59:11，+10,027 |
| OpenViking | 12-02 15:59:10 | 12-03 16:00:21 | 43,178 | +36 | 11-26 16:34:07，+309 | 11-03 16:01:29，+1,732 |
| Agent Memory Benchmark | 12-02 15:59:13 | 12-03 16:00:24 | 173 | 0 | 11-26 16:34:11，+1 | 11-03 16:01:30，+10 |

## 新候选线索对比

| 线索 | 搜索描述所列方向 | 许可证（搜索元数据） | 待核实 |
| --- | --- | --- | --- |
| [MemoryMesh](https://github.com/rasagyavatsal/MemoryMesh) | 冲突感知的双时态长期记忆 | MIT | 时间字段、冲突处理和存储后端 |
| [memory-river](https://github.com/Xm-Yt/memory-river) | 按生命周期组织对话事件及拼装上下文 | MIT | 事件保留规则、上下文入口和运行依赖 |
| [episodes-cli](https://github.com/nodelogicau/episodes-cli) | Episodes 规范的命令行参考实现 | MIT | 规范版本、可用接口和持久化边界 |

本轮覆盖 24 个仓库的元数据、HEAD 和完整增量 Release。两条无 Star 门槛的查询各取首页，共 40 条结果。四项变化来自静态源码审读。候选仅按搜索描述初筛，本轮无新增收录。Star 数据反映 GitHub 关注度。上游代码和评测均未运行。

<details markdown="1"><summary>证据与时间</summary>

批次 `20261203T155733Z-local`，来源观测截至 2026-12-03T16:00:57.573Z。

- **Hindsight**。追加修复于 2026-12-03T14:40:03Z 合入，固定源码观测截至 2026-12-03T16:05:11.972Z，证据 `code_inspected`。[合入提交](https://github.com/hindsightai/hindsight/commit/d8d03e044ce172437dfa99079791947adc7781b4) · [入口检查](https://github.com/hindsightai/hindsight/blob/d8d03e044ce172437dfa99079791947adc7781b4/hindsight-api-slim/hindsight_api/engine/memory_engine.py#L24448-L24468) · [尾块重切](https://github.com/hindsightai/hindsight/blob/d8d03e044ce172437dfa99079791947adc7781b4/hindsight-api-slim/hindsight_api/engine/retain/orchestrator.py#L5088-L5135) · [回退](https://github.com/hindsightai/hindsight/blob/d8d03e044ce172437dfa99079791947adc7781b4/hindsight-api-slim/hindsight_api/engine/retain/orchestrator.py#L4196-L4242) · [并发处理](https://github.com/hindsightai/hindsight/blob/d8d03e044ce172437dfa99079791947adc7781b4/hindsight-api-slim/hindsight_api/engine/memory_engine.py#L8581-L8616)。
- **Claude-Mem**。会话上限于 2026-12-02T17:20:56Z 合入，固定源码观测于 2026-12-03，证据 `code_inspected`。[合入提交](https://github.com/thedotmack/claude-mem/commit/d03b63b9af95e171c05ea535cdd153aeb613829c) · [默认值](https://github.com/thedotmack/claude-mem/blob/d03b63b9af95e171c05ea535cdd153aeb613829c/src/shared/SettingsDefaultsManager.ts#L726-L731) · [注入路径](https://github.com/thedotmack/claude-mem/blob/d03b63b9af95e171c05ea535cdd153aeb613829c/src/services/worker/http/routes/SearchRoutes.ts#L656-L739)。
- **OpenViking**。Item Search 于 2026-12-03T12:53:01Z 合入，后端限制于同日 13:47:23Z 合入。固定源码观测截至 2026-12-03T16:05:12.935Z，证据 `code_inspected`。[功能提交](https://github.com/volcengine/OpenViking/commit/468f9282e58cd82be01f06036feef6c88dd42205) · [后端限制](https://github.com/volcengine/OpenViking/commit/ed367d762ddb2fed535f58291487a25cf6d68004) · [参数条件](https://github.com/volcengine/OpenViking/blob/ed367d762ddb2fed535f58291487a25cf6d68004/openviking/core/item_search.py#L8-L26) · [集合要求](https://github.com/volcengine/OpenViking/blob/ed367d762ddb2fed535f58291487a25cf6d68004/openviking/storage/vectordb/collection/vikingdb_item_collection.py#L88-L118) · [回归断言](https://github.com/volcengine/OpenViking/blob/ed367d762ddb2fed535f58291487a25cf6d68004/tests/server/test_api_item_search.py#L20-L42)。
- **Agent Memory Benchmark**。DolphinBench 接入于 2026-12-03T11:50:53Z 合入，固定源码观测截至 2026-12-03T16:04:29.274Z，证据 `code_inspected`。[合入提交](https://github.com/hindsightai/agent-memory-benchmark/commit/7ac44ddfbbcafffab39af736cc91b40be33dc17c) · [固定配置和说明](https://github.com/hindsightai/agent-memory-benchmark/blob/7ac44ddfbbcafffab39af736cc91b40be33dc17c/dolphinbench/README.md) · [运行入口](https://github.com/hindsightai/agent-memory-benchmark/blob/7ac44ddfbbcafffab39af736cc91b40be33dc17c/dolphinbench/harness/run.py#L83-L105) · [错误判定](https://github.com/hindsightai/agent-memory-benchmark/blob/7ac44ddfbbcafffab39af736cc91b40be33dc17c/src/memory_bench/modes/dolphinbench.py#L37-L60)。
- 两条发现查询各有下一页。五个变动 HEAD 取得 compare，OpenViking 和 Letta Code 的文件清单达到 300 条。Letta Code 新采集到六个 Release，版本机制待审读。

</details>
