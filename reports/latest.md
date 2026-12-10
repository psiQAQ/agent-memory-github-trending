# Agent Memory 简报｜2026-12-11

Memorax Code v0.1.28 在提醒中提供 Procedure Memory 主题目录，匹配任务时再读取对应文件。
Letta Code 已合入 Dream 自定义提示文件。Neo4j Agent Memory 已合入针对 Windows 本地嵌入冷启动的修复。
依赖 Dream 自定义提示的用户先核对安装版本，v0.34.98 尚未包含该选项。

## 已确认合并/发布的变更

| 项目 | 变化 | 状态 | 影响与行动 |
| --- | --- | --- | --- |
| [Memorax Code](https://github.com/memorax-ai/memorax-code/releases/tag/v0.1.28) | Procedure Memory 提醒改为主题目录 | 已发布 v0.1.28 | 为常用主题文件补齐标题和适用场景，便于按需匹配。 |
| [Letta Code](https://github.com/letta-ai/letta-code/commit/dd46a3c5e3e7b650e9063e66cca5675647fa4fb5) | Dream 接受自定义提示文件 | 已合并，v0.34.98 未包含 | 选择包含该提交的版本后，再使用新的提示入口。 |
| [Neo4j Agent Memory](https://github.com/neo4j-labs/agent-memory/commit/ee64edf82050d41af41ee1c0e0b491df37c4112b) | MCP CLI 在事件循环前预载本地嵌入依赖 | 已合并，发行待核实 | 在 Windows 使用本地嵌入时，先核对 MCP 启动方式与包含修复的版本。 |

支持原生提醒的会话按配置间隔收到目录索引，默认从首轮起每 5 轮触发一次。主题行取文件名、标题和适用场景，缺少场景时可取正文首行。构建器扫描全局记忆目录下的直接 Markdown 文件，最多检查 100 个文件，索引限 6,000 字符。目录缺失时不生成索引，跳过无法读取、符号链接或超过 64 KiB 的主题。发行注释 tag 指向已检查的提交。

`--prompt-file` 从指定路径读取 UTF-8 文件。默认提示和含 corpus 占位符的自定义提示都需要轨迹目录。入口将提供的目录解析为绝对路径再展开占位符，文件不可读或为空时退出。已检查的 v0.34.98 入口仍要求轨迹目录并使用内置模板。

MCP CLI 将显式指定的嵌入配置解析为 SentenceTransformersProvider 时，在启动事件循环前预载原生依赖。未安装该可选依赖时，预载跳过。后续模型加载和编码仍由执行器完成。直接在自己的异步服务中使用嵌入器时，源码指引在同步启动阶段调用预载函数。Windows 冷启动行为尚无本仓库独立复现。

## Star 变化

时刻使用 UTC。相邻净变化使用实际观测间隔。7 日和 30 日都选择目标时刻前后 6 小时内最近的一次观测。

| 项目 | 前次观测 | 本次观测 | 本次 Stars | 实际相邻区间及净变化 | 7 日基线及净变化 | 30 日基线及净变化 |
| --- | --- | --- | ---: | --- | --- | --- |
| Memorax Code | 12-09 16:00:30 | 12-10 16:07:38 | 2,306 | 24.12 小时，+8 | 12-03 16:00:44，168.12 小时，+4 | 缺合格基线 |
| Letta Code | 12-09 15:59:46 | 12-10 16:06:56 | 3,996 | 24.12 小时，+4 | 12-03 15:59:57，168.12 小时，+36 | 11-10 16:08:03，719.98 小时，+183 |
| Neo4j Agent Memory | 12-09 16:00:05 | 12-10 16:07:14 | 624 | 24.12 小时，+0 | 12-03 16:00:17，168.12 小时，+6 | 11-10 16:08:41，719.98 小时，+19 |

## 新候选线索对比

| 线索 | 搜索描述所列方向 | 许可证（搜索元数据） | 待核实 |
| --- | --- | --- | --- |
| [GreenTeodoro839/TypechoMem](https://github.com/GreenTeodoro839/TypechoMem) | Typecho 上的记忆服务，描述列 MCP 和 REST | 未核实 | 修订存储、重复处理和并发写入 |
| [raitoxlol/teresis](https://github.com/raitoxlol/teresis) | 多个 Agent 宿主共用本地 SQLite | Apache-2.0 | 各宿主接入方式与写入路径 |
| [taberfin/memoryvault-lite](https://github.com/taberfin/memoryvault-lite) | Claude Code 的 Obsidian Markdown 记忆 | MIT | SessionStart 钩子的检索和加载规则 |
| [JinShuXuan/dsh-memory](https://github.com/JinShuXuan/dsh-memory) | DeepSeek Harness 本地记忆，描述列 FTS5 与嵌入 | MIT | 索引模型与全文检索回退条件 |
| [withabdul/eling](https://github.com/withabdul/eling) | Rust 本地记忆引擎，描述列多种编辑器与 MCP | Apache-2.0 | 存储格式、召回实现与宿主兼容范围 |
| [faisalakbawi/agent-memory](https://github.com/faisalakbawi/agent-memory) | 带混合检索、维护及情景评测的长期记忆 | MIT | 可执行的评测材料、方案与对照条件 |

元数据、HEAD 和完整增量 Release 各覆盖 24 个仓库。两条无 Star 门槛的查询各读取第一页、各返回 20 条。六条线索经过搜索元数据初筛，登记池为 50 项。三项技术结论来自固定源码审读，运行效果尚未独立复现。

<details markdown="1"><summary>证据与时间</summary>

- 批次 `20261210T160600Z-local`，快照观测截至 2026-12-10T16:07:49.098Z。[本轮快照](../data/snapshots/2026/12/20261210T160600Z-local.json)
- Memorax Code · code_inspected · 发布 2026-12-10T02:45:00Z，补充证据观测 2026-12-10T16:19:39.070Z 至 2026-12-10T16:20:48.477Z。 [主要来源](https://github.com/memorax-ai/memorax-code/releases/tag/v0.1.28) · [目录构建](https://github.com/memorax-ai/memorax-code/blob/24fd5769a2cbb8602d82b07bfadfdc3ecfd8addc/packages/ts/memorax-code-adapter-common/src/personal-memory/procedure-memory-context.mjs#L13) · [提醒配置](https://github.com/memorax-ai/memorax-code/blob/24fd5769a2cbb8602d82b07bfadfdc3ecfd8addc/docs/configuration.md#L1359) · [v0.1.28 注释 tag](https://api.github.com/repos/memorax-ai/memorax-code/git/tags/d092bd768338f758e96ddb61ccea54c8c0fa906a)
- Letta Code · code_inspected · 合入 2026-12-09T22:30:17Z，补充证据观测 2026-12-10T16:19:36.537Z 至 2026-12-10T16:20:46.772Z。 [主要来源](https://github.com/letta-ai/letta-code/commit/dd46a3c5e3e7b650e9063e66cca5675647fa4fb5) · [参数解析](https://github.com/letta-ai/letta-code/blob/dd46a3c5e3e7b650e9063e66cca5675647fa4fb5/src/cli/subcommands/dream-args.ts#L35) · [Dream 入口](https://github.com/letta-ai/letta-code/blob/dd46a3c5e3e7b650e9063e66cca5675647fa4fb5/src/cli/subcommands/dream.ts#L37) · [v0.34.98 入口](https://github.com/letta-ai/letta-code/blob/17026e2fb2f4b04127477230577a0d5ad11e155d/src/cli/subcommands/dream.ts#L33)
- Neo4j Agent Memory · code_inspected · 合入 2026-12-10T00:11:11Z，补充证据观测 2026-12-10T16:19:34.608Z 至 2026-12-10T16:20:45.975Z。 [主要来源](https://github.com/neo4j-labs/agent-memory/commit/ee64edf82050d41af41ee1c0e0b491df37c4112b) · [MCP CLI 启动与分支](https://github.com/neo4j-labs/agent-memory/blob/ee64edf82050d41af41ee1c0e0b491df37c4112b/src/neo4j_agent_memory/cli/main.py#L1029) · [预载与依赖探测](https://github.com/neo4j-labs/agent-memory/blob/ee64edf82050d41af41ee1c0e0b491df37c4112b/src/neo4j_agent_memory/embeddings/sentence_transformers.py#L24) · [异步嵌入入口](https://github.com/neo4j-labs/agent-memory/blob/ee64edf82050d41af41ee1c0e0b491df37c4112b/src/neo4j_agent_memory/embeddings/sentence_transformers.py#L121)

</details>
