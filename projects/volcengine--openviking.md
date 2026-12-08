# volcengine/OpenViking

以 `viking://` 虚拟文件系统组织资源、用户记忆与技能，在会话提交后抽取和演化长期记忆。

## 机制

上游将 `resources`、`memories`、`skills` 等统一到虚拟文件系统；L0/L1/L2 分层用于先读摘要再按需加载细节。Session commit 后可进行记忆抽取和演化。

## Coding Agent / 部署

上游明确维护 Claude Code、Codex、Cursor、OpenClaw、Hermes、OpenCode、Pi 等集成，并提供 Python 包、服务端、CLI、SDK 与本地/云模型配置路线。这里未验证完整离线运行。

## 登记信息

| 字段 | 登记记录 |
| --- | --- |
| 状态 | tracked / engineering |
| 分类 | context_database / coding_agent / memory_management |
| 首次发现（UTC） | 2026-09-16T06:31:26Z |
| 记录的 HEAD | `54d4c0fac91fae976325ebed618d7278ff9b5c77` |
| HEAD 观察（UTC） | 2026-10-28T03:36:54.304Z |
| 许可证 | GitHub API 识别为 AGPL-3.0；未作法律审查 |
| 证据等级 | 固定版本 Experience Memory 实现为 code_inspected；最近 Release 为 upstream_statement；未运行上游代码 |

## 已检查的实现证据

