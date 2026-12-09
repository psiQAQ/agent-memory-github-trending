# Agent Memory 简报｜2026-12-10

Memorax Code v0.1.27 新增 Pi 适配。显式启用后，符合条件的已保存会话可以自动写回记忆。
Hindsight 修正了事实提取提示中的文档分块序号。Letta Code 更新了 Dream 的轨迹读取提示，v0.34.98 尚未包含该变更。
准备在 Pi 中启用写回的用户，先用一个保存到磁盘的测试会话核对写回和跳过条件。

## 已确认合并/发布的变更

| 项目 | 变化 | 状态 | 影响与行动 |
| --- | --- | --- | --- |
| [Memorax Code](https://github.com/memorax-ai/memorax-code/releases/tag/v0.1.27) | Pi 适配接入会话记忆写回 | 已发布 v0.1.27 | 启用适配后，先检查一次保存会话的写回结果。 |
| [Hindsight](https://github.com/hindsightai/hindsight/commit/cda8717eafedc6d15b21d83df00055515466399a) | 事实提取提示标注分块在原文档中的位置 | 已合并，发行待核实 | 检查长文档追加或分批处理时的抽取提示。 |
| [Letta Code](https://github.com/letta-ai/letta-code/commit/9a60a23ff847e703650e3b2ac29f73e173200f88) | Dream 提示引导自动识别轨迹格式并紧凑读取 | 已合并，v0.34.98 未包含 | 依赖这一提示的用户可先核对所用版本和 Python 环境。 |

Pi 扩展先核对本机已启用的适配状态与对应版本，npm 包要求 Node.js 20 或更新版本。自动写回要求已保存的会话、唯一匹配的交互或 RPC 输入以及完成的助手输出。临时会话、切换分支和中断的轮次会跳过或以中断状态结束。后端接受排队后，仍需检查最终写回结果。

Hindsight 的实时和批量 LLM 提取都在提示中使用分块位置。普通分块按各自文档标为 i/n，追加沿用文档中的既有位置。超大文档分片处理时继续编号，文档总块数未计算时只显示当前块位置。

Letta Code 的 dream 命令将传入目录解析为绝对路径，再把它带入新 Agent 的 headless 提示。trajectory Python 包可用时，模板引导 Agent 自动识别轨迹格式并使用紧凑渲染。包不可用时，模板仍要求先建立文件索引再检查内容。版本依据是 v0.34.98 的 tag 和提交父链。

## Star 变化

以下时刻均为 UTC。相邻净变化按实际观测区间计算。7 日与 30 日取目标时刻前后 6 小时内最近的真实观测。

| 项目 | 前次观测 | 本次观测 | 本次 Stars | 实际相邻区间及净变化 | 7 日基线及净变化 | 30 日基线及净变化 |
| --- | --- | --- | ---: | --- | --- | --- |
| Memorax Code | 12-08 16:05:43 | 12-09 16:00:30 | 2,298 | 23.91 小时，+4 | 12-02 15:59:32，168.02 小时，-6 | —（缺合格基线） |
| Hindsight | 12-08 16:05:02 | 12-09 15:59:49 | 67,729 | 23.91 小时，+962 | 12-02 15:58:51，168.02 小时，+3,200 | 11-09 16:01:55，719.96 小时，+7,670 |
| Letta Code | 12-08 16:04:59 | 12-09 15:59:46 | 3,992 | 23.91 小时，+13 | 12-02 15:58:47，168.02 小时，+40 | 11-09 16:01:51，719.97 小时，+186 |

## 新候选线索对比

| 线索 | 搜索描述所列方向 | 许可证（搜索元数据） | 待核实 |
| --- | --- | --- | --- |
| [yb-zhai/agent-memory](https://github.com/yb-zhai/agent-memory) | 本地记忆，描述列四路召回和 MCP | MIT | 召回实现及四路合并规则 |
| [Aeron/memlite-mcp](https://github.com/Aeron/memlite-mcp) | 本地 MCP 与 CLI，描述列持久化和搜索 | Zlib | 存储载体、索引策略和并发写入 |
| [pmok29/agent-memory](https://github.com/pmok29/agent-memory) | 带主张级引文的持久记忆，描述称使用 LongMemEval-S | MIT | 数据版本、引文对应关系和对照条件 |
| [Unbo2nded/harness-kit](https://github.com/Unbo2nded/harness-kit) | 面向压缩后恢复的持久记忆，含 kit 格式与宿主适配 | MIT | 各宿主压缩后如何发现并加载前序记录 |
| [himanshu748/memory-pr](https://github.com/himanshu748/memory-pr) | 通过 Git PR 维护 Markdown 记忆图，描述列合入前检查 | MIT | 图事实检查和冲突处理 |
| [incordai/Inmem](https://github.com/incordai/Inmem) | 本地记忆与渐进召回，描述列守卫和审计 | 未核实 | 公开实现、许可证和审计事件范围 |

元数据、HEAD 和完整增量 Release 各覆盖 24 个仓库。两条无 Star 门槛的查询分别返回 19 条和 20 条，新项目查询只读取第一页。六条线索按搜索元数据初筛，登记池保持 50 项。技术结论来自三项固定源码审读，运行效果尚未独立复现。

<details markdown="1"><summary>证据与时间</summary>

- 批次 `20261209T155846Z-local`，快照观测截止 2026-12-09T16:00:41.832Z。 [本轮快照](../data/snapshots/2026/12/20261209T155846Z-local.json)
- Memorax Code · code_inspected · 发布 2026-12-09T06:42:46Z，补充证据观测 2026-12-09T16:01:46.553Z 至 2026-12-09T16:03:37.872Z。 [发行](https://github.com/memorax-ai/memorax-code/releases/tag/v0.1.27) · [npm 入口与 Node 要求](https://github.com/memorax-ai/memorax-code/blob/f706b56b7c762152c70da22286d7be25d0adca72/packages/npm/memorax-code/package.json#L41) · [启停判定](https://github.com/memorax-ai/memorax-code/blob/f706b56b7c762152c70da22286d7be25d0adca72/packages/ts/memorax-code-pi-adapter/src/runtime-observation.mjs#L7) · [会话入口](https://github.com/memorax-ai/memorax-code/blob/f706b56b7c762152c70da22286d7be25d0adca72/packages/ts/memorax-code-pi-adapter/src/extension.mjs#L96) · [写回判定](https://github.com/memorax-ai/memorax-code/blob/f706b56b7c762152c70da22286d7be25d0adca72/packages/ts/memorax-code-pi-adapter/src/extension.mjs#L167) · [后端](https://github.com/memorax-ai/memorax-code/blob/f706b56b7c762152c70da22286d7be25d0adca72/packages/ts/memorax-code-backend/src/clients/pi/memory-hook-runtime.ts#L128)
- Hindsight · code_inspected · 合入 2026-12-09T11:13:37Z，补充证据观测 2026-12-09T16:01:42.018Z 至 2026-12-09T16:01:45.733Z。 [合入提交](https://github.com/hindsightai/hindsight/commit/cda8717eafedc6d15b21d83df00055515466399a) · [流式编号](https://github.com/hindsightai/hindsight/blob/cda8717eafedc6d15b21d83df00055515466399a/hindsight-api-slim/hindsight_api/engine/retain/orchestrator.py#L3046) · [追加编号](https://github.com/hindsightai/hindsight/blob/cda8717eafedc6d15b21d83df00055515466399a/hindsight-api-slim/hindsight_api/engine/retain/orchestrator.py#L5206) · [提示格式](https://github.com/hindsightai/hindsight/blob/cda8717eafedc6d15b21d83df00055515466399a/hindsight-api-slim/hindsight_api/engine/retain/fact_extraction.py#L2061) · [批量请求](https://github.com/hindsightai/hindsight/blob/cda8717eafedc6d15b21d83df00055515466399a/hindsight-api-slim/hindsight_api/engine/retain/fact_extraction.py#L3317) · [回归用例](https://github.com/hindsightai/hindsight/blob/cda8717eafedc6d15b21d83df00055515466399a/hindsight-api-slim/tests/test_chunk_position_label.py)
- Letta Code · code_inspected · 合入 2026-12-08T19:21:01Z，补充证据观测 2026-12-09T16:01:40.245Z 至 2026-12-09T16:03:37.077Z。 [合入提交](https://github.com/letta-ai/letta-code/commit/9a60a23ff847e703650e3b2ac29f73e173200f88) · [命令入口](https://github.com/letta-ai/letta-code/blob/9a60a23ff847e703650e3b2ac29f73e173200f88/src/cli/subcommands/dream.ts#L29) · [提示模板](https://github.com/letta-ai/letta-code/blob/9a60a23ff847e703650e3b2ac29f73e173200f88/src/cli/subcommands/dream/dream-prompt.md) · [v0.34.98 的实际提交](https://github.com/letta-ai/letta-code/commit/17026e2fb2f4b04127477230577a0d5ad11e155d) · [版本对比](https://github.com/letta-ai/letta-code/compare/17026e2fb2f4b04127477230577a0d5ad11e155d...9a60a23ff847e703650e3b2ac29f73e173200f88)

</details>
