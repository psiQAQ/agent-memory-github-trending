# hindsightai/hindsight

通过 retain、recall、reflect 接口保存、查询和使用 Agent 记忆。

## 记忆机制

retain 保存信息，recall 查询记忆，reflect 结合记忆生成回应；memory bank 用于组织命名空间。Coding Agent 集成还负责启动上下文注入、知识页和宿主适配。

## 部署和依赖

上游提供自托管、嵌入式与 Cloud 路线，并维护多种 Coding Agent 集成。

## 登记信息

| 字段 | 登记记录 |
| --- | --- |
| 状态 | tracked / engineering |
| 分类 | memory_layer / coding_agent |
| 首次发现（UTC） | 2026-09-16T06:31:26Z |
| 记录的 HEAD | `1e3a4841a7eed5d76e796d2f31e5f0a13e78e5cf` |
| HEAD 观察（UTC） | 2026-10-28T03:36:09.831Z |
| 许可证 | GitHub API 识别为 MIT；未作法律审查 |
| 证据等级 | 固定版本实现为 code_inspected；最近 Release 为 upstream_statement；未运行上游代码 |

## 已检查的实现证据

- [`knowledge-injection.ts@0a58d69`](https://github.com/vectorize-io/hindsight/blob/0a58d695adee239c8990ef30eacf66ebca54094f/hindsight-integrations/coding-agents/src/core/knowledge-injection.ts)：Coding Agent 对“新目标、bug、测试、新实现、解释 why、提交前检查”等场景改为先搜索 curated knowledge pages，再读取命中的页面；只有页面深度不足时才退到 `hindsight_reflect`。实现还刻意不把完整页面标题/ID roster 直接塞入上下文，避免 Agent 绕过检索而只按标题选择页面。
- 对应固定版本与其前次记录相比共新增 37 个提交；该版本 diff 还显示 time-window filter、Cursor LLM provider、fact extraction、coding-agent system eval 与 Hermes integration 等变化。这里没有把所有改动都作为独立技术事件，避免把大范围工程变化等同于已验证的记忆机制变化。

## 既有代码级变化

- [`475cc02`](https://github.com/vectorize-io/hindsight/commit/475cc0278cdc638240d58e1cc816d8cb31ec4ff4)：reflect tools prompt 为 disposition level 增加语义说明和兼容性测试。
- [`81e4a67`](https://github.com/vectorize-io/hindsight/commit/81e4a674a96e0b9687712746295fd9f451a6b600)：bank 列表先分页再只对页内 bank 做 fact count，避免分页前聚合整个 `memory_units` 表；上游性能数据未由本仓库复现。

## 证据边界

[已检查实现版本](https://github.com/vectorize-io/hindsight/tree/0a58d695adee239c8990ef30eacf66ebca54094f)。上述实现结论来自所链接的固定 commit/diff 与实现文件；本次 Release 观察见下节，未进行运行时复现。

## 最近核实的发布

v1.0.0 修复 Coding Agent 的会话留存与记忆注入、Windows hook 和进程启动，并拒绝 tag-scoped 调用方访问整 bank 操作；OpenClaw 移除旧 agent-sdk 和 agent_knowledge_* 工具，加入原生 memory provider。

版本号 1.0.0 本身不代表性能提升；以上为 Release 声明，相关迁移和运行结果未独立验证。

[v1.0.0 官方 Release](https://github.com/vectorize-io/hindsight/releases/tag/v1.0.0)；发布（UTC）：2026-10-13T14:08:48Z；观察（UTC）：2026-10-15T04:56:27Z；此段证据等级：`upstream_statement`。

## 最近检查的实现与发布状态

re-retain 与 tags PATCH 使用解析后的 scope 集合判断是否失效；shared 或不依赖标签的显式 scope 下，标签变化保留既有 observations，避免无意义的整文档重新 consolidation。该改动已合并，但本轮最新正式 Release 仍为 v1.0.0，尚未包含这次 10 月 15 日的提交。

状态：`merged_unreleased`。[PR #5596](https://github.com/vectorize-io/hindsight/pull/5596)，合并 commit `e9f456df857c6185efac9a8b7a0f733a9dab8b5d`；事件（UTC）2026-10-15T08:27:16Z，观察（UTC）2026-10-15T08:50:08Z。证据等级：`code_inspected`；未运行上游。

[实现 1](https://github.com/vectorize-io/hindsight/blob/e9f456df857c6185efac9a8b7a0f733a9dab8b5d/hindsight-api-slim/hindsight_api/engine/consolidation/consolidator.py) · [实现 2](https://github.com/vectorize-io/hindsight/blob/e9f456df857c6185efac9a8b7a0f733a9dab8b5d/hindsight-api-slim/hindsight_api/engine/memories/pg/retain.py)

Release 增量已覆盖到上次成功采集位置；这不代表全部历史发布已收集，也不代表已独立验证上游测试。

## 2026-10-16：Decision-model recall 重排序（仅静态检查）

默认分支 [`466c2b6`](https://github.com/vectorize-io/hindsight/tree/466c2b6c8d39f440e77589b259f26bd66c95702b) 新增 [`DecisionModelReranker`](https://github.com/vectorize-io/hindsight/blob/466c2b6c8d39f440e77589b259f26bd66c95702b/hindsight-api-slim/hindsight_api/engine/search/decision_reranker.py)，借助决策模型处理 recall 候选排序；[配置](https://github.com/vectorize-io/hindsight/blob/466c2b6c8d39f440e77589b259f26bd66c95702b/hindsight-api-slim/hindsight_api/config.py)中 `DEFAULT_DECISION_MODEL_PROVIDER = "none"`，不是默认启用。状态：已进入默认分支，尚未核实进入正式 Release；证据 `code_inspected`，未执行测试、未比较检索质量、费用或延迟。

## 2026-10-20 Document History：变更链条

- 默认分支代码引入按文档追踪 retain/append、事实编辑/失效、observation 更新等操作的 `DocumentEvent`，写入异步 operation 的 `result_metadata.document_events`，不另建永久事件表。
- 观察对象的 ID 示例每个事件最多保留 `MAX_IDS=100`，计数单独保存；历史依赖操作日志保留期，未走异步操作的同步流程不保证收录。
- 来源：[固定 HEAD 的实现](https://github.com/vectorize-io/hindsight/blob/c5f585f8f8568ed0677eb2e70fe830c4c483e2a2/hindsight-api-slim/hindsight_api/engine/document_history.py)；状态：`merged_unreleased`（默认分支可见，未证实进入正式 Release）；证据等级 `code_inspected`，未复现实效或审计完整性，事件时间未核实。

## 2026-10-25：Google ADK 集成依赖维护

[PR #6066](https://github.com/vectorize-io/hindsight/pull/6066) 已合并（UTC 2026-10-24T14:21:06Z）。固定配置覆盖 opentelemetry-api/sdk >=1.45.1，锁定版本从1.41.1升级至1.45.1；google-adk 按 Python 版本为2.13.0或2.11.0。上游说明与 tracestate 解析问题有关，未独立复现漏洞、作者测试或兼容性。

重要范围：override 只影响该集成自己的锁文件／开发环境，不进入发布 wheel 元数据。pip 安装者须核对实际依赖解析，不能把此修改视作所有部署已修复。

状态：主分支已合入，未进入本轮观测最新 Release v1.1.0。证据：[固定配置](https://github.com/vectorize-io/hindsight/blob/4822d66e093dadfd6b2b80186fd0395ef80926ca/hindsight-integrations/google-adk/pyproject.toml)、[锁文件](https://github.com/vectorize-io/hindsight/blob/4822d66e093dadfd6b2b80186fd0395ef80926ca/hindsight-integrations/google-adk/uv.lock)、[v1.1.0 对照](https://github.com/vectorize-io/hindsight/compare/v1.1.0...4822d66e093dadfd6b2b80186fd0395ef80926ca)。选定配置与锁版本为 code_inspected；安全影响为 upstream_statement；未执行上游。

本轮观察 UTC：2026-10-25T06:03:19.016Z；本轮 Release 增量已覆盖旧成功水位，不表示穷尽历史。

## 2026-10-26：集成依赖与开发锁文件范围

12项依赖维护提交进入主分支。选定检查[LiteLLM配置](https://github.com/vectorize-io/hindsight/blob/fa359876bcf5ed652c001dac5d40bfcc51d1d41d/hindsight-integrations/litellm/pyproject.toml)、[Flowise配置](https://github.com/vectorize-io/hindsight/blob/fa359876bcf5ed652c001dac5d40bfcc51d1d41d/hindsight-integrations/flowise/package.json)与对应diff，逐blob匹配固定tree。

[PR6087](https://github.com/vectorize-io/hindsight/pull/6087)合并UTC2026-10-25T14:40:54Z；作者说明filelock从3.29.0升至4.2.4，已检查开发锁文件patch。uv开发环境限定Python≥3.11，发布元数据的requires-python≥3.10与filelock≥3.20.3未变。不能从开发锁文件推导pip部署已修复；漏洞影响和作者测试未复现。Flowise manifest的Zod依赖从^3.23.0变^4.6.7，使用者需检查兼容性。

状态：已合并，未进入本轮观测最新GitHub Release v1.1.0；[对照](https://github.com/vectorize-io/hindsight/compare/v1.1.0...fa359876bcf5ed652c001dac5d40bfcc51d1d41d)包含选定提交，包注册表未查。code_inspected仅限选定配置/锁patch，不代表全部12项审计或运行时效果。观察UTC 2026-10-25T16:21:15.560Z。

## 2026-10-27：缓冲 retain session 不提前登记文档完成

仅在 retain_session 为 None 时保留原分批检查点；使用缓冲 session 时不在 commit 前登记完成，重试重新抽取。SQL 原地分批写入路径保持检查点；上游描述的回归测试未由本仓库运行。修复在 v1.1.0 之后。

状态：`merged_unreleased`；证据等级 `code_inspected`。这是选定实现和一手发布材料的检查，未运行上游或独立验证效果。

<details markdown="1">
<summary>本次证据与时间</summary>

- [一手来源](https://github.com/vectorize-io/hindsight/pull/6100)；来源版本 `1da5f03241de742aaf37f78399061636077d2aad`。
- 事件 UTC 2026-10-26T09:56:57Z；观察 UTC 2026-10-26T16:15:40.848Z。
- 已读范围：`hindsight-api-slim/hindsight_api/engine/retain/orchestrator.py`、`PR6100 merged state and reported test scope`。
- 记录的默认分支 HEAD：`326ad524f5999d6b90520e358f17c657d1c429f5`，采样 UTC 2026-10-26T16:12:32.531Z；不是实时最新版本，也不表示其他提交已经逐项审查。

</details>

## 2026-10-28：抽取失败明确报错，并保存 where 信息

事实抽取结果包含 where 维度；输出持续超限且内容已无法继续分割时抛出 RuntimeError，替代返回空事实后静默丢弃。调用方应处理失败与重试，不能继续将该情形视为成功保存；尚未确认进入新 Release。

状态：`merged_unreleased`；选定实现为 `code_inspected`，发布声明为 `upstream_statement`；未运行上游或独立验证效果。

<details markdown="1">
<summary>本次证据与时间</summary>

- [一手来源](https://github.com/vectorize-io/hindsight/commit/e68ff798a9c1434e7c486c969d8226713661da05)；来源版本 `e68ff798a9c1434e7c486c969d8226713661da05`。
- 事件 UTC 2026-10-27T09:57:15Z；观察 UTC 2026-10-28T03:44:33.759Z。
- 已读范围：[hindsight-api-slim/hindsight_api/engine/retain/fact_extraction.py](https://github.com/vectorize-io/hindsight/blob/e68ff798a9c1434e7c486c969d8226713661da05/hindsight-api-slim/hindsight_api/engine/retain/fact_extraction.py)。
- 默认分支记录为 `1e3a4841a7eed5d76e796d2f31e5f0a13e78e5cf`，采样 UTC 2026-10-28T03:36:09.831Z；其余差异未全部审查，历史记录保留。

</details>

## 2026-11-04：v1.2.0 重点核对

删除或清空 bank 时，purge_bank_rows 显式删除 graph_maintenance_queue 与 entity_maintenance_queue 的同 bank 行，补上没有外键级联的清理缺口。 依赖 bank 删除隔离数据的部署可升级后复测两个队列。audit_log 仍按保留期留存；本次未执行数据库测试，不能据此宣称所有后端或历史残留已清除。

[合并 PR](https://github.com/vectorize-io/hindsight/pull/5958)；[Release](https://github.com/vectorize-io/hindsight/releases/tag/v1.2.0)。合并 UTC 2026-10-22T09:37:55Z；发布 UTC 2026-11-03T11:38:19Z；观察 UTC 2026-11-03T16:06:25.908Z。静态源码版本 `34a138684a899b6ec34175f7a2b633860466d289` 已确认包含该合并；证据等级 code_inspected，未独立复现。阅读范围：[hindsight-api-slim/hindsight_api/engine/memories/pg/engine_curation.py](https://github.com/vectorize-io/hindsight/blob/34a138684a899b6ec34175f7a2b633860466d289/hindsight-api-slim/hindsight_api/engine/memories/pg/engine_curation.py)。

## 2026-11-11：重点变更核对

Hermes 向会话文档追加记忆时省去 retained_at、message_count 和 turn_index，避免随这些值变化反复更新旧记忆的元数据。 从追加文档读取这些字段的接入方应核对字段依赖；非追加写入仍保留它们。

实现和回归测试均区分追加与非追加路径。写入量和延迟收益未实测。

[PR](https://github.com/vectorize-io/hindsight/pull/6291) 合并UTC 2026-11-03T14:25:59Z；状态 released；发布UTC 2026-11-10T14:34:26Z。审读版本 `0eb02d8c418eac6b489bc63883c993b2257dfac4`，观察UTC 2026-11-11T08:23:38.541Z，证据等级code_inspected，未独立复现。合并提交是发布提交的祖先，比较结果 ahead=86、behind=0。

阅读范围：[hindsight-integrations/hermes/__init__.py](https://github.com/vectorize-io/hindsight/blob/0eb02d8c418eac6b489bc63883c993b2257dfac4/hindsight-integrations/hermes/__init__.py)；[hindsight-integrations/hermes/tests/test_provider.py](https://github.com/vectorize-io/hindsight/blob/0eb02d8c418eac6b489bc63883c993b2257dfac4/hindsight-integrations/hermes/tests/test_provider.py)。

## 2026-11-12：重点变更核对

调整整理与反思提示，将不同时刻重复发生的事件分别记录，并标明观察记录中的历史状态。评测裁判也区分事实到达顺序与陈述时间。 依赖事件先后或当前状态的接入方，可将乱序输入和重复事件列入回归场景，待包含该修订的发行版确认后再评估升级。

Hindsight 的发布状态按本轮 Release 观测窗口判断。代码和提示词已核对，效果与模型差异未复现。

[PR](https://github.com/vectorize-io/hindsight/pull/6505) 合并UTC 2026-11-11T13:56:15Z；状态 merged_unreleased；发布UTC 未确认。审读版本 `6d9edd0d852c1a8f4161b302ce0ade4c83edd643`，观察UTC 2026-11-14T00:28:20.385Z，证据等级code_inspected，未独立复现。本轮 Release 增量观察至 2026-11-12T02:57:56.818Z，最新取得 v1.2.1 的发布时间早于该合并。固定 HEAD 对比包含该合并提交。

阅读范围：[hindsight-api-slim/hindsight_api/engine/consolidation/prompts.py](https://github.com/vectorize-io/hindsight/blob/6d9edd0d852c1a8f4161b302ce0ade4c83edd643/hindsight-api-slim/hindsight_api/engine/consolidation/prompts.py)；[hindsight-api-slim/hindsight_api/engine/reflect/prompts.py](https://github.com/vectorize-io/hindsight/blob/6d9edd0d852c1a8f4161b302ce0ade4c83edd643/hindsight-api-slim/hindsight_api/engine/reflect/prompts.py)；[hindsight-system-evals/hindsight_system_evals/consolidation.py](https://github.com/vectorize-io/hindsight/blob/6d9edd0d852c1a8f4161b302ce0ade4c83edd643/hindsight-system-evals/hindsight_system_evals/consolidation.py)。

## 2026-11-15：重点变更核对

知识库搜索将关键词命中与向量结果融合，并可返回候选来源、排序和 token 预算保留情况。 依赖知识库检索的应用可用多语言关键词样例检查排序，并在排查时开启 trace。

静态代码覆盖知识库搜索路径。关键词索引使用 PostgreSQL simple 配置，未复现多语言召回率或性能。

[PR](https://github.com/vectorize-io/hindsight/pull/6542) 合并UTC 2026-11-14T09:16:50Z；状态 merged_unreleased；发布UTC 未确认。审读版本 `5318be8ea572aa00ceae636c71c1d8d334f805b6`，观察UTC 2026-11-14T16:37:11.474Z，证据等级code_inspected，未独立复现。固定 HEAD 比较包含合并提交，原批次增量 Release 完整且没有在合并后发布的条目。

阅读范围：[hindsight-api-slim/hindsight_api/knowledge/service.py](https://github.com/vectorize-io/hindsight/blob/5318be8ea572aa00ceae636c71c1d8d334f805b6/hindsight-api-slim/hindsight_api/knowledge/service.py)；[hindsight-api-slim/hindsight_api/knowledge/store.py](https://github.com/vectorize-io/hindsight/blob/5318be8ea572aa00ceae636c71c1d8d334f805b6/hindsight-api-slim/hindsight_api/knowledge/store.py)；[hindsight-api-slim/hindsight_api/knowledge/routes.py](https://github.com/vectorize-io/hindsight/blob/5318be8ea572aa00ceae636c71c1d8d334f805b6/hindsight-api-slim/hindsight_api/knowledge/routes.py)。

## 2026-11-18：重点变更核对

增量追加文档省略 tags 时继承现有标签，避免文档及其存量记忆被意外清空标签。 使用 append 的调用方可关注后续版本；需要清除标签时，按文档标签 PATCH 语义处理。

引擎仅在未指定批次 document_tags、指定 document_id、且项目为 append 并省略 tags 时继承；读标签在写入前，并发标签 PATCH 仍可能被覆盖。

[PR](https://github.com/vectorize-io/hindsight/pull/6590) 合并UTC 2026-11-16T18:41:42Z；状态 merged_unreleased；发布UTC 未确认。审读版本 `42e58226385ecb3239e6b24d8ccef834d93b9032`，观察UTC 2026-11-17T16:13:23.503Z，证据等级code_inspected，未独立复现。本轮未核实覆盖该变更的发布包；固定源码已审读，未独立运行。

阅读范围：[hindsight-api-slim/hindsight_api/engine/memory_engine.py](https://github.com/vectorize-io/hindsight/blob/42e58226385ecb3239e6b24d8ccef834d93b9032/hindsight-api-slim/hindsight_api/engine/memory_engine.py)；[hindsight-system-tests/tests/test_12_append_document.py](https://github.com/vectorize-io/hindsight/blob/42e58226385ecb3239e6b24d8ccef834d93b9032/hindsight-system-tests/tests/test_12_append_document.py)。

## 2026-11-19：兼容性与可靠性修正

Hindsight 在 retain 已成功、完成事件 outbox 遭存储暂拒时增加有界重试。 区分记忆已写入与完成事件已交付；持续繁忙时仍需检查 outbox write failed 日志。

只在完成事件回调事务抛出 StoreWriteUnavailable 时重试该事务，固定上限5次；等待时已释放连接，退避从0.5–1秒随机间隔倍增。它不重新执行已成功的 retain。其他异常进入外层错误记录；五次仍失败时 retain 仍报告成功，事件可能缺失。不能把它解释为数据与通知的原子事务或无条件 exactly-once 保证。

审读完整两文件 PR 差异及已取回的完整测试，核对 _run_retain_execution、回调事务、常量和最终失败分支。memory_engine.py 为1276781字节，Contents 响应 encoding=none，未取得整文件正文；没有把它算作整文件审读。

[PR](https://github.com/vectorize-io/hindsight/pull/6625) 合并UTC 2026-11-18T09:03:11Z；审读材料观察UTC 2026-11-19T06:25:17.851Z。固定观察 HEAD `522f82bff163720290ab6b56f1aa41e55cf83b70`，证据等级 code_inspected（上述有界范围），未独立运行；发行包含关系未确认。

阅读范围：[hindsight-api-slim/tests/test_retain_outbox_session.py](https://github.com/vectorize-io/hindsight/blob/522f82bff163720290ab6b56f1aa41e55cf83b70/hindsight-api-slim/tests/test_retain_outbox_session.py)；[hindsight-api-slim/hindsight_api/config.py](https://github.com/vectorize-io/hindsight/blob/522f82bff163720290ab6b56f1aa41e55cf83b70/hindsight-api-slim/hindsight_api/config.py)。

## 2026-11-20｜重复 retain 沿用 bank 默认 observation scope

请求未指定 observation_scopes 时，四处保留事实的重标记调用改用 bank 默认值。

状态：已发布 v1.2.2；tag 含合并提交。

### vectorize-io/hindsight #6694

仅当请求值是 None 才回退，显式空列表也会保留，不把它当缺省。全局默认 default_observation_scopes 为 None，可通过 HINDSIGHT_API_DEFAULT_OBSERVATION_SCOPES 或 bank 配置提供；没有默认值的 bank 不因此自动变 shared。已读 orchestrator、fact_storage 的委托与级联入口、配置和上游测试差异，未逐个检查存储后端。核对相同文本及部分改动文本再次写入时保留事实的 scope，不能把本次静读当成实际合并结果验收。

合并 UTC 2026-11-19T14:09:03Z；PR观察 UTC 2026-11-19T16:34:43.041Z；固定合并提交 `79f7e56d6f9c5e86bafec00f98f031ce19316672`。证据等级 `code_inspected`（有界静读）；未运行上游代码或测试。

[PR](https://github.com/vectorize-io/hindsight/pull/6694)；[hindsight-api-slim/hindsight_api/engine/retain/orchestrator.py](https://github.com/vectorize-io/hindsight/blob/79f7e56d6f9c5e86bafec00f98f031ce19316672/hindsight-api-slim/hindsight_api/engine/retain/orchestrator.py)（blob `eac5fefcc5861e4c48fbb98cb86a4c6f07af1240`）；[hindsight-api-slim/hindsight_api/engine/retain/fact_storage.py](https://github.com/vectorize-io/hindsight/blob/79f7e56d6f9c5e86bafec00f98f031ce19316672/hindsight-api-slim/hindsight_api/engine/retain/fact_storage.py)（blob `43271c311fbb64b79fc4c95832787f92aa8888af`）；[hindsight-api-slim/hindsight_api/config.py](https://github.com/vectorize-io/hindsight/blob/79f7e56d6f9c5e86bafec00f98f031ce19316672/hindsight-api-slim/hindsight_api/config.py)（blob `5f8549b1856ebe9c3783c33c347f5ab07c463b42`）

[发行](https://github.com/vectorize-io/hindsight/releases/tag/v1.2.2)：tag 解至 `b4b4652949d5a8c3ac3fe9fa572c99c74ecb2b9c`，沿已返回 compare 的实际 parents 可达本项合并提交。此为源码包含关系，不证明构建资产或运行效果。

来源批次 `20261119T160540Z-local`；[本轮日期稿](../reports/briefs/20261119T160540Z-local.md)。

## 2026-11-21｜LLM 槽位按租户及 bank 轮转

同一 worker 满载时，LLM 槽位按租户、bank 轮转，bank 内优先队列较短的文档并定期服务最早等待者。 已合并，v1.2.3 未包含。

全局槽位默认 32，由 HINDSIGHT_API_LLM_MAX_CONCURRENT 控制，并保留各操作的可选上限。waiter 按当前 schema、trace 或请求 bank、调用元数据 document_id 分组。bank 内每第四次出队选最早等待文档，其余选等待调用最少的文档。前台队列先于后台，持续高前台负载仍可让后台等待。取消请求会移除票据，已经取得槽位的取消请求会交还槽位。未测实际延迟。

合并时间 2026-11-20T14:43:46Z，观测时间 2026-11-20T16:05:24.561Z，合并提交 7f225b52134497fb02677f1950cd103ebc780226。在 2026-11-20T16:05:25.679Z 取得全部 6 个 PR 文件条目，按相关入口做静态审读。 v1.2.3 注释标签经对象 ccd998adf0541904e3d9575037000ebfd161d6df 解到 bd230e8bb40e768bf69f266f1dd3c9ae03e22fe3。该提交位于本项合并的父链上，标签源码早于此改动。

[PR 与完整文件列表](https://github.com/vectorize-io/hindsight/pull/6742) · [_cross_loop.py](https://github.com/vectorize-io/hindsight/blob/7f225b52134497fb02677f1950cd103ebc780226/hindsight-api-slim/hindsight_api/_cross_loop.py) · [llm_wrapper.py](https://github.com/vectorize-io/hindsight/blob/7f225b52134497fb02677f1950cd103ebc780226/hindsight-api-slim/hindsight_api/engine/llm_wrapper.py) · [config.py](https://github.com/vectorize-io/hindsight/blob/7f225b52134497fb02677f1950cd103ebc780226/hindsight-api-slim/hindsight_api/config.py) · [test_llm_per_op_concurrency.py](https://github.com/vectorize-io/hindsight/blob/7f225b52134497fb02677f1950cd103ebc780226/hindsight-api-slim/tests/test_llm_per_op_concurrency.py) · [补充来源 1](https://github.com/vectorize-io/hindsight/releases/tag/v1.2.3)

[本轮日期稿](../reports/briefs/20261120T160119Z-local.md)。

## 2026-11-23

共享 PDF 进程池退出后，受影响的其他渲染调用可在独立进程重试一次。 已合并，未确认随包发布。

知识库 PDF 路径使用两个共享 worker，单次调用默认上限 180 秒。直接超时的调用抛出 MediaError 并关闭对应进程池。其他调用若收到 BrokenProcessPool 或 concurrent.futures.CancelledError 会各自在独立进程重试一次。独立重试若超时或再次崩溃仍报 MediaError。该分支处理进程池故障导致的取消。

合并于 2026-11-21T12:20:30Z，观测于 2026-11-22T16:24:28.300Z。合并提交 62a03bfc96f175e9ac155acc72f292bed9ac4449，PR 文件列表完整（2 个文件）。 证据等级 code_inspected。 [PR #6757](https://github.com/vectorize-io/hindsight/pull/6757) · [media.py](https://github.com/vectorize-io/hindsight/blob/62a03bfc96f175e9ac155acc72f292bed9ac4449/hindsight-api-slim/hindsight_api/knowledge/media.py) · [test_knowledge_banks.py](https://github.com/vectorize-io/hindsight/blob/62a03bfc96f175e9ac155acc72f292bed9ac4449/hindsight-api-slim/tests/test_knowledge_banks.py) · [本次简报](../reports/briefs/20261122T162043Z-local.md)

## 2026-11-24

异步单文档替换重试时，若同一文档已有后提交且已完成的同类任务，会跳过旧写入。 异步处理器在批量写入前检查 `operation_id`，且待处理内容不得含 `append`。检查限定在同一 memory bank、同一单文档 `serialization_key` 和同一操作类型，只考虑已完成任务，按创建时间和操作 ID 判断先后。命中时记录 `result_metadata.superseded_by` 并正常结束，旧内容不再写入。多文档任务缺少该序列键，其余写入继续走常规路径。

按固定 Contents 返回的 blob SHA 取得完整实现，并用实际字节核对；原观测的 Release 未确认包含关系。 提交记录日期 2026-11-23T12:49:13Z，来源读取于 2026-11-24T09:40:15.821Z。证据等级 `code_inspected`。

[固定提交](https://github.com/vectorize-io/hindsight/commit/bae002db25cf4b2ce996b85a959c9a78376d9ab0) · [处理器入口](https://github.com/vectorize-io/hindsight/blob/bae002db25cf4b2ce996b85a959c9a78376d9ab0/hindsight-api-slim/hindsight_api/engine/memory_engine.py#L4563-L4595) · [任务先后判定](https://github.com/vectorize-io/hindsight/blob/bae002db25cf4b2ce996b85a959c9a78376d9ab0/hindsight-api-slim/hindsight_api/engine/memory_engine.py#L23671-L23703) · [测试源码](https://github.com/vectorize-io/hindsight/blob/bae002db25cf4b2ce996b85a959c9a78376d9ab0/hindsight-api-slim/tests/test_retain_stale_replace_retry.py#L49-L90)

## 2026-11-25 | v1.3.0 Knowledge Banks

Knowledge Banks 支持文件上传、文本摄取与片段检索，并区分知识库读写的操作校验。

v1.3.0 标签解析到固定发行提交。`HINDSIGHT_API_ENABLE_KB` 默认开启，关闭后路由返回 404。文本默认同步摄取，异步选项返回 202。服务使用租户认证，部署了操作验证器才执行知识库专用读写校验。配置写入由服务端另一个开关约束。向量相关路径首次准备需要嵌入器维度。

[一手来源](https://github.com/vectorize-io/hindsight/releases/tag/v1.3.0)

- [路由开关](https://github.com/vectorize-io/hindsight/blob/937886199e0e3443f41f4d8180a16b12cc95c547/hindsight-api-slim/hindsight_api/knowledge/routes.py#L553-L590)
- [文本摄取](https://github.com/vectorize-io/hindsight/blob/937886199e0e3443f41f4d8180a16b12cc95c547/hindsight-api-slim/hindsight_api/knowledge/routes.py#L779-L812)
- [配置默认值](https://github.com/vectorize-io/hindsight/blob/937886199e0e3443f41f4d8180a16b12cc95c547/hindsight-api-slim/hindsight_api/config.py#L2200)
- [服务读写校验](https://github.com/vectorize-io/hindsight/blob/937886199e0e3443f41f4d8180a16b12cc95c547/hindsight-api-slim/hindsight_api/knowledge/service.py#L738-L805)

观测时间：2026-11-24T16:16:14.834Z。证据等级为 `code_inspected`。

### 2026-11-26 · Coding Agents 集成在默认 Hindsight Cloud 地址缺少 API token 时关闭记忆

已合并，发行包含关系待核实。配置先应用环境和文件层，再按路径及 bank 覆盖值解析。只有最终使用默认 Hindsight Cloud 地址且没有 token 时，才触发这条关闭规则。自托管地址不受该地址判断影响。Stop hook 在解析 bank 后读取关闭状态并提前退出，不进入远端写入路径。

证据等级 `code_inspected`。变更或发行 UTC 2026-11-25T10:27:39Z，源码观测截至 2026-11-25T16:06:05.027Z。本轮未做独立运行。 [变更记录](https://github.com/vectorize-io/hindsight/commit/e611e8b114576b33069e40ca665f50612eea91c2) · [配置合并与关闭判定](https://github.com/vectorize-io/hindsight/blob/61c01ecbec8026858feac51caf5a818741cdbf42/hindsight-integrations/coding-agents/src/core/config.ts#L896-L932) · [Stop hook 写入门禁](https://github.com/vectorize-io/hindsight/blob/61c01ecbec8026858feac51caf5a818741cdbf42/hindsight-integrations/coding-agents/src/core/retain-hook.ts#L224-L235)

### 2026-11-27 · Coding Agents 可在后续会话补写失败的会话记录

已合并，发行包含关系待核实。启用会话保留且本次 Stop hook 有客户端时，它先处理当前会话，再尝试重放同一宿主中留下待补写游标的其他会话。候选须空闲至少 30 分钟且不超过 3 天，原 transcript 仍须存在，并受宿主时间预算及目标 bank 配置约束。补写再次失败会保留待办，等后续 Stop hook 处理。

变更或发行 UTC 2026-11-26T11:31:35Z，固定来源观测截至 2026-11-26T16:37:57.747Z。证据等级 `code_inspected`。

[变更记录](https://github.com/vectorize-io/hindsight/commit/cd69d2553b5c2d24aae8899f8dcae57849ae2687) · [候选、配置和重放](https://github.com/vectorize-io/hindsight/blob/cd69d2553b5c2d24aae8899f8dcae57849ae2687/hindsight-integrations/coding-agents/src/core/retain-hook.ts#L187-L268) · [Stop hook 接入](https://github.com/vectorize-io/hindsight/blob/cd69d2553b5c2d24aae8899f8dcae57849ae2687/hindsight-integrations/coding-agents/src/core/retain-hook.ts#L319-L374) · [游标回退条件](https://github.com/vectorize-io/hindsight/blob/cd69d2553b5c2d24aae8899f8dcae57849ae2687/hindsight-integrations/coding-agents/src/core/retain-cursor.ts#L22-L87) · [本轮简报](../reports/briefs/20261126T163301Z-local.md)

### 2026-11-28 · Coding Agents 会话启动可载入指定记忆页

已合并，发行包含关系待核实。`sessionContext` 默认为空，配置后按列出的顺序插入页面正文或 mental model 内容。会话启动钩子在客户端支持读取、且当前步骤可以附加上下文时执行，OpenCode 共用的持久运行入口在第一轮注入。单条读取带 5 秒超时参数，失败或为空会记录警告并略过该条。

提交时间 2026-11-27T13:56:37Z，本项最后一条来源回执 2026-11-27T16:02:49.415Z，证据等级 `code_inspected`。

[合并记录](https://github.com/vectorize-io/hindsight/commit/2ae5fbe2ab0e1771db23c3bb04155cdb7471484e) · [引用解析和读取](https://github.com/vectorize-io/hindsight/blob/2ae5fbe2ab0e1771db23c3bb04155cdb7471484e/hindsight-integrations/coding-agents/src/core/session-context.ts#L15-L80) · [启动钩子](https://github.com/vectorize-io/hindsight/blob/2ae5fbe2ab0e1771db23c3bb04155cdb7471484e/hindsight-integrations/coding-agents/src/core/session-start.ts#L438-L445) · [持久运行入口](https://github.com/vectorize-io/hindsight/blob/2ae5fbe2ab0e1771db23c3bb04155cdb7471484e/hindsight-integrations/coding-agents/src/core/runtime.ts#L243-L249) · [本轮简报](../reports/briefs/20261127T155901Z-local.md)

## 2026-11-29｜Coding Agents v0.9.0 标签核对

已剥离 `integrations/coding-agents/v0.9.0` 的注释标签，指向 `bd3ecdde448909a1b8af02a69c81618991a4c3f3`。固定版本的会话启动入口会读取配置的指定页面和 mental model。客户端须实现相应的读取方法，单条失败或为空时略过。该源码树也包含真实 Claude Code 系统评测，使用两套隔离工作目录与同一 bank 来判读回答和代码差异。用例限定 macOS 和可用 Claude Code，本轮未执行评测。标签时间为 2026-11-27T17:17:00Z，剥离回执时间为 2026-11-28T16:07:33.505Z。证据等级为 `code_inspected`。软件包分发待核实。

[标签](https://github.com/vectorize-io/hindsight/tree/integrations/coding-agents/v0.9.0) · [会话启动](https://github.com/vectorize-io/hindsight/blob/bd3ecdde448909a1b8af02a69c81618991a4c3f3/hindsight-integrations/coding-agents/src/core/session-start.ts#L438-L445) · [系统评测](https://github.com/vectorize-io/hindsight/blob/bd3ecdde448909a1b8af02a69c81618991a4c3f3/hindsight-system-evals/evals/coding_agents/test_coding_agents.py#L243-L281)

## 2026-12-02｜仓库迁移

GitHub 于 2026-12-01T16:05:49.795Z 通过原登记地址回传规范名称 `hindsightai/hindsight`。稳定仓库 ID 为 1086419061，保留原项目卡入口和历史观测。实际迁移时间未核实。[GitHub 仓库元数据](https://api.github.com/repos/hindsightai/hindsight)

## 2026-12-03｜v1.3.1 的供应商故障处理

Hindsight 在整理批次缩小到单条事实后，将持续遇到的暂时性错误（例如超时或 HTTP 503）纳入该事实的故障计数。计数低于阈值时保留待整理状态，由 worker 延时重排。达到阈值时，该事实进入失败处理，其余事实可继续。`HINDSIGHT_API_CONSOLIDATION_MAX_OUTAGE_RETRIES` 默认是 5。快速重试在 30 分钟的计数间隔内不会逐次消耗阈值。

供应商故障延后整理的改动于 2026-12-01T18:30:52Z 合入。v1.3.1 于 2026-12-02T14:51:08Z 发布，注释标签剥离至 `931ace5ed911be6e988ed388f115823eb25109f6`，标签源码已包含按事实计数的实现。固定源码观测截至 2026-12-02T16:04:10.163Z。证据等级 `code_inspected`。[合入提交](https://github.com/hindsightai/hindsight/commit/da27ef6c55f486c274d56efd8a26b81c6d052659) · [单条故障判定](https://github.com/hindsightai/hindsight/blob/931ace5ed911be6e988ed388f115823eb25109f6/hindsight-api-slim/hindsight_api/engine/consolidation/consolidator.py#L4335-L4350) · [计数和失败分支](https://github.com/hindsightai/hindsight/blob/931ace5ed911be6e988ed388f115823eb25109f6/hindsight-api-slim/hindsight_api/engine/consolidation/consolidator.py#L2942-L2968) · [配置默认值](https://github.com/hindsightai/hindsight/blob/931ace5ed911be6e988ed388f115823eb25109f6/hindsight-api-slim/hindsight_api/config.py#L2253-L2255) · [任务重新排队](https://github.com/hindsightai/hindsight/blob/931ace5ed911be6e988ed388f115823eb25109f6/hindsight-api-slim/hindsight_api/engine/memory_engine.py#L5515-L5566)。

[本轮简报](../reports/briefs/20261202T155708Z-local.md)

## 2026-12-04｜文档追加仅重切尾块

默认分支已包含本项变化，发行包含关系待核实。Hindsight 的 `update_mode="append"` 要求 `document_id` 和文档原文存储。增量路径核对存量块序号、内容哈希及文档尾部。核对通过时保留前序块，只重切尾块及追加文本。核对失败时走普通重切逻辑。并发冲突会触发重新读取和尝试，达到重试上限后报错。 PostgreSQL 路径在校验时读取旧尾块及其相邻块，文档由存储扩展接管时读取整组。

追加修复于 2026-12-03T14:40:03Z 合入，固定源码观测截至 2026-12-03T16:05:11.972Z，证据 `code_inspected`。[合入提交](https://github.com/hindsightai/hindsight/commit/d8d03e044ce172437dfa99079791947adc7781b4) · [入口检查](https://github.com/hindsightai/hindsight/blob/d8d03e044ce172437dfa99079791947adc7781b4/hindsight-api-slim/hindsight_api/engine/memory_engine.py#L24448-L24468) · [尾块重切](https://github.com/hindsightai/hindsight/blob/d8d03e044ce172437dfa99079791947adc7781b4/hindsight-api-slim/hindsight_api/engine/retain/orchestrator.py#L5088-L5135) · [回退](https://github.com/hindsightai/hindsight/blob/d8d03e044ce172437dfa99079791947adc7781b4/hindsight-api-slim/hindsight_api/engine/retain/orchestrator.py#L4196-L4242) · [并发处理](https://github.com/hindsightai/hindsight/blob/d8d03e044ce172437dfa99079791947adc7781b4/hindsight-api-slim/hindsight_api/engine/memory_engine.py#L8581-L8616)。

## 2026-12-05｜Reflect 提示与调用提供的召回工具一致

Hindsight 将 `include_recall` 同时传给 Reflect 的工具表和提示生成器。关闭该选项时，提示按可用范围指向 observation 或 mental model 检索，工具描述也会去掉要求调用 `recall` 的句子。该修复适用于本次调用不提供原始事实召回的场景。

于 2026-12-04T09:39:38Z 合入，固定源码观测截至 2026-12-04T17:26:31.787Z，证据 `code_inspected`。[提交](https://github.com/hindsightai/hindsight/commit/4b8dfb644c7ec568645fa58878c8b78424276189) · [调用入口](https://github.com/hindsightai/hindsight/blob/4b8dfb644c7ec568645fa58878c8b78424276189/hindsight-api-slim/hindsight_api/engine/reflect/agent.py#L674-L703) · [提示选择](https://github.com/hindsightai/hindsight/blob/4b8dfb644c7ec568645fa58878c8b78424276189/hindsight-api-slim/hindsight_api/engine/reflect/prompts.py#L244-L257) · [工具表](https://github.com/hindsightai/hindsight/blob/4b8dfb644c7ec568645fa58878c8b78424276189/hindsight-api-slim/hindsight_api/engine/reflect/tools_schema.py#L470-L483)。

[本轮简报](../reports/briefs/20261204T171935Z-local.md)

## 2026-12-09 · 时间窗召回

PostgreSQL 的时序召回在查询得到时间窗且该分支启用时计算这一分数。窗内任意时刻得 1 分，窗外从最近边界线性衰减，到半个窗长降至 0。无日期的种子和邻居分别保留 0.5 和 0.3 的回退分，邻居最终时序分还会考虑传播分。

- Hindsight · `code_inspected` · 合入 2026-12-08 10:42:54 UTC，源码观测 2026-12-08 16:08:16 至 16:10:43 UTC。 [调用入口](https://github.com/hindsightai/hindsight/blob/3685ffa086bd806a5ca9423961a6db782da72707/hindsight-api-slim/hindsight_api/engine/memory_engine.py#L10486) · [距离函数](https://github.com/hindsightai/hindsight/blob/3685ffa086bd806a5ca9423961a6db782da72707/hindsight-api-slim/hindsight_api/engine/memories/pg/recall.py#L330) · [回归用例](https://github.com/hindsightai/hindsight/blob/3685ffa086bd806a5ca9423961a6db782da72707/hindsight-api-slim/tests/test_temporal_window_proximity.py)

### 2026-12-10 · 事实提取提示标注分块在原文档中的位置

Hindsight 的实时和批量 LLM 提取都在提示中使用分块位置。普通分块按各自文档标为 i/n，追加沿用文档中的既有位置。超大文档分片处理时继续编号，文档总块数未计算时只显示当前块位置。

Hindsight · code_inspected · 合入 2026-12-09T11:13:37Z，补充证据观测 2026-12-09T16:01:42.018Z 至 2026-12-09T16:01:45.733Z。 [合入提交](https://github.com/hindsightai/hindsight/commit/cda8717eafedc6d15b21d83df00055515466399a) · [流式编号](https://github.com/hindsightai/hindsight/blob/cda8717eafedc6d15b21d83df00055515466399a/hindsight-api-slim/hindsight_api/engine/retain/orchestrator.py#L3046) · [追加编号](https://github.com/hindsightai/hindsight/blob/cda8717eafedc6d15b21d83df00055515466399a/hindsight-api-slim/hindsight_api/engine/retain/orchestrator.py#L5206) · [提示格式](https://github.com/hindsightai/hindsight/blob/cda8717eafedc6d15b21d83df00055515466399a/hindsight-api-slim/hindsight_api/engine/retain/fact_extraction.py#L2061) · [批量请求](https://github.com/hindsightai/hindsight/blob/cda8717eafedc6d15b21d83df00055515466399a/hindsight-api-slim/hindsight_api/engine/retain/fact_extraction.py#L3317) · [回归用例](https://github.com/hindsightai/hindsight/blob/cda8717eafedc6d15b21d83df00055515466399a/hindsight-api-slim/tests/test_chunk_position_label.py)

## 2026-12-12 · Hindsight v1.3.2 Reflect 提示词前缀

Reflect 多轮工具调用在使用提示词传入 JSON Schema 的提供商上，将每轮变化的 Schema 追加到末尾的文本用户消息，保留前面的共享提示词。缺少工具轮上下文或末条消息不符合条件时，仍沿用系统提示词分支。LiteLLM 的提示词 Schema 模式默认关闭，其 Claude 前缀缓存能力则默认按模型名识别，可由 `HINDSIGHT_API_LLM_LITELLM_PROMPT_CACHE` 覆盖。实际缓存命中取决于提供商与输入，尚未测量。

- 证据等级为 code_inspected。事件时间 2026-12-10T17:25:53Z，证据观测截至 2026-12-11T16:09:08.051Z。[发行记录](https://github.com/hindsightai/hindsight/releases/tag/v1.3.2) · [轮内 Schema 条件](https://github.com/hindsightai/hindsight/blob/a37f1f3bc7541195ffbb1492b34d957198475698/hindsight-api-slim/hindsight_api/engine/providers/tools_via_schema.py#L332) · [OpenAI 兼容分支](https://github.com/hindsightai/hindsight/blob/a37f1f3bc7541195ffbb1492b34d957198475698/hindsight-api-slim/hindsight_api/engine/providers/openai_compatible_llm.py#L1444) · [LiteLLM 分支](https://github.com/hindsightai/hindsight/blob/a37f1f3bc7541195ffbb1492b34d957198475698/hindsight-api-slim/hindsight_api/engine/providers/litellm_llm.py#L319) · [tag 指向](https://api.github.com/repos/hindsightai/hindsight/git/tags/b059843e13eb3fc4af5352d2bb03c2d1399e0bf2)
- [当轮简报](../reports/briefs/20261211T160331Z-local.md)
