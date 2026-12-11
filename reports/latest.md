# Agent Memory 简报｜2026-12-12

Claude-Mem v17.3.5 的手动记忆在启用脱敏后先清理内容，再写入并同步。
Hindsight v1.3.2 调整了 Reflect 多轮工具调用中的 JSON Schema 位置。腾讯团队 Wiki 已合入逐页校验与导入结果。
通过 Claude-Mem 保存后还会同步的笔记时，先确认脱敏开关已启用，并避免把敏感内容放进项目名。

## 已确认合并/发布的变更

| 项目 | 变化 | 状态 | 影响与行动 |
| --- | --- | --- | --- |
| [Claude-Mem](https://github.com/thedotmack/claude-mem/releases/tag/v17.3.5) | 手动记忆在写入与同步前脱敏 | 已发布 v17.3.5 | 依赖手动笔记同步时，检查脱敏开关和项目名。 |
| [Hindsight](https://github.com/hindsightai/hindsight/releases/tag/v1.3.2) | 将每轮变化的 JSON Schema 放到工具轮末尾 | 已发布 v1.3.2 | 使用提示词 Schema 的部署可以按实际提供商核对 Reflect 缓存命中。 |
| [TencentDB Agent Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory/commit/8dd01fedd2741b75503a1c0b8acd3beb69e97a50) | 外部 Wiki 导入校验所选页面并回报结果 | 已合并，未观察到对应 Release | 导入后查看每页失败和跳批警告，定位需要补导的页面。 |

`save_memory` 使用 `CLAUDE_MEM_REDACT_ENABLED`，默认关闭。开启时，在本地写入和同步通知之前按规则清理正文、标题及内容型元数据。项目名与用于路由或去重的字符串标识原样传递。新笔记的正文超过 1,048,576 字符时拒绝保存，已存在的重放记录仍可返回原 ID。设置文件损坏但此前已开启时，配置读取沿用上次有效设置或内置规则，显式环境变量关闭仍优先。

Reflect 多轮工具调用在使用提示词传入 JSON Schema 的提供商上，将每轮变化的 Schema 追加到末尾的文本用户消息，保留前面的共享提示词。缺少工具轮上下文或末条消息不符合条件时，仍沿用系统提示词分支。LiteLLM 的提示词 Schema 模式默认关闭，其 Claude 前缀缓存能力则默认按模型名识别，可由 `HINDSIGHT_API_LLM_LITELLM_PROMPT_CACHE` 覆盖。实际缓存命中取决于提供商与输入，尚未测量。

外部来源导入先读取当前目录，再按所选页面 ID 筛选，对不存在的 ID 和目录分别返回失败项。省略页面列表时仍导入所有非目录页面，空列表导入零页。批量拉取失败后可逐页尝试，目标 Wiki 正在处理时跳过相应写入批次并给出警告。面板接收导入条数、失败项与警告。

## Star 变化

时间使用 UTC。各项目使用独立的实测时刻，7 日与 30 日基线选取距目标时刻最近且偏差不超过 6 小时的有效观测。

| 项目 | 前次观测 | 本次观测 | 当前 Stars | 实际相邻间隔及净变化 | 7 日基线及净变化 | 30 日基线及净变化 |
| --- | --- | --- | ---: | --- | --- | --- |
| Claude-Mem | 12-10 16:06:47 | 12-11 16:04:42 | 122,582 | 23.97 小时，+111 | 12-04 17:20:16，166.74 小时，+849 | 11-11 16:05:06，719.99 小时，+6,480 |
| Hindsight | 12-10 16:06:59 | 12-11 16:04:54 | 70,519 | 23.97 小时，+1,122 | 12-04 17:20:27，166.74 小时，+5,549 | 缺合格基线 |
| TencentDB Agent Memory | 12-10 16:07:03 | 12-11 16:04:57 | 31,456 | 23.97 小时，+15 | 12-04 17:20:31，166.74 小时，+113 | 缺合格基线 |

## 新候选线索对比

| 线索 | 仓库描述中的记忆载体与接入 | 许可证元数据 | 待核实 |
| --- | --- | --- | --- |
| [chris-yexing/dsh-aide-memoire](https://github.com/chris-yexing/dsh-aide-memoire) | DeepSeek Harness 本地标签记忆，支持 Git 同步 | MIT | 写入格式和多端冲突处理 |
| [markus7h/ai-rem](https://github.com/markus7h/ai-rem) | 通过 MCP 共享知识图谱，保存偏好和项目上下文 | MIT | 存储后端、团队隔离与更新规则 |
| [ClickHouse/loom](https://github.com/ClickHouse/loom) | 基于 ClickHouse 的共享记忆与代码索引，关联文件和符号 | Apache-2.0 | 插件触发条件、部署依赖与重索引行为 |
| [nodelogicau/episodes-cli](https://github.com/nodelogicau/episodes-cli) | Episodes 规范的情景记忆参考实现 | MIT | 规范版本、数据结构与回读测试 |
| [KRONVEX/synapse-graph](https://github.com/KRONVEX/synapse-graph) | SQLite WAL、FTS5 与 MCP 的代码及情景知识图谱 | MIT | 记忆写入、更新和关系维护路径 |

元数据、HEAD 和完整增量 Release 均覆盖 24 个仓库。两条无 Star 门槛的查询各取一页，各返回 20 条。五条候选只核对仓库元数据，登记池维持 50 项。三项技术变更来自固定版本的源码审读，运行效果仍待实测。

<details markdown="1"><summary>证据与时间</summary>

- 批次 `20261211T160331Z-local`，采集观测截止 2026-12-11T16:05:44.026Z。[原始快照](../data/snapshots/2026/12/20261211T160331Z-local.json)
- Claude-Mem · code_inspected · 发行于 2026-12-11T00:43:21Z，相关证据观测于 2026-12-11T16:08:07.415Z 至 16:09:09.935Z。[发行记录](https://github.com/thedotmack/claude-mem/releases/tag/v17.3.5) · [保存与同步](https://github.com/thedotmack/claude-mem/blob/aaf94e1535175a74003f723f398a9cfa79d868dc/src/services/memory/save-memory.ts#L28) · [配置回退](https://github.com/thedotmack/claude-mem/blob/aaf94e1535175a74003f723f398a9cfa79d868dc/src/utils/redaction.ts#L489) · [tag 指向](https://api.github.com/repos/thedotmack/claude-mem/git/tags/8e2f992ac7f8c60cbc56460b2ddcb89dda39de0b)
- Hindsight · code_inspected · 发行于 2026-12-10T17:25:53Z，相关证据观测于 2026-12-11T16:08:01.224Z 至 16:09:08.051Z。[发行记录](https://github.com/hindsightai/hindsight/releases/tag/v1.3.2) · [轮内 Schema 条件](https://github.com/hindsightai/hindsight/blob/a37f1f3bc7541195ffbb1492b34d957198475698/hindsight-api-slim/hindsight_api/engine/providers/tools_via_schema.py#L332) · [OpenAI 兼容分支](https://github.com/hindsightai/hindsight/blob/a37f1f3bc7541195ffbb1492b34d957198475698/hindsight-api-slim/hindsight_api/engine/providers/openai_compatible_llm.py#L1444) · [LiteLLM 分支](https://github.com/hindsightai/hindsight/blob/a37f1f3bc7541195ffbb1492b34d957198475698/hindsight-api-slim/hindsight_api/engine/providers/litellm_llm.py#L319) · [tag 指向](https://api.github.com/repos/hindsightai/hindsight/git/tags/b059843e13eb3fc4af5352d2bb03c2d1399e0bf2)
- TencentDB Agent Memory · code_inspected · 合并提交时间 2026-12-11T09:18:31Z，相关文件观测于 2026-12-11T16:08:10.100Z 至 16:08:13.058Z。[合并提交](https://github.com/TencentCloud/TencentDB-Agent-Memory/commit/8dd01fedd2741b75503a1c0b8acd3beb69e97a50) · [导入路由](https://github.com/TencentCloud/TencentDB-Agent-Memory/blob/8dd01fedd2741b75503a1c0b8acd3beb69e97a50/MemoryKnowledge/src/wiki-source/routes.ts#L135) · [筛选与写入](https://github.com/TencentCloud/TencentDB-Agent-Memory/blob/8dd01fedd2741b75503a1c0b8acd3beb69e97a50/MemoryKnowledge/src/wiki-source/import-runner.ts#L97) · [面板结果](https://github.com/TencentCloud/TencentDB-Agent-Memory/blob/8dd01fedd2741b75503a1c0b8acd3beb69e97a50/MemoryPanel/web/src/pages/WikiPage/hooks/useWikiSources.ts#L155)

</details>
