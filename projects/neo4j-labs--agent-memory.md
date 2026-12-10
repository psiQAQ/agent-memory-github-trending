# neo4j-labs/agent-memory

以图结构组织短期会话、长期实体事实和推理轨迹记忆。

## 记忆机制

短期层保存会话与消息；长期层保存实体、偏好和事实知识图谱；reasoning memory 保存推理步骤和工具使用，并支持相似任务检索。

## 部署和依赖

上游同时提供托管 NAMS 和自托管 Neo4j/Bolt 路线，并提供 MCP 与多 Agent 框架集成。空气隔离能力是上游声明，本仓库未测试。

## 登记信息

| 字段 | 登记记录 |
| --- | --- |
| 状态 | tracked / engineering |
| 分类 | graph_memory / reasoning_memory / MCP |
| 首次发现（UTC） | 2026-09-16T06:31:26Z |
| 记录的 HEAD | `f801acc654398e5bbe5551b49af66c17d3da5d5e` |
| 许可证 | GitHub API 识别为 Apache-2.0；未作法律审查 |
| 证据等级 | upstream_statement；未运行上游代码 |

## 证据与核实范围

[上游 README](https://github.com/neo4j-labs/agent-memory/blob/main/README.md)；[记录的代码版本](https://github.com/neo4j-labs/agent-memory/tree/f801acc654398e5bbe5551b49af66c17d3da5d5e)。最新 Release 水位为 `python-v0.6.0`；本轮首次纳入，因此不把该旧发布当成新事件。


## 2026-12-11 补充核对

MCP CLI 在事件循环前预载本地嵌入依赖。已合并，发行待核实。MCP CLI 将显式指定的嵌入配置解析为 SentenceTransformersProvider 时，在启动事件循环前预载原生依赖。未安装该可选依赖时，预载跳过。后续模型加载和编码仍由执行器完成。直接在自己的异步服务中使用嵌入器时，源码指引在同步启动阶段调用预载函数。Windows 冷启动行为尚无本仓库独立复现。

- 证据等级 `code_inspected`。合入 2026-12-10T00:11:11Z，来源观测 2026-12-10T16:19:34.608Z 至 2026-12-10T16:20:45.975Z。 [主要来源](https://github.com/neo4j-labs/agent-memory/commit/ee64edf82050d41af41ee1c0e0b491df37c4112b) · [MCP CLI 启动与分支](https://github.com/neo4j-labs/agent-memory/blob/ee64edf82050d41af41ee1c0e0b491df37c4112b/src/neo4j_agent_memory/cli/main.py#L1029) · [预载与依赖探测](https://github.com/neo4j-labs/agent-memory/blob/ee64edf82050d41af41ee1c0e0b491df37c4112b/src/neo4j_agent_memory/embeddings/sentence_transformers.py#L24) · [异步嵌入入口](https://github.com/neo4j-labs/agent-memory/blob/ee64edf82050d41af41ee1c0e0b491df37c4112b/src/neo4j_agent_memory/embeddings/sentence_transformers.py#L121)