- [`ov-experience-memory`](https://github.com/volcengine/OpenViking/blob/4bccb1294c013e1485c72377afcbba5ffc435cc7/agent-plugins/skills/ov-experience-memory/SKILL.md)：新增面向可执行任务的 Experience Memory skill。它要求在 coding、文件/数据修改、配置、部署、工作流执行或失败恢复前按需搜索当前用户的 Experience root，再读取少量高相关经验；经验只作为 advisory guidance，当前用户请求、当前环境和真实工具结果仍具有更高优先级。
- 该 skill 对 Codex、Claude Code、OpenCode、OpenClaw 等运行时映射不同 search/read 工具名，并限制一次初始检索和至多一次基于新失败证据的补充检索，避免无限扩张记忆搜索。
- 对应固定版本与其前次记录相比共有 25 个新增提交；diff 还包含 skill package retrieval、memory template、semantic queue/DAG、Hermes plugin 与可靠性测试等工程变化。

## Release 水位

此前已记录的 SDK Release 为 [`python-sdk@0.1.12`](https://github.com/volcengine/OpenViking/releases/tag/python-sdk@0.1.12)，发布时间 2026-09-18T10:17:32Z。该 SDK Release 未提供单独的机制结论；Experience Memory 的实现证据绑定到上面的固定版本。

## 证据边界

[已检查实现版本](https://github.com/volcengine/OpenViking/tree/4bccb1294c013e1485c72377afcbba5ffc435cc7)。未执行上游代码，也未复现任何 benchmark 数值。

## 最近核实的发布

v0.5.0 发布 Gateway Beta，通过模型协议代理检索并注入记忆，保存对话以供后续抽取；Working Memory 默认关闭，仍保留原始消息归档与长期记忆抽取。宿主插件需要单独升级，显式开启旧策略的部署也需核对升级后的实际配置。

Gateway、服务端与宿主插件是不同部署环节；本仓库未安装或运行。该版本的 Working Memory 默认值及兼容性说明来自正式 Release。

[v0.5.0 官方 Release](https://github.com/volcengine/OpenViking/releases/tag/v0.5.0)；发布（UTC）：2026-10-09T15:46:55Z；观察（UTC）：2026-10-15T04:56:27Z；此段证据等级：`upstream_statement`。

## 最近检查的实现与发布状态

新增 Redis expiry 调度与会话适配器，按到期时间处理空闲 session，并复用既有提交路径；默认仍为 legacy backend。该能力已合并、尚未发布，未验证多进程故障恢复、吞吐或 Windows 运行。

状态：`merged_unreleased`。[PR #6046](https://github.com/volcengine/OpenViking/pull/6046)，合并 commit `89fbcb96822c6aaab2828395b9f65e91846de001`；事件（UTC）2026-10-15T03:42:40Z，观察（UTC）2026-10-15T08:50:08Z。证据等级：`code_inspected`；未运行上游。

[实现 1](https://github.com/volcengine/OpenViking/blob/ec56b9443750c2f11418d0301aa8343daeb999d3/openviking/service/session_expiry.py) · [实现 2](https://github.com/volcengine/OpenViking/blob/ec56b9443750c2f11418d0301aa8343daeb999d3/openviking/scheduling/expiry/config.py)

StoreEngineProxy 的 write/delete/clear/两个 batch 入口开始检查原生返回状态，非零状态抛出 RuntimeError；这防止底层未持久化时上层仍返回成功 ID。该修复已合并、尚未发布；PR 中的测试和真实 I/O 复现属于上游声明，本仓库没有重复运行。

状态：`merged_unreleased`。[PR #5803](https://github.com/volcengine/OpenViking/pull/5803)，合并 commit `f75b6141dc477d7f35049fb1782c937bfc29a60c`；事件（UTC）2026-10-15T08:12:47Z，观察（UTC）2026-10-15T08:50:08Z。证据等级：`code_inspected`；未运行上游。

[实现 1](https://github.com/volcengine/OpenViking/blob/ec56b9443750c2f11418d0301aa8343daeb999d3/openviking/storage/vectordb/store/local_store.py)

Release 增量已覆盖到上次成功采集位置；这不代表全部历史发布已收集，也不代表已独立验证上游测试。

## 2026-10-20 升级警告：v0.5.1

- 正式 Release 包含集成 Gateway、隐私字段引用与显式解引用、多图检索、Session 后台任务修复、可选分布式/多写存储等。
- **兼容性要求：** `write(mode="create")` 不再保护已有正文，而是 replace 兼容别名；移除独立 Session extract 和服务端/SDK 等待专用 timeout；Gateway 路径、管理密钥与加密迁移存在破坏性变化，多写存储 V2 不保证旧版本直接回滚。升级前需备份存储并检查调用方防覆盖假设。
- 来源：[v0.5.1 Release](https://github.com/volcengine/OpenViking/releases/tag/v0.5.1)，2026-10-19T13:37:45Z；[迁移说明](https://github.com/volcengine/OpenViking/blob/v0.5.1/docs/zh/guides/22-gateway-operations.md)。状态：`released`；证据等级 `upstream_statement`，未独立运行数据迁移验证。
## 2026-10-24 新 Release：v0.5.2

- v0.5.2（2026-10-23T12:43:54Z）发布：Session 隐私树、记忆抽取重试、增量 compile 与 durable content write task；迁移要求涉及 LangChain 独立包、Working Memory 默认关闭、Watch 重导入语义、Pi 插件 MCP 工具名与凭据、external peer ID。升级前备份且核对调用方兼容性，未独立运行迁移测试。
- 证据：[官方 Release](https://github.com/volcengine/OpenViking/releases/tag/v0.5.2)；事件时间按 Release UTC，观测时间 2026-10-23T18:50:30.961Z；等级 `upstream_statement`，未独立复现。
- 本轮默认分支 HEAD：`4ab22a4923452362b60aef2826c2083ce36168d2`（2026-10-23T18:50:30.961Z）；仅为最新采样，不表示全部 HEAD 变更已逐项审查。

## 2026-10-27：Python SDK 0.1.17 发布与主分支依赖下限

python-sdk@0.1.17 已发布但无 Release 正文；主分支 pyproject.toml 把 openviking-sdk 下限0.1.15改为0.1.17，锁文件同步。相关 commit 将其描述为 Compile API 兼容要求；不能据此宣称服务端已发布新版本，观测服务端 Release 仍为 v0.5.2。

状态：`sdk_released_server_dependency_merged`；证据等级 `code_inspected`。这是选定实现和一手发布材料的检查，未运行上游或独立验证效果。

<details markdown="1">
<summary>本次证据与时间</summary>

- [一手来源](https://github.com/volcengine/OpenViking/commit/009c483f20806d63979cec0f3a7fb1304fd600df)；来源版本 `009c483f20806d63979cec0f3a7fb1304fd600df`。
- 事件 UTC 2026-10-26T03:40:46Z；观察 UTC 2026-10-26T16:15:43.546Z。
- 已读范围：`pyproject.toml`、`uv.lock`、`python-sdk@0.1.17 release metadata`。
- 记录的默认分支 HEAD：`5c066d97094d713238c483c10691d7b4e1cfbf6e`，采样 UTC 2026-10-26T16:13:48.989Z；不是实时最新版本，也不表示其他提交已经逐项审查。

</details>

## 2026-10-28：v0.5.2.1 暂停新敏感值自动识别

为减少误报造成的内容替换与无效隐私记录，新敏感值的规则探测及敏感字段捕获在代码中禁用，没有运行时开关；已登记值的替换与历史引用还原保留。未登记的新敏感内容可能原样持久化，升级者需核对已有登记范围；本次不清理旧记录。Release 同时列入 SDK 最低依赖0.1.17。

状态：`released`；选定实现为 `code_inspected`，发布声明为 `upstream_statement`；未运行上游或独立验证效果。

<details markdown="1">
<summary>本次证据与时间</summary>

- [一手来源](https://github.com/volcengine/OpenViking/releases/tag/v0.5.2.1)；[相关 PR](https://github.com/volcengine/OpenViking/pull/6680)；来源版本 `3f85145b71a8e011df4deba1eced057b0409f147`。
- 事件 UTC 2026-10-27T13:44:25Z；观察 UTC 2026-10-28T03:44:33.759Z。
- 已读范围：[openviking/privacy/session_extractor.py](https://github.com/volcengine/OpenViking/blob/3f85145b71a8e011df4deba1eced057b0409f147/openviking/privacy/session_extractor.py)；[docs/zh/concepts/13-privacy.md](https://github.com/volcengine/OpenViking/blob/3f85145b71a8e011df4deba1eced057b0409f147/docs/zh/concepts/13-privacy.md)。
- 默认分支记录为 `54d4c0fac91fae976325ebed618d7278ff9b5c77`，采样 UTC 2026-10-28T03:36:54.304Z；其余差异未全部审查，历史记录保留。

</details>

## 2026-11-07：重点变更核对

LangGraph Store 以单个 URI 段编码含分隔符的 key；index=[] 保留 JSON 值并移除语义索引投影；写入与列举只忽略对应的明确缺失/已存在情形，其他后端错误向上抛出。归档文本搜索同时保留 Unicode 查询词约束。 受影响者是该 LangChain/LangGraph 集成包的使用者。可评估集成包 0.2.0，核对路径型 key 的往返读写、index=[] 的语义检索行为，并让上层区分“空结果”和权限/可用性错误。

这是 langchain-openviking 集成包发布，不是 OpenViking 主包新版本。Unicode 修正没有增加规范化或更宽的大小写等价，原有短 ASCII 词过滤仍保留；上述错误传播结论限于已审的 Store 路径。

[PR](https://github.com/volcengine/OpenViking/pull/7038) 合并 UTC 2026-11-06T10:05:35Z；[正式版本 langchain-openviking@0.2.0](https://github.com/volcengine/OpenViking/releases/tag/langchain-openviking%400.2.0) 发布 UTC 2026-11-06T11:06:58Z；实际 tag commit `b8e88959f3ab437b4d08514eceaa7221cca470dc` 已确认包含该合并。审读观察 UTC 2026-11-06T16:39:37.116Z；证据等级 code_inspected，未独立复现。实际轻量 tag 指向 b8e8895；分别从 PR7038、PR7040 合并 commit 到该 tag 的 compare 均确认包含关系。

阅读范围：[integrations/frameworks/langchain/src/langchain_openviking/store.py](https://github.com/volcengine/OpenViking/blob/b8e88959f3ab437b4d08514eceaa7221cca470dc/integrations/frameworks/langchain/src/langchain_openviking/store.py)、[integrations/frameworks/langchain/src/langchain_openviking/tools.py](https://github.com/volcengine/OpenViking/blob/b8e88959f3ab437b4d08514eceaa7221cca470dc/integrations/frameworks/langchain/src/langchain_openviking/tools.py)、[integrations/frameworks/langchain/pyproject.toml](https://github.com/volcengine/OpenViking/blob/b8e88959f3ab437b4d08514eceaa7221cca470dc/integrations/frameworks/langchain/pyproject.toml)。

[Unicode 查询 PR](https://github.com/volcengine/OpenViking/pull/7040) 同属该集成包版本，已核对合并与 tag 包含关系。

## 2026-11-08：重点变更核对

FileTree 从空壳变成渲染行与状态的可复用前端组件；操作等待成功后才发通知，重复未完成操作被抑制，拒绝不发成功通知。 面向使用前端组件包构建目录浏览器的接入者，可评审固定commit。树数据、展开和分页状态仍由宿主维护；尚无本轮Release覆盖该合并的证据。

这是前端目录交互组件变化，不代表后端记忆检索、持久化或召回质量改进。合并commit等于本轮观察HEAD；仅核对组件、body与操作hook源码，未在浏览器运行，也未验证上游宣称的测试结果。

[PR](https://github.com/volcengine/OpenViking/pull/7201) 合并UTC 2026-11-07T14:00:58Z；状态 merged-unreleased；发布UTC 未确认。审读版本 `9ac008f9b86c91b79d6e93eb8df8ea7f4d48cecb`，观察UTC 2026-11-07T16:44:09.211Z，证据等级code_inspected，未独立复现。PR7201实际合并SHA与本轮观察HEAD一致。增量Release仍以此前集成包发布为最新记录，不能把它当作此次前端组件已发布的证明。

阅读范围：[frontend/packages/react/src/components/file-tree/file-tree.tsx](https://github.com/volcengine/OpenViking/blob/9ac008f9b86c91b79d6e93eb8df8ea7f4d48cecb/frontend/packages/react/src/components/file-tree/file-tree.tsx)；[frontend/packages/react/src/components/file-tree/file-tree-body.tsx](https://github.com/volcengine/OpenViking/blob/9ac008f9b86c91b79d6e93eb8df8ea7f4d48cecb/frontend/packages/react/src/components/file-tree/file-tree-body.tsx)；[frontend/packages/react/src/components/file-tree/use-file-tree-actions.ts](https://github.com/volcengine/OpenViking/blob/9ac008f9b86c91b79d6e93eb8df8ea7f4d48cecb/frontend/packages/react/src/components/file-tree/use-file-tree-actions.ts)。

## 2026-11-09：重点变更核对

合并 FilePreview 多格式预览与编辑实现，保存失败保留草稿，成功后退出编辑。 面向自行接入前端组件的开发者；核对宿主提供的读取、保存和渲染依赖，等待发布确认。

状态仅为已合并，未确认发布；组件 README 仍称占位，但固定源码已导出实现。未运行 UI 或格式兼容测试，不推断记忆后端质量提升。

[PR](https://github.com/volcengine/OpenViking/pull/7225) 合并UTC 2026-11-08T10:00:32Z；状态 merged-unreleased；发布UTC 未确认。审读版本 `14ce455d90c178746508633440d9085220e187bc`，观察UTC 2026-11-08T16:33:53.438Z，证据等级code_inspected，未独立复现。PR7225 的合并SHA属于已采集 HEAD 的完整两提交 compare 范围；增量 Release 未发现覆盖此变更的新发布。

阅读范围：[frontend/packages/react/src/components/file-preview/file-preview-body.tsx](https://github.com/volcengine/OpenViking/blob/14ce455d90c178746508633440d9085220e187bc/frontend/packages/react/src/components/file-preview/file-preview-body.tsx)；[frontend/packages/react/src/components/file-preview/use-file-preview-editing.ts](https://github.com/volcengine/OpenViking/blob/14ce455d90c178746508633440d9085220e187bc/frontend/packages/react/src/components/file-preview/use-file-preview-editing.ts)；[frontend/packages/react/src/components/file-preview/index.ts](https://github.com/volcengine/OpenViking/blob/14ce455d90c178746508633440d9085220e187bc/frontend/packages/react/src/components/file-preview/index.ts)；[frontend/packages/react/src/components/file-preview/README.md](https://github.com/volcengine/OpenViking/blob/14ce455d90c178746508633440d9085220e187bc/frontend/packages/react/src/components/file-preview/README.md)。

## 2026-11-10：重点变更核对

资源文件写入仍等待自身摘要与向量，直接父目录 L0/L1 和目录向量改为独立刷新任务。 调用方应区分文件写入完成与目录语义刷新完成；依赖即时目录概览的流程需核对该边界。

代码只在 resource、非递归 content_write 等条件下分离父目录刷新；独立目录消息不继承原任务和正文锁凭证，复用已生成文件摘要。删除检查在写回及加锁前 best-effort 执行，检查后删除仍有 TOCTOU 窗口；未实测延迟、吞吐、持久性或站内部署效果。

[PR](https://github.com/volcengine/OpenViking/pull/7268) 合并UTC 2026-11-09T09:56:46Z；状态 released；发布UTC 2026-11-09T10:08:45Z。审读版本 `9dfa9017a8c61abefcd239fe98fdba094a2de7f3`，观察UTC 2026-11-10T06:41:57.412Z，证据等级code_inspected，未独立复现。版本标签直接指向 PR #7268 的合并提交，Release 明确列出该变化；主库 v0.5.4 与独立 SDK/CLI 标签分别记录，不混作同一包版本。

阅读范围：[openviking/storage/queuefs/semantic_processor.py](https://github.com/volcengine/OpenViking/blob/9dfa9017a8c61abefcd239fe98fdba094a2de7f3/openviking/storage/queuefs/semantic_processor.py)；[openviking/storage/queuefs/semantic_executor.py](https://github.com/volcengine/OpenViking/blob/9dfa9017a8c61abefcd239fe98fdba094a2de7f3/openviking/storage/queuefs/semantic_executor.py)；[openviking/storage/queuefs/semantic_work.py](https://github.com/volcengine/OpenViking/blob/9dfa9017a8c61abefcd239fe98fdba094a2de7f3/openviking/storage/queuefs/semantic_work.py)；[tests/storage/test_semantic_processor_target_preexisting.py](https://github.com/volcengine/OpenViking/blob/9dfa9017a8c61abefcd239fe98fdba094a2de7f3/tests/storage/test_semantic_processor_target_preexisting.py)。

## 2026-11-14：重点变更核对

新增可选 PostgreSQL pgvector 后端，用于持久化向量与相关索引数据，支持精确检索与 HNSW。 选用 PostgreSQL 的部署应核对 pgvector 版本及向量维度。4096 维使用精确检索，HNSW 上限为 2000 维。

源码要求 pgvector 0.8.0 或更新版本，嵌入仍由配置的提供方生成。本文未验证性能、召回率或迁移。

[PR](https://github.com/volcengine/OpenViking/pull/7516) 合并UTC 2026-11-13T08:06:42Z；状态 released；发布UTC 2026-11-13T13:13:11Z。审读版本 `4f4b09c8b81cc52cc0361ec7d9f189ce0ccda35b`，观察UTC 2026-11-14T02:56:05.518Z，证据等级code_inspected，未独立复现。发行标签包含合并提交：领先 5 个提交，落后 0。

阅读范围：[openviking/storage/vectordb_adapters/pgvector_adapter.py](https://github.com/volcengine/OpenViking/blob/4f4b09c8b81cc52cc0361ec7d9f189ce0ccda35b/openviking/storage/vectordb_adapters/pgvector_adapter.py)；[openviking/storage/vectordb_adapters/factory.py](https://github.com/volcengine/OpenViking/blob/4f4b09c8b81cc52cc0361ec7d9f189ce0ccda35b/openviking/storage/vectordb_adapters/factory.py)；[docs/en/guides/25-pgvector.md](https://github.com/volcengine/OpenViking/blob/4f4b09c8b81cc52cc0361ec7d9f189ce0ccda35b/docs/en/guides/25-pgvector.md)。

## 2026-11-15：重点变更核对

Markdown 编译改为隔离的文件工作单元。仅采用正常完成的工作单元生成的 Markdown，队列受并发限制。 试用时可用多源 Markdown 小样检查产出范围和取消后的行为。

静态核对覆盖 VikingBot Compile 路径。隔离的是工作单元的输出目录，未测吞吐、成本或编译质量。

[PR](https://github.com/volcengine/OpenViking/pull/7682) 合并UTC 2026-11-14T10:49:57Z；状态 merged_unreleased；发布UTC 未确认。审读版本 `d462af04e651335261d4972cb546788a788b2a47`，观察UTC 2026-11-14T16:37:10.454Z，证据等级code_inspected，未独立复现。固定 HEAD 比较包含合并提交，原批次增量 Release 完整且没有在合并后发布的条目。

阅读范围：[bot/vikingbot/compile/pipeline.py](https://github.com/volcengine/OpenViking/blob/d462af04e651335261d4972cb546788a788b2a47/bot/vikingbot/compile/pipeline.py)；[bot/vikingbot/compile/pipeline_io.py](https://github.com/volcengine/OpenViking/blob/d462af04e651335261d4972cb546788a788b2a47/bot/vikingbot/compile/pipeline_io.py)；[bot/vikingbot/compile/ops/map.py](https://github.com/volcengine/OpenViking/blob/d462af04e651335261d4972cb546788a788b2a47/bot/vikingbot/compile/ops/map.py)。

## 2026-11-18：重点变更核对

会话内同一记忆 URI 的写入优先于单纯删除；模型解析重试用尽或单个 URI 写入失败后，仍可保留独立目标的成功写入。 排查会话提交时应检查逐 URI 的跳过和失败信息，不能从提交继续推断全部写入成功。

限于会话记忆更新路径；解析失败会抑制涉及该目标的链接，非法的解析后计划仍然失败。未证实相关发行包包含该修复。

[PR](https://github.com/volcengine/OpenViking/pull/7801) 合并UTC 2026-11-17T07:49:47Z；状态 merged_unreleased；发布UTC 未确认。审读版本 `31b66ad384faa659d9869f0a328ba584dcf08a0f`，观察UTC 2026-11-17T16:12:49.346Z，证据等级code_inspected，未独立复现。本轮未核实覆盖该变更的发布包；固定源码已审读，未独立运行。

阅读范围：[openviking/session/memory/streaming_memory_updater.py](https://github.com/volcengine/OpenViking/blob/31b66ad384faa659d9869f0a328ba584dcf08a0f/openviking/session/memory/streaming_memory_updater.py)；[openviking/session/memory/memory_updater.py](https://github.com/volcengine/OpenViking/blob/31b66ad384faa659d9869f0a328ba584dcf08a0f/openviking/session/memory/memory_updater.py)；[tests/session/test_session_commit.py](https://github.com/volcengine/OpenViking/blob/31b66ad384faa659d9869f0a328ba584dcf08a0f/tests/session/test_session_commit.py)。

## 2026-11-19：兼容性与可靠性修正

OpenViking 本地 Compile 后端改用配置的轮询间隔，移除固定30000ms赋值。 仅针对 configure_local_backend 路径核对 CompileApiConfig.poll_interval_ms；调短查询间隔不代表编译更快。

PR 差异把 poll_interval_ms=30000 改为 self._config.poll_interval_ms，local=True 不变。上游测试显式传250ms并断言 poll_interval_seconds 为0.25；本轮只读测试。固定配置文档列 poll_interval_ms 默认30000ms，但未获取配置类与整个服务文件，因此不扩大到所有后端或所有部署初始化路径。

完整两文件 PR 差异、测试及固定文档已读；React 0.1.14 的发布不能证明 Python 后端修复随包交付。

[PR](https://github.com/volcengine/OpenViking/pull/7782) 合并UTC 2026-11-18T07:00:21Z；审读材料观察UTC 2026-11-19T06:25:37.636Z。固定观察 HEAD `989e6c784283b7895b3f0b7db82b5a070e40f33f`，证据等级 code_inspected（上述有界范围），未独立运行；发行包含关系未确认。

阅读范围：[docs/en/configuration/01-server.md](https://github.com/volcengine/OpenViking/blob/989e6c784283b7895b3f0b7db82b5a070e40f33f/docs/en/configuration/01-server.md)；[README.md](https://github.com/volcengine/OpenViking/blob/989e6c784283b7895b3f0b7db82b5a070e40f33f/README.md)。

## 2026-11-20｜向量写入缺少 ID 时返回失败

TextEmbeddingHandler 在 upsert 返回空字符串或 None 时进入既有失败分支，不再返回成功但 vector_written=false。

状态：已合并，未确认随包交付。

### volcengine/OpenViking #7616

仅限实际到达该 handler 的 embedding 写入；_embedding_failed 生成含 URI 的错误并返回 ProcessResult.failed。成功写入才报告 vector_written=true。is_closing 的数据库关闭期仍可返回 success，既有 no-op 路径不变。未追踪整个队列中间件或持久任务状态机，不能据此声称所有任务持久化故障已修复；React 或 SuperAgent 的单独发行不证明该核心修正随包交付。

合并 UTC 2026-11-19T08:13:40Z；PR观察 UTC 2026-11-19T16:34:45.135Z；固定合并提交 `5f50e2d0bfb0f6fbc6c6044ca195ef30314c370e`。证据等级 `code_inspected`（有界静读）；未运行上游代码或测试。

[PR](https://github.com/volcengine/OpenViking/pull/7616)；[openviking/storage/collection_schemas.py](https://github.com/volcengine/OpenViking/blob/5f50e2d0bfb0f6fbc6c6044ca195ef30314c370e/openviking/storage/collection_schemas.py)（blob `e3c176bfaea91d71c829845fb2b1e557ef2d04da`）；[openviking/storage/queuefs/process_result.py](https://github.com/volcengine/OpenViking/blob/5f50e2d0bfb0f6fbc6c6044ca195ef30314c370e/openviking/storage/queuefs/process_result.py)（blob `2b54dee6b00562021433f785673aea0ef108a401`）

来源批次 `20261119T160540Z-local`；[本轮日期稿](../reports/briefs/20261119T160540Z-local.md)。

## 2026-11-21｜PostgreSQL 可持久化 Watch 调度状态

PostgreSQL 可保存共享 Watch 元数据、加密凭据和运行占用状态。 已合并，未确认随包交付。

须显式设置 storage.watch_store.provider=postgres。file 仍为缺省，mysql 仍可选。PostgreSQL 路径需要 postgres 依赖和预置 Watch 表，源码校验缺表、列类型和主键并报告不兼容，缺少可用索引时告警。多节点共享该表时按发布文档配置同一 credential_encryption_key。Watch 后端独立于 Task、Account 和向量存储。未连接数据库验证迁移、锁争用或吞吐。

合并时间 2026-11-20T06:17:36Z，观测时间 2026-11-20T16:05:32.628Z，合并提交 5c9f17603862ff18d13bae596bde92e2398bb1ea。在 2026-11-20T16:05:34.431Z 取得全部 30 个 PR 文件条目，按相关入口做静态审读。

[PR 与完整文件列表](https://github.com/volcengine/OpenViking/pull/7568) · [storage_config.py](https://github.com/volcengine/OpenViking/blob/5c9f17603862ff18d13bae596bde92e2398bb1ea/openviking_cli/utils/config/storage_config.py) · [watch_store_postgres.py](https://github.com/volcengine/OpenViking/blob/5c9f17603862ff18d13bae596bde92e2398bb1ea/openviking/resource/watch_store_postgres.py) · [watch_store_postgres_schema.py](https://github.com/volcengine/OpenViking/blob/5c9f17603862ff18d13bae596bde92e2398bb1ea/openviking/resource/watch_store_postgres_schema.py) · [postgres_config.py](https://github.com/volcengine/OpenViking/blob/5c9f17603862ff18d13bae596bde92e2398bb1ea/openviking/storage/postgres_config.py) · [001_watch_tasks_postgres.sql](https://github.com/volcengine/OpenViking/blob/5c9f17603862ff18d13bae596bde92e2398bb1ea/openviking/service/sql/001_watch_tasks_postgres.sql) · [01-configuration.md](https://github.com/volcengine/OpenViking/blob/5c9f17603862ff18d13bae596bde92e2398bb1ea/docs/en/guides/01-configuration.md)

[本轮日期稿](../reports/briefs/20261120T160119Z-local.md)。

## 2026-11-23

取消尚未启动的 compile 任务后，源码会同步写入持久化 Run 的取消状态和结束时间。 已合并，未确认随包发布。

同账户同用户的取消入口取得已取消且处于 queued 的 compile Task 后，才调用已配置的 compile lifecycle store。存储在对应 Run 的锁下，仅更新仍为 queued 且 started_at 为空的记录，以 Task 的 updated_at 作为 finished_at。缺少定位元数据、Run 不存在或已启动时跳过写入。测试源码覆盖重复取消时结束时间保持一致。

合并于 2026-11-21T16:27:18Z，观测于 2026-11-22T16:24:32.569Z。合并提交 1efb03a3e8dc57d315346301885a7ba130db488f，PR 文件列表完整（3 个文件）。 证据等级 code_inspected。 [PR #8166](https://github.com/volcengine/OpenViking/pull/8166) · [tasks.py](https://github.com/volcengine/OpenViking/blob/1efb03a3e8dc57d315346301885a7ba130db488f/openviking/server/routers/tasks.py) · [compile_targets.py](https://github.com/volcengine/OpenViking/blob/1efb03a3e8dc57d315346301885a7ba130db488f/openviking/service/compile_targets.py) · [test_compile_configurations.py](https://github.com/volcengine/OpenViking/blob/1efb03a3e8dc57d315346301885a7ba130db488f/tests/server/test_compile_configurations.py) · [本次简报](../reports/briefs/20261122T162043Z-local.md)

## 2026-11-24

QueueFS 增加 PostgreSQL 后端，通过消费者租约恢复未确认消息。 OpenViking 的 AGFS 配置默认仍使用 SQLite。选用 PostgreSQL 需要显式设置 `storage.agfs.queuefs.backend`、初始化数据库结构，并让共享队列实例指向同一数据库和 `service_name`。Rust 构建需要相应 feature。消费采用至少一次投递，ACK 前的失败可能触发重投，已有本地消息不会自动迁移。

v0.5.6 标签指向 `831ad81f5838d3502812a48bbec2e1d2930ed13c`，留存父链显示该标签提交早于此变更。 提交记录日期 2026-11-23T13:33:26Z，来源读取于 2026-11-24T09:40:21.255Z。证据等级 `code_inspected`。

[固定提交](https://github.com/volcengine/OpenViking/commit/484347c192a1270b42ed500148e7511e653d96d0) · [PostgreSQL 后端](https://github.com/volcengine/OpenViking/blob/484347c192a1270b42ed500148e7511e653d96d0/crates/ragfs/src/plugins/queuefs/postgres_backend.rs#L354-L401) · [QueueFS 配置](https://github.com/volcengine/OpenViking/blob/484347c192a1270b42ed500148e7511e653d96d0/crates/ragfs/src/plugins/queuefs/mod.rs#L828-L856) · [上游部署指南](https://github.com/volcengine/OpenViking/blob/484347c192a1270b42ed500148e7511e653d96d0/docs/zh/guides/15-postgres-queuefs.md) · [v0.5.6](https://github.com/volcengine/OpenViking/releases/tag/v0.5.6)

## 2026-11-25 | Compile 产物与来源记录

Compile 保留被拒绝产物的来源引用，并以实际发布结果判定哪些来源失败。

格式校验拒绝的输出会留在 finalize 记录。传入实际发布结果后，缺少相应输出的已准备来源标记为失败。恢复校验要求来源集合吻合，且冻结提交中的文件 bytes 和处理时的指纹一致，缺失或不符时返回空证据。已核对默认分支提交，发行包含关系待核实。

[一手来源](https://github.com/volcengine/OpenViking/commit/dfad651fee8fede13dda3915477a452e1b31032a)

- [产物校验和记录](https://github.com/volcengine/OpenViking/blob/dfad651fee8fede13dda3915477a452e1b31032a/bot/vikingbot/compile/ops/finalize.py#L22-L45)
- [覆盖判定](https://github.com/volcengine/OpenViking/blob/dfad651fee8fede13dda3915477a452e1b31032a/bot/vikingbot/compile/pipeline.py#L247-L280)
- [来源恢复校验](https://github.com/volcengine/OpenViking/blob/dfad651fee8fede13dda3915477a452e1b31032a/bot/vikingbot/compile/sources.py#L79-L103)

观测时间：2026-11-24T16:16:15.747Z。证据等级为 `code_inspected`。

### 2026-11-26 · 会话历史工具可按会话查找已保存的对话记录

已合并，发行包含关系待核实。服务端用调用方的会话上下文读取归档、尚未归档的尾部消息和工具输出，支持搜索、按位置读取和概览。Gateway 只在允许工具且会话捕获开启时提供该工具。省略会话 ID 时默认查询当前对话的已保存会话。尚无已保存会话时直接返回提示，窗口裁掉的消息若尚未保存，也有单独提示。历史工具预算按当前窗口计算，阈值为上下文窗口的 20% 与 8,000 token 中较大者。

证据等级 `code_inspected`。变更或发行 UTC 2026-11-25T12:44:58Z，源码观测截至 2026-11-25T16:04:58.019Z。本轮未做独立运行。 [变更记录](https://github.com/volcengine/OpenViking/commit/035eae65139825d1c44e43ce50cde12cc2192f14) · [只读服务入口](https://github.com/volcengine/OpenViking/blob/af412110b367ec404560629dada718ba1172a1cf/openviking/server/routers/sessions.py#L356-L403) · [工具启用条件](https://github.com/volcengine/OpenViking/blob/af412110b367ec404560629dada718ba1172a1cf/openviking_gateway/tool_catalog.py#L70-L104) · [默认会话与窗口预算](https://github.com/volcengine/OpenViking/blob/af412110b367ec404560629dada718ba1172a1cf/openviking_gateway/tool_executor.py#L333-L385)

### 2026-11-27 · 修正受信维护身份读写共享资源后的派生更新

已合并，发行包含关系待核实。写入队列会重建请求上下文，再按变更计划触发派生工作。该提交修改 GLOBAL 读取授权，只在受信维护已有 ACL 绕过能力且目标全部在共享资源范围时沿用原上下文。读取私有隐私规则时会恢复常规访问控制。派生任务的完成结果仍由队列单独汇报。

变更或发行 UTC 2026-11-26T05:41:34Z，固定来源观测截至 2026-11-26T16:41:23.746Z。证据等级 `code_inspected`。

[变更记录](https://github.com/volcengine/OpenViking/commit/bac07e493fa9d717e64eac6bd408414fdecbe2c1) · [共享资源读取范围](https://github.com/volcengine/OpenViking/blob/bac07e493fa9d717e64eac6bd408414fdecbe2c1/openviking/storage/viking_fs/_access.py#L207-L237) · [隐私规则的读取上下文](https://github.com/volcengine/OpenViking/blob/bac07e493fa9d717e64eac6bd408414fdecbe2c1/openviking/privacy/sanitizer.py#L141-L168) · [派生任务队列入口](https://github.com/volcengine/OpenViking/blob/bac07e493fa9d717e64eac6bd408414fdecbe2c1/openviking/storage/queuefs/content_write_processor.py#L353-L386) · [本轮简报](../reports/briefs/20261126T163301Z-local.md)

### 2026-11-28 · pgvector 检索支持显式选择 native 或 enhanced

已合并，发行包含关系待核实。`pgvector.search_implementation` 默认 `native`。`enhanced` 需要 PostgreSQL 17、增强扩展的 `ov_filtered_knn` envelope v1 能力和适用的 HNSW 索引。能力缺失或索引不支持时直接报错。旧 `filtered_knn` 和 `unfiltered_use_native` 设置会被配置校验拒绝，切换实现后需要重新初始化适配器。

提交时间 2026-11-27T08:53:41Z，本项最后一条来源回执 2026-11-27T16:02:51.239Z，证据等级 `code_inspected`。

[合并记录](https://github.com/volcengine/OpenViking/commit/1f19e59b8c07fd9ed98c3780f08af0b2ab3ffe74) · [pgvector 配置指南](https://github.com/volcengine/OpenViking/blob/1f19e59b8c07fd9ed98c3780f08af0b2ab3ffe74/docs/en/guides/25-pgvector.md#L123-L159) · [索引与模式判定](https://github.com/volcengine/OpenViking/blob/1f19e59b8c07fd9ed98c3780f08af0b2ab3ffe74/openviking/storage/vectordb_adapters/pgvector_adapter.py#L52-L78) · [初始化能力检查](https://github.com/volcengine/OpenViking/blob/1f19e59b8c07fd9ed98c3780f08af0b2ab3ffe74/openviking/storage/vectordb_adapters/pgvector_adapter.py#L445-L516) · [本轮简报](../reports/briefs/20261127T155901Z-local.md)

## 2026-11-29｜Compile 配置与历史的存储后端

合并提交 `1e21e5396eeef334c29b5c31035a93668b84f8df` 为 Compile 配置和命名运行历史增加关系数据库后端，默认仍是文件。服务启动时装载所选后端，缺少相应可选依赖时明确报错。SQLite 启动时建表，MySQL 和 PostgreSQL 需要预建表。切换后端前须迁移现有数据，Task/Work 存储另行配置。提交时间为 2026-11-28T06:20:21Z，源文件最后观察于 2026-11-28T16:06:22.993Z。证据等级为 `code_inspected`，发行包含关系待核实。

[合并提交](https://github.com/volcengine/OpenViking/commit/1e21e5396eeef334c29b5c31035a93668b84f8df) · [服务启动](https://github.com/volcengine/OpenViking/blob/1e21e5396eeef334c29b5c31035a93668b84f8df/openviking/service/core.py#L878-L899) · [配置指南](https://github.com/volcengine/OpenViking/blob/1e21e5396eeef334c29b5c31035a93668b84f8df/docs/en/guides/01-configuration.md#compile-store)

## 2026-12-01｜OpenClaw 长召回查询保留首尾

自动召回默认开启。获准读取对话时通过 `before_prompt_build` 进入，否则在上下文组装阶段召回。清理后的查询超过 4,000 个 UTF-16 代码单元时从中间截断，保留首尾并避免在 UTF-16 代理对中间切开。查询短于 5 个代码单元或预检失败时跳过检索。修复于 2026-11-30T11:41:43Z 合入，插件发行包含关系待核实。源码观测截至 2026-11-30T16:06:34.609Z，证据等级为 `code_inspected`。[合入提交](https://github.com/volcengine/OpenViking/commit/2ddcfc340fda0c83149eecbcaeec722063bacd63) · [截断逻辑](https://github.com/volcengine/OpenViking/blob/2ddcfc340fda0c83149eecbcaeec722063bacd63/examples/openclaw-plugin/auto-recall.ts#L63-L84) · [入口选择](https://github.com/volcengine/OpenViking/blob/2ddcfc340fda0c83149eecbcaeec722063bacd63/examples/openclaw-plugin/index.ts#L395-L413) · [默认开关](https://github.com/volcengine/OpenViking/blob/2ddcfc340fda0c83149eecbcaeec722063bacd63/examples/openclaw-plugin/config.ts#L669-L674) · [回归用例设计](https://github.com/volcengine/OpenViking/blob/2ddcfc340fda0c83149eecbcaeec722063bacd63/examples/openclaw-plugin/tests/ut/prompt-recall-hook.test.ts#L176-L179)

## 2026-12-04｜Item Search 限定 VikingDB

默认分支已包含本项变化，发行包含关系待核实。OpenViking 的 `search_as_item` 默认关闭，需要列表模式，且与读取正文、返回来源和事件时间衰减选项互斥。VikingDB 路径还要求相应的账号分区集合和账号过滤条件。上游测试代码断言本地索引在 Item 请求时返回 HTTP 501，普通搜索返回 HTTP 200。

Item Search 于 2026-12-03T12:53:01Z 合入，后端限制于同日 13:47:23Z 合入。固定源码观测截至 2026-12-03T16:05:12.935Z，证据 `code_inspected`。[功能提交](https://github.com/volcengine/OpenViking/commit/468f9282e58cd82be01f06036feef6c88dd42205) · [后端限制](https://github.com/volcengine/OpenViking/commit/ed367d762ddb2fed535f58291487a25cf6d68004) · [参数条件](https://github.com/volcengine/OpenViking/blob/ed367d762ddb2fed535f58291487a25cf6d68004/openviking/core/item_search.py#L8-L26) · [集合要求](https://github.com/volcengine/OpenViking/blob/ed367d762ddb2fed535f58291487a25cf6d68004/openviking/storage/vectordb/collection/vikingdb_item_collection.py#L88-L118) · [回归断言](https://github.com/volcengine/OpenViking/blob/ed367d762ddb2fed535f58291487a25cf6d68004/tests/server/test_api_item_search.py#L20-L42)。

## 2026-12-05｜已有会话安装策略时检查自动提交积压

OpenViking 更新会话的 `auto_commit_policy` 后，按消息写入的条件检查旧积压。仍需有待提交内容、超过 token 或消息数阈值，并满足最短提交间隔。显式设为 `null` 会关闭自动提交。调度发现已有任务或遇到异常时跳过此次尝试。

于 2026-12-04T04:28:33Z 合入，固定源码观测截至 2026-12-04T17:27:35.262Z，证据 `code_inspected`。[提交](https://github.com/volcengine/OpenViking/commit/a2f7d3f0f48ae897fcbb2beaca6097cdb2c5703a) · [配置入口](https://github.com/volcengine/OpenViking/blob/a2f7d3f0f48ae897fcbb2beaca6097cdb2c5703a/openviking/server/routers/sessions.py#L443-L476) · [调度路径](https://github.com/volcengine/OpenViking/blob/a2f7d3f0f48ae897fcbb2beaca6097cdb2c5703a/openviking/service/session_service.py#L641-L703) · [触发阈值](https://github.com/volcengine/OpenViking/blob/a2f7d3f0f48ae897fcbb2beaca6097cdb2c5703a/openviking/service/session_service.py#L776-L815)。

[本轮简报](../reports/briefs/20261204T171935Z-local.md)

## 2026-12-06｜React 0.4.0 的每周编译排程参数

`@openviking/react` 0.4.0 从 `/client` 子路径导出 `resolveCompileScheduleWeekday`。宿主调用这个每周编译排程辅助函数时，`null` 或 `undefined` 回到数值 `1`，显式传入的数值原样返回。

**OpenViking React** 的 `react@0.4.0` 于 2026-12-04T23:34:13Z 发布，标签直接指向提交 `2b68740280312dd372c7a4ca1708aca20a8ab658`，固定源码观测截至 2026-12-05T16:01:28.867Z，证据 `code_inspected`。[发行](https://github.com/volcengine/OpenViking/releases/tag/react%400.4.0) · [包入口](https://github.com/volcengine/OpenViking/blob/2b68740280312dd372c7a4ca1708aca20a8ab658/frontend/packages/react/package.json) · [客户端导出](https://github.com/volcengine/OpenViking/blob/2b68740280312dd372c7a4ca1708aca20a8ab658/frontend/packages/react/src/client/index.ts#L1-L2) · [默认值实现](https://github.com/volcengine/OpenViking/blob/2b68740280312dd372c7a4ca1708aca20a8ab658/frontend/packages/react/src/client/compile-schedule.ts#L1-L6)。

[本轮简报](../reports/briefs/20261205T155736Z-local.md)

## 2026-12-08｜OVPack 流式传输和多文件分片

OpenViking v0.5.8 支持将大型 OVPack 导出和备份分片，导入和恢复可读取完整的分片目录。 单文件打包超过服务端上限时会拒绝。传入 `--max-part-size` 可生成 `manifest.json` 和分片，超过分片阈值的单个业务文件会独占一片。备份按文件在线读取，要求同一时点一致性的部署应在备份窗口暂停写入。 全量备份包由 `restore` 恢复。[官方指南](https://github.com/volcengine/OpenViking/blob/f3c0d54902086a38d07e45b0aec04404026c65e4/docs/zh/guides/09-ovpack.md#L134-L157)

PR #8816 于 2026-12-03T07:50:26Z 合入。v0.5.8 于 2026-12-07T06:03:13Z 发布，标签直接指向 `f3c0d54902086a38d07e45b0aec04404026c65e4`。对应 CLI 和服务端源码观测截至 2026-12-07T16:03:45.324Z，证据 `code_inspected`。[发行](https://github.com/volcengine/OpenViking/releases/tag/v0.5.8) · [PR](https://github.com/volcengine/OpenViking/pull/8816) · [CLI 入口](https://github.com/volcengine/OpenViking/blob/f3c0d54902086a38d07e45b0aec04404026c65e4/crates/ov_cli/src/commands/pack.rs#L17-L119) · [服务端输入与下载](https://github.com/volcengine/OpenViking/blob/f3c0d54902086a38d07e45b0aec04404026c65e4/openviking/server/routers/pack.py#L235-L389) · [分片与恢复指南](https://github.com/volcengine/OpenViking/blob/f3c0d54902086a38d07e45b0aec04404026c65e4/docs/zh/guides/09-ovpack.md#L134-L157)

[本轮简报](../reports/briefs/20261207T160001Z-local.md)

## 2026-12-09 · OVPack 覆盖恢复

单文件和分卷导入或恢复会先检查包完整性和向量兼容性，再按冲突策略处理。默认 `fail`，需显式选择 `overwrite`。在该分支中，替换可跳过内容相同的文件，清理已替换范围内包里没有的旧路径。写入中断可能同时影响文件和索引，需从同一包重新发起覆盖。向已有账户恢复整包时需要 ROOT 或 ADMIN。

- OpenViking · `code_inspected` · 合入 2026-12-08 09:53:38 UTC，源码观测 2026-12-08 16:09:03 至 16:09:58 UTC。 [路由](https://github.com/volcengine/OpenViking/blob/c603ed3a424dd3c8ec19593368b1f3e7d629618b/openviking/server/routers/pack.py) · [冲突默认值](https://github.com/volcengine/OpenViking/blob/c603ed3a424dd3c8ec19593368b1f3e7d629618b/openviking/storage/ovpack/format.py#L187) · [覆盖实现](https://github.com/volcengine/OpenViking/blob/c603ed3a424dd3c8ec19593368b1f3e7d629618b/openviking/storage/ovpack/overwrite.py#L221) · [恢复指南](https://github.com/volcengine/OpenViking/blob/c603ed3a424dd3c8ec19593368b1f3e7d629618b/docs/zh/guides/09-ovpack.md#L351)
