# letta-ai/letta-code

带有身份和持久记忆的有状态 Agent harness，用于组织 Agent 运行与工作流。

## 记忆机制

上游介绍 memory blocks、消息搜索、MemFS 的 Git 跟踪及周期性整理，允许上下文与技能随运行变化。

## 部署和依赖

CLI 可配置自己的模型连接；Cloud 的状态存储和远程计算是另一个部署边界。子 Agent 生命周期管理属于 harness 可靠性而非新的记忆算法。

## 登记信息

| 字段 | 登记记录 |
| --- | --- |
| 状态 | tracked / engineering |
| 分类 | stateful_agent, coding_agent |
| 首次发现（UTC） | 2026-09-16T06:31:26Z |
| 记录的 HEAD | `5dea67021b99810707ff753db35e4534f70ff1fd` |
| HEAD 观察（UTC） | 2026-10-28T03:35:53.634Z |
| 许可证 | GitHub API 识别为 Apache-2.0；未作法律审查 |
| 证据等级 | 固定版本提交为 code_inspected；最近 Release 为 upstream_statement；未运行上游代码 |

## 已检查的版本证据

- [v0.32.12](https://github.com/letta-ai/letta-code/releases/tag/v0.32.12) 于 2026-09-16T19:11:27Z 发布；Release 说明包含向 subagent 转发 Desktop credentials、Cloud deployment interruption 恢复、teleport/slack/CI 等修复。
- [`41f2e7a`](https://github.com/letta-ai/letta-code/commit/41f2e7abc7ca06be7413db5e6cbfe273ec2fcab3)：停止 subagent 时从“只杀 launcher”改为终止完整进程树；POSIX 使用独立进程组并支持强制升级，Windows 使用 `taskkill /t /f`，`task_stop` 等待实际清理完成后再结束状态。

## 证据边界

[已检查实现版本](https://github.com/letta-ai/letta-code/tree/435e2cfbad64c2b5aa95482130b0c52fecf122f2)。v0.32.12 为上游发布声明；进程树清理为 commit/diff 级代码检查。没有执行上游 Agent、Cloud 服务或宿主集成测试。

## 最近核实的发布

v0.34.14 改进本地 transcript 的有界恢复和流式 JSONL 读取，遵守 memfs:false；同时修复子进程 OOM 误结束父子代理以及 Cloud 子代理 sandbox 选择。

上游还声明调整 Claude Code/Codex 子代理的权限运行方式；该行为需要部署者核对，本仓库未验证其隔离或权限效果。这里只记录 Release 声明。

[v0.34.14 官方 Release](https://github.com/letta-ai/letta-code/releases/tag/v0.34.14)；发布（UTC）：2026-10-14T04:52:03Z；观察（UTC）：2026-10-15T04:56:26Z；此段证据等级：`upstream_statement`。

## 最近检查的实现与发布状态

Workflow worker 可继承可解析的全局 mod 工具；显式 allowedTools 中未知工具或 agent-scoped 工具会报错，避免静默得到零工具 worker。代码区分全局工具与仅属于父 Agent 的工具，未独立运行该工作流。

状态：`released`；版本 `v0.34.15`。[PR #5078](https://github.com/letta-ai/letta-code/pull/5078)，合并 commit `5333d2060f0719882d622d0f05b1c9feffc987b8`；事件（UTC）2026-10-14T18:06:21Z，观察（UTC）2026-10-15T08:50:08Z。证据等级：`code_inspected`；未运行上游。

[实现 1](https://github.com/letta-ai/letta-code/blob/cc4654acc3b424a68c385bce0fe0c00edaad5d7e/src/tools/workflow/sdk-spawner.ts) · [实现 2](https://github.com/letta-ai/letta-code/blob/cc4654acc3b424a68c385bce0fe0c00edaad5d7e/src/tools/impl/workflow.ts)

Release 增量已覆盖到上次成功采集位置；这不代表全部历史发布已收集，也不代表已独立验证上游测试。

正式发布证据：[v0.34.15](https://github.com/letta-ai/letta-code/releases/tag/v0.34.15)；发布（UTC）：2026-10-15T05:10:26Z。

## 2026-10-19 版本追踪：v0.34.16

- 上游发布远程子代理 steer/resume/stop、主 Agent vault 继承、无客户端订阅的计划轮次续跑与 Codex WebSocket 错误重试。适用于依赖跨进程/远端记忆状态的工作流，未独立运行验证。
- 状态：已发布；[v0.34.16](https://github.com/letta-ai/letta-code/releases/tag/v0.34.16)，2026-10-16T21:45:24Z；证据等级 `upstream_statement`。

## 2026-10-20 版本追踪：v0.34.17 / v0.34.18

- v0.34.17：避免对不减少上下文的压缩反复执行；恢复数据读取失败时不再当作无待审批；Reflection 对齐 MemFS v2。
- v0.34.18：新增维护 core/deferred memory Skills，工作流 `agent()` 可以传 Skills；改善共享记忆 mount 的浅复制和本地/监听器之间的对话 worker 恢复。
- 状态：两版均有正式 Release。只核实上游发布说明，未运行测试，不能推出回忆质量、性能或成本收益。
- 来源：[v0.34.17](https://github.com/letta-ai/letta-code/releases/tag/v0.34.17)（2026-10-18T22:58:47Z）、[v0.34.18](https://github.com/letta-ai/letta-code/releases/tag/v0.34.18)（2026-10-19T21:02:20Z）；证据等级 `upstream_statement`。
## 2026-10-24 新 Release：v0.34.21

- v0.34.21（2026-10-22T19:02:59Z）发布：MCP originator token 跨 queued turns 隔离并传递到 tool-run，修复远程子代理抢占父 runtime、BYOK 同名连接辨识和分页记录 ID。影响多租户 MCP 来源隔离与子代理状态归属；需检查升级后的授权链路和宿主版本，未独立执行。
- 证据：[官方 Release](https://github.com/letta-ai/letta-code/releases/tag/v0.34.21)；事件时间按 Release UTC，观测时间 2026-10-23T18:48:24.635Z；等级 `upstream_statement`，未独立复现。
- 本轮默认分支 HEAD：`6c8b08fedfb6f3fb437163ede8320a387151693f`（2026-10-23T18:48:24.635Z）；仅为最新采样，不表示全部 HEAD 变更已逐项审查。

## 2026-10-24：listener 审批与轮次上限

- 静态阅读 `src/websocket/listener/turn-max-turns.ts`：达到 max_turns 后以 max_steps 结束；requires_approval 场景的待审批工具调用加入拒绝队列。适用于依赖步数限制和审批边界的 listener 部署。
- [固定实现](https://github.com/letta-ai/letta-code/blob/75d7921f1666b92b4a82acca64e5ef09001c1eb3/src/websocket/listener/turn-max-turns.ts)；[发布对照](https://github.com/letta-ai/letta-code/compare/v0.34.21...75d7921f1666b92b4a82acca64e5ef09001c1eb3) 包含提交 `a9a8bbea19fa1b16860339f917220a1200a1ccc2`。状态：已合入主分支，尚未进入本轮观测的最新 Release v0.34.21。
- 证据等级 `code_inspected`，只针对上述补丁；未运行上游，不能推断完整审批隔离或生产效果。其他范围未全部审查，保留待办。观察 UTC 2026-10-24T08:10:43.245Z。

## 2026-10-25：v0.34.24 已发布

官方 Release 列出 listener 队列输入再次随下一次模型请求发送、非 TTY spinner 修复与无用队列类型清理。已读选定 queue、originator-scope、turn-finalizer 差异，未验证完整权限隔离与宿主行为。此前记录的 max_turns 修复也在此次 Release 的 #5190 清单中，发布状态由此前未发布推进为已发布。

来源：[v0.34.24 Release](https://github.com/letta-ai/letta-code/releases/tag/v0.34.24)（UTC 2026-10-25T05:39:26Z）、[固定差异](https://github.com/letta-ai/letta-code/compare/75d7921f1666b92b4a82acca64e5ef09001c1eb3...6f4e4886caa0934341eea75c306fc0364509218e)。Release 描述为 upstream_statement；选定补丁为 code_inspected；未运行上游。升级者应按部署版本核对队列与审批恢复，不从静态差异推断运行保障。

本轮观察 UTC：2026-10-25T06:03:10.405Z；本轮 Release 增量已覆盖旧成功水位，不表示穷尽历史。

## 2026-10-27：反思配置接口 404 兼容

retrieveReflectionConfig 仅对 APIError 404 返回 null，其他错误继续抛出，避免把未提供反思配置接口的服务端视为已接管配置；不代表任意服务端故障都能回退。选定修复在 v0.34.24 之后。

状态：`merged_unreleased`；证据等级 `code_inspected`。这是选定实现和一手发布材料的检查，未运行上游或独立验证效果。

<details markdown="1">
<summary>本次证据与时间</summary>

- [一手来源](https://github.com/letta-ai/letta-code/commit/1d63f9eba75ad7de94b9befa7a9da5ddd0eb08be)；来源版本 `1d63f9eba75ad7de94b9befa7a9da5ddd0eb08be`。
- 事件 UTC 2026-10-25T17:44:50Z；观察 UTC 2026-10-26T16:15:39.939Z。
- 已读范围：`src/agent/reflection-runs.ts`。
- 记录的默认分支 HEAD：`1fb6ea4d30942ef9220b096ba7f4185f18184fc1`，采样 UTC 2026-10-26T16:12:11.147Z；不是实时最新版本，也不表示其他提交已经逐项审查。

</details>

## 2026-10-28：v0.34.26 调整本地历史读取

完整历史按 JSONL 流式读取；不在当前上下文中的图片内容在内存里替换为短占位符，原 messages.jsonl 不重写，空上下文 ID 列表保留所有图片。Release 也列入上一轮的反思配置404兼容修复。图片密集长会话的内存影响未测量。

状态：`released`；选定实现为 `code_inspected`，发布声明为 `upstream_statement`；未运行上游或独立验证效果。

<details markdown="1">
<summary>本次证据与时间</summary>

- [一手来源](https://github.com/letta-ai/letta-code/releases/tag/v0.34.26)；来源版本 `a3f7ee2d90732d36fd35c4baf97156d50f128987`。
- 事件 UTC 2026-10-28T02:48:19Z；观察 UTC 2026-10-28T03:44:33.759Z。
- 已读范围：[src/backend/local/local-transcript-history.ts](https://github.com/letta-ai/letta-code/blob/a3f7ee2d90732d36fd35c4baf97156d50f128987/src/backend/local/local-transcript-history.ts)。
- 默认分支记录为 `5dea67021b99810707ff753db35e4534f70ff1fd`，采样 UTC 2026-10-28T03:35:53.634Z；其余差异未全部审查，历史记录保留。

</details>

## 2026-10-29：v0.34.29 重点核对

临时断线重连后，以原 request_id 重发仍待响应的外部工具请求；当前连接已发送的请求会跳过，失效或取消的所属回合会拒绝重发。 使用外部工具的部署应核对服务端按 request_id 去重。默认总等待仍为5分钟，工具可覆盖超时；超时后远端结果未知，写操作重试前先核对目标。

[合并 PR](https://github.com/letta-ai/letta-code/pull/5309)；[Release](https://github.com/letta-ai/letta-code/releases/tag/v0.34.29)。合并 UTC 2026-10-29T04:57:21Z；发布 UTC 2026-10-29T05:59:38Z；观察 UTC 2026-10-29T07:26:10.343Z。证据等级 code_inspected，仅静态阅读 [src/websocket/listener/external-tools.ts](https://github.com/letta-ai/letta-code/blob/2cc372d61a7ea7363f48229dc3c52752347cfd6d/src/websocket/listener/external-tools.ts)、[src/websocket/listener/lifecycle.ts](https://github.com/letta-ai/letta-code/blob/2cc372d61a7ea7363f48229dc3c52752347cfd6d/src/websocket/listener/lifecycle.ts)；未独立复现。

## 2026-10-30：v0.34.31 重点核对

活动中的队列 pump 不再被当作等待输入，保留队列回合在下一工具返回或回合结束边界进行活动 Teleport 移交的路径。 使用队列输入与 Teleport 的部署应验证移交边界及消息通道是否延续。上游给出了回归测试说明，但明确表示实际 Cloud E2E 仍需重跑；本轮没有执行上游测试。

[合并 PR](https://github.com/letta-ai/letta-code/pull/5361)；[Release](https://github.com/letta-ai/letta-code/releases/tag/v0.34.31)。合并 UTC 2026-10-29T08:05:04Z；发布 UTC 2026-10-29T08:34:18Z；观察 UTC 2026-10-29T19:18:28.621Z。证据等级 code_inspected，静态阅读 [src/websocket/listener/teleport.ts](https://github.com/letta-ai/letta-code/blob/018a63d44e47034c158cbfb7f37cd8eee1de47be/src/websocket/listener/teleport.ts)；未独立复现。

## 2026-10-31：v0.34.32 重点核对

Windows 外部 worker 和 Codex app-server 改经 cross-spawn 启动，可解析 npm 的 .cmd 包装；模型发现保留启动错误，避免只暴露后续 EPIPE。 遇到命令可在 PowerShell 运行、worker 却报找不到或 EPIPE 的用户，可在升级后复测启动和进程退出。上游明确未在真实 Windows 机器验证，本轮也未运行。

[合并 PR](https://github.com/letta-ai/letta-code/pull/5365)；[Release](https://github.com/letta-ai/letta-code/releases/tag/v0.34.32)。合并 UTC 2026-10-29T16:30:30Z；发布 UTC 2026-10-30T02:20:03Z；观察 UTC 2026-10-30T16:09:30.647Z。静态源码版本 `0cd08ecf0585dfd5851826ad38b3f1440af51627`，已确认包含该合并；证据等级 code_inspected，未独立复现。阅读范围：[src/utils/package-manager-spawn.ts](https://github.com/letta-ai/letta-code/blob/0cd08ecf0585dfd5851826ad38b3f1440af51627/src/utils/package-manager-spawn.ts)、[src/agent/subagents/subagent-process.ts](https://github.com/letta-ai/letta-code/blob/0cd08ecf0585dfd5851826ad38b3f1440af51627/src/agent/subagents/subagent-process.ts)、[src/tools/impl/codex-app-server.ts](https://github.com/letta-ai/letta-code/blob/0cd08ecf0585dfd5851826ad38b3f1440af51627/src/tools/impl/codex-app-server.ts)。

## 2026-11-01：v0.34.36 重点核对

恢复带 role:subagent、但不带 git-memory-enabled 标签的子 Agent 时，保持无状态，阻止启动和 listener 修复路径自动开启 MemFS 与后续反思写入。 遇到恢复子 Agent 后固定记忆膨胀或频繁压缩的用户可升级复测。已带 git-memory-enabled 的旧子 Agent 保持原行为，既有膨胀数据不会自动清理；对未启用记忆的子 Agent 显式开启 MemFS 也会无操作返回。

[合并 PR](https://github.com/letta-ai/letta-code/pull/5397)；[Release](https://github.com/letta-ai/letta-code/releases/tag/v0.34.36)。合并 UTC 2026-10-30T22:45:09Z；发布 UTC 2026-10-31T02:29:58Z；观察 UTC 2026-10-31T16:11:56.075Z。静态源码版本 `8f72222dec142dfc2316692d68ada3ab2e439d46`，已确认包含该合并；证据等级 code_inspected，未独立复现。阅读范围：[src/agent/memory-filesystem.ts](https://github.com/letta-ai/letta-code/blob/8f72222dec142dfc2316692d68ada3ab2e439d46/src/agent/memory-filesystem.ts)、[src/headless-memfs-policy.ts](https://github.com/letta-ai/letta-code/blob/8f72222dec142dfc2316692d68ada3ab2e439d46/src/headless-memfs-policy.ts)、[src/agent/agent-tags.ts](https://github.com/letta-ai/letta-code/blob/8f72222dec142dfc2316692d68ada3ab2e439d46/src/agent/agent-tags.ts)、[src/headless.ts](https://github.com/letta-ai/letta-code/blob/8f72222dec142dfc2316692d68ada3ab2e439d46/src/headless.ts)、[src/websocket/listener/memfs-sync.ts](https://github.com/letta-ai/letta-code/blob/8f72222dec142dfc2316692d68ada3ab2e439d46/src/websocket/listener/memfs-sync.ts)。

## 2026-11-05：重点变更核对

MemFS pre-commit 将未改文件的既有约束问题降为警告，仍阻止涉及本次增删改路径的问题；audit、首次提交和获准的配置变化继续检查整树。 受无关旧记忆问题阻塞的用户可关注包含 PR #5499 的后续版本；本轮没有确认新 Release。根索引缺失与只读文件保护仍可能直接阻止提交，不能理解为关闭约束。

[合并 PR](https://github.com/letta-ai/letta-code/pull/5499)；合并 UTC 2026-11-04T05:39:18Z；观察 UTC 2026-11-04T16:09:54.352Z；状态 merged-unreleased。静态源码版本 `df234ac178ed4719ba72732342534a9255c487e1`，证据等级 code_inspected，未独立复现。阅读范围：[src/agent/memory-constraints.ts](https://github.com/letta-ai/letta-code/blob/df234ac178ed4719ba72732342534a9255c487e1/src/agent/memory-constraints.ts)、[src/memory-constraints.ts](https://github.com/letta-ai/letta-code/blob/df234ac178ed4719ba72732342534a9255c487e1/src/memory-constraints.ts)。

## 2026-11-06：重点变更核对

Memory Palace 按 MemFS 布局识别核心记忆：v2 的根目录 Markdown（含 MEMORY.md）归入 core；v1 保留 system/ 目录分类。 使用 MemFS v2 且在界面看到核心文件误分类的用户可评估 v0.34.41。这是展示分类修正，不证明改变 Agent 的记忆投影、检索或效果。

[PR](https://github.com/letta-ai/letta-code/pull/4888)；合并 UTC 2026-11-05T00:49:22Z；[正式版本 v0.34.41](https://github.com/letta-ai/letta-code/releases/tag/v0.34.41) 发布 UTC 2026-11-05T04:23:03Z；实际 tag 已核对包含该合并。观察 UTC 2026-11-06T04:07:56.131Z。静态源码版本 `233c0034492b9782c9bec01002226b891e514745`，证据等级 code_inspected，未独立复现。阅读范围：[src/agent/memory-format.ts](https://github.com/letta-ai/letta-code/blob/233c0034492b9782c9bec01002226b891e514745/src/agent/memory-format.ts)、[src/web/generate-memory-viewer.ts](https://github.com/letta-ai/letta-code/blob/233c0034492b9782c9bec01002226b891e514745/src/web/generate-memory-viewer.ts)、[src/web/memory-viewer-template.txt](https://github.com/letta-ai/letta-code/blob/233c0034492b9782c9bec01002226b891e514745/src/web/memory-viewer-template.txt)。

## 2026-11-14：重点变更核对

远程记忆同步明确收到 HTTP 403 时，Listener 会尝试删除经路径和 origin 校验的本地记忆检出。 在该检出目录保留未同步编辑的接入方，应先确认这些编辑已另行保存。

清理前核对真正路径、工作目录和匹配该 Agent 的 origin，并跳过本地后端。源码分支将权限拒绝后的删除限制在可核实的检出目录，未做运行验证。

[PR](https://github.com/letta-ai/letta-code/pull/5711) 合并UTC 2026-11-13T08:01:16Z；状态 released；发布UTC 2026-11-13T18:12:34Z。审读版本 `d82e13570aff8a2c08196d1c90d9773f18fc2268`，观察UTC 2026-11-14T02:55:55.192Z，证据等级code_inspected，未独立复现。发行标签包含合并提交：领先 3 个提交，落后 0。

阅读范围：[src/websocket/listener/memfs-sync.ts](https://github.com/letta-ai/letta-code/blob/d82e13570aff8a2c08196d1c90d9773f18fc2268/src/websocket/listener/memfs-sync.ts)。

## 2026-11-16：重点变更核对

Letta Code v0.34.62 的中断会话记录在托管云运行时（`LETTA_MANAGED_CLOUD_RUNTIME=1`）遇到 `ENOSPC` 才重试一次。释放空间需要已配置的同卷预留文件且删除成功，未释放出空间也会重试一次。 重试失败时仍会返回错误。

补充了[11 月 16 日简报](../reports/briefs/20261115T160501Z-local.md)中遗漏的适用条件。详见[重试与预留空间实现](https://github.com/letta-ai/letta-code/blob/21f39b92ca690b4ef16889509ca53d3d88cbef7b/src/utils/disk-reserve.ts)和[托管云运行时判定](https://github.com/letta-ai/letta-code/blob/21f39b92ca690b4ef16889509ca53d3d88cbef7b/src/managed-cloud-runtime.ts)。

读取了中断记录写入包装和锁目录 ENOSPC 的上游回归用例，未实际模拟满盘。

[PR](https://github.com/letta-ai/letta-code/pull/5734) 合并UTC 2026-11-14T22:53:29Z；状态 released；发布UTC 2026-11-15T01:16:48Z。审读版本 `21f39b92ca690b4ef16889509ca53d3d88cbef7b`，观察UTC 2026-11-15T16:13:30.867Z，证据等级code_inspected，未独立复现。发行说明直接列出该 PR。

阅读范围：[src/websocket/listener/interrupted-turn-disk-reserve.ts](https://github.com/letta-ai/letta-code/blob/21f39b92ca690b4ef16889509ca53d3d88cbef7b/src/websocket/listener/interrupted-turn-disk-reserve.ts)；[src/websocket/listener/interrupted-turn-disk-reserve.test.ts](https://github.com/letta-ai/letta-code/blob/21f39b92ca690b4ef16889509ca53d3d88cbef7b/src/websocket/listener/interrupted-turn-disk-reserve.test.ts)。

## 2026-11-17：重点变更核对

允许部署者在子代理启动回执和结果消息中附加提示 需要统一子代理结果处理方式的部署，可评估是否配置提示。

仅在 LETTA_SUBAGENT_RESULT_REMINDER 非空时生效。启动回执须为成功启动的后台任务，结果消息沿任务通知路径追加独立文本段，启动失败仍返回原错误。

[PR](https://github.com/letta-ai/letta-code/pull/5741) 合并UTC 2026-11-15T09:17:07Z；状态 released；发布UTC 2026-11-15T21:23:29Z。审读版本 `eadef1c6c3594d1bf81517efd4b68fce54644ad4`，观察UTC 2026-11-16T16:25:15.198Z，证据等级code_inspected，未独立复现。发布标签包含合并提交，固定审读版本 eadef1c6c3594d1bf81517efd4b68fce54644ad4。

阅读范围：[src/utils/task-notifications.ts](https://github.com/letta-ai/letta-code/blob/eadef1c6c3594d1bf81517efd4b68fce54644ad4/src/utils/task-notifications.ts)；[src/tools/impl/task.ts](https://github.com/letta-ai/letta-code/blob/eadef1c6c3594d1bf81517efd4b68fce54644ad4/src/tools/impl/task.ts)。

## 2026-11-18：重点变更核对

本地后端修正系统提示中的召回计数：按本地 transcript 中已不在当前上下文的不同消息 ID 计数。 用本地会话压缩前后的提示核对计数；该数值不代表成功召回的条数。

用于本地后端重编译系统提示；未建立上下文 ID 列表时计零。这项修复只改变提示中的统计口径。

[PR](https://github.com/letta-ai/letta-code/pull/5772) 合并UTC 2026-11-17T02:00:09Z；状态 merged_unreleased；发布UTC 未确认。审读版本 `108c736afdbb31aedf18f6ed45aba54e0f38cdcd`，观察UTC 2026-11-17T16:11:57.778Z，证据等级code_inspected，未独立复现。本轮未核实覆盖该变更的发布包；固定源码已审读，未独立运行。

阅读范围：[src/backend/local/local-transcript-history.ts](https://github.com/letta-ai/letta-code/blob/108c736afdbb31aedf18f6ed45aba54e0f38cdcd/src/backend/local/local-transcript-history.ts)；[src/backend/local/system-prompt-compilation.ts](https://github.com/letta-ai/letta-code/blob/108c736afdbb31aedf18f6ed45aba54e0f38cdcd/src/backend/local/system-prompt-compilation.ts)。

## 2026-11-19：兼容性与可靠性修正

Letta Code 为重复明确404的 OTID 恢复查询设置停止条件。 将空成功流、暂时错误和明确404分开排查；仅满足条件的未变化普通记录才可退休。

resolveRecordedRunId 对同一 recoveryScope、OTID 和 revision 计数；三次明确404且距首次至少30秒才返回 not_found，查询间隔跨15秒窗口，单次查询超时5秒且 SDK maxRetries=0。空成功流仍 deferred，其他错误不走404退休分支。recoverRecordedTurns 再核对 unchanged；retireMissingRun 还要求无 recoveryClaimCompletion，并按 revision 条件删除。

固定 HEAD 的入口/helper/记录删除与调度路径已读。v0.34.65 的实际 tag commit 在本修复之前；本轮未核实后续包含它的版本。

[PR](https://github.com/letta-ai/letta-code/pull/5785) 合并UTC 2026-11-17T23:32:21Z；审读材料观察UTC 2026-11-19T06:25:43.237Z。固定观察 HEAD `7cd55dcdf723eff6169663b1d0b28b40fd5a607e`，证据等级 code_inspected（上述有界范围），未独立运行；发行包含关系未确认。

阅读范围：[src/websocket/listener/recorded-run-resolution.ts](https://github.com/letta-ai/letta-code/blob/7cd55dcdf723eff6169663b1d0b28b40fd5a607e/src/websocket/listener/recorded-run-resolution.ts)；[src/websocket/listener/recover-recorded-turn.ts](https://github.com/letta-ai/letta-code/blob/7cd55dcdf723eff6169663b1d0b28b40fd5a607e/src/websocket/listener/recover-recorded-turn.ts)；[src/websocket/listener/interrupted-turn-record.ts](https://github.com/letta-ai/letta-code/blob/7cd55dcdf723eff6169663b1d0b28b40fd5a607e/src/websocket/listener/interrupted-turn-record.ts)；[src/websocket/listener/lifecycle.ts](https://github.com/letta-ai/letta-code/blob/7cd55dcdf723eff6169663b1d0b28b40fd5a607e/src/websocket/listener/lifecycle.ts)。

## 2026-11-20｜steer 与回合完成竞态改走新回合

对已识别的 no-active-turn 或 turn-ID mismatch，最多等待三秒让本地回合结束，再启动一次新回合。

状态：已发布 v0.34.66；tag 含合并提交。

### letta-ai/letta-code #5799

sendCodexMessage 在 session lock 内等待，每25ms检查状态；activeTurnId 仍未变化时抛回原错误。已返回 queued 回执的 steer 不重放；原回合的 waiter 保留结果。无关错误不进入新增三秒等待；已结束状态仍沿既有新回合分支处理。没有真实 Codex 运行验收。

合并 UTC 2026-11-18T20:33:33Z；PR观察 UTC 2026-11-19T16:34:40.907Z；固定合并提交 `e564536b66d97f6053f83cf3a1705144784f354d`。证据等级 `code_inspected`（有界静读）；未运行上游代码或测试。

[PR](https://github.com/letta-ai/letta-code/pull/5799)；[src/tools/impl/codex-app-server.ts](https://github.com/letta-ai/letta-code/blob/e564536b66d97f6053f83cf3a1705144784f354d/src/tools/impl/codex-app-server.ts)（blob `d991894ce5eb9d9c8a5e0083ad2ddba55f65f871`）；[src/tools/impl/codex-steer-receipt.ts](https://github.com/letta-ai/letta-code/blob/e564536b66d97f6053f83cf3a1705144784f354d/src/tools/impl/codex-steer-receipt.ts)（blob `3f1e8cca2782cc08900d9c2816e2dbc1c7c0cccd`）

[发行](https://github.com/letta-ai/letta-code/releases/tag/v0.34.66)：tag 解至 `1af182c9bd8d228f6941970ab5f9f8ba8363f2c5`，沿已返回 compare 的实际 parents 可达本项合并提交。此为源码包含关系，不证明构建资产或运行效果。

来源批次 `20261119T160540Z-local`；[本轮日期稿](../reports/briefs/20261119T160540Z-local.md)。

## 2026-11-21｜云端 Agent 可克隆仓库并加载项目技能

云端 Agent 可指定最多十个 GitHub 仓库及实例规格，并从克隆目录发现项目技能。 已发布 v0.34.67。

cloud 参数仅用于 computer 为 cloud 的路径，仓库可用 owner/repo 或 owner/repo@完整 40 位提交，规格可选 regular、large、xlarge。省略 cloud 时沿用既有启动选项，非法参数在创建前返回错误。Letta 本身要求启用 project 技能源，Claude Code 以会话临时目录挂接 .claude/skills 和 .agents/skills，缺失目录可跳过，其他 staging 错误清理后上抛。Codex 在新线程前注册额外项目技能根。实际云端克隆和各宿主加载未运行。

合并时间 2026-11-20T00:12:49Z，观测时间 2026-11-20T16:05:15.992Z，合并提交 7900671f75e786c9fbfefe6dd620ec1c461997cd。在 2026-11-20T16:05:17.167Z 取得全部 34 个 PR 文件条目，按相关入口做静态审读。 v0.34.67 标签指向 758735789b96bd0a370de909308655840e4cd42b。采集的 compare 提交父链可达本项合并提交，证明标签源码包含该变更。

[PR 与完整文件列表](https://github.com/letta-ai/letta-code/pull/5822) · [task-cloud-options.ts](https://github.com/letta-ai/letta-code/blob/7900671f75e786c9fbfefe6dd620ec1c461997cd/src/tools/impl/task-cloud-options.ts) · [client-skills.ts](https://github.com/letta-ai/letta-code/blob/7900671f75e786c9fbfefe6dd620ec1c461997cd/src/agent/client-skills.ts) · [claude-repository-skills.ts](https://github.com/letta-ai/letta-code/blob/7900671f75e786c9fbfefe6dd620ec1c461997cd/src/tools/impl/claude-repository-skills.ts) · [cloud-repository-roots.ts](https://github.com/letta-ai/letta-code/blob/7900671f75e786c9fbfefe6dd620ec1c461997cd/src/utils/cloud-repository-roots.ts) · [补充来源 1](https://github.com/letta-ai/letta-code/releases/tag/v0.34.67)

[本轮日期稿](../reports/briefs/20261120T160119Z-local.md)。

## 2026-11-23

TaskCreate、TaskGet 和 TaskUpdate 保留单条记录并返回完整任务列表，TaskList 复用同一快照。 已合并，v0.34.68 未包含。

正常创建、查询和更新将 tasks 附在原字段上，列表按进程内创建顺序提供从零开始的 order。未知 taskId 仍报错。设置 deleted 时，单条记录标记为 deleted，当前列表会移除该项。存储仍是进程内 Map，进程重启后不会保留该任务列表。

合并于 2026-11-21T04:08:29Z，观测于 2026-11-22T16:24:22.323Z。合并提交 60b09c367e2936cf59b019d9152125566268c755，PR 文件列表完整（6 个文件）。v0.34.68 标签指向 9613ea99598909118e4115302eed2c598ee938e9。保留的 compare 父链证明该标签提交早于本项合并。 证据等级 code_inspected。 [PR #5787](https://github.com/letta-ai/letta-code/pull/5787) · [task-update.ts](https://github.com/letta-ai/letta-code/blob/60b09c367e2936cf59b019d9152125566268c755/src/tools/impl/task-update.ts) · [task-get.ts](https://github.com/letta-ai/letta-code/blob/60b09c367e2936cf59b019d9152125566268c755/src/tools/impl/task-get.ts) · [store.ts](https://github.com/letta-ai/letta-code/blob/60b09c367e2936cf59b019d9152125566268c755/src/tools/impl/tasks/store.ts) · [task-crud.test.ts](https://github.com/letta-ai/letta-code/blob/60b09c367e2936cf59b019d9152125566268c755/src/tools/task-crud.test.ts) · [v0.34.68](https://github.com/letta-ai/letta-code/releases/tag/v0.34.68) · [本次简报](../reports/briefs/20261122T162043Z-local.md)

### 2026-11-26 · 本地后端在模型请求前检查上下文压力，必要时先压缩

已合并，发行包含关系待核实。Pi 流式适配器在第一次调用模型前估算上下文占用。达到阈值且已配置回调时，先压缩，再用压缩后的消息发起请求。遇到模型返回的窗口溢出时，最多再进行三次溢出压缩。普通压缩没有返回新系统提示时，适配器沿用原提示。启用 MemFS 的分支仍能在压缩后刷新与记忆相关的提示。

证据等级 `code_inspected`。变更或发行 UTC 2026-11-24T23:52:32Z，源码观测截至 2026-11-25T16:02:25.238Z。本轮未做独立运行。 [变更记录](https://github.com/letta-ai/letta-code/commit/c67a0d59263262a947b3dce3420b2c35b46bd829) · [请求前检查](https://github.com/letta-ai/letta-code/blob/c67a0d59263262a947b3dce3420b2c35b46bd829/src/backend/dev/pi-stream-adapter.ts#L385-L413) · [溢出恢复](https://github.com/letta-ai/letta-code/blob/c67a0d59263262a947b3dce3420b2c35b46bd829/src/backend/dev/pi-stream-adapter.ts#L620-L666) · [压缩后系统提示](https://github.com/letta-ai/letta-code/blob/c67a0d59263262a947b3dce3420b2c35b46bd829/src/backend/local/local-backend.ts#L606-L646)

### 2026-11-27 · ListAgents 可查看当前会话的子代理状态

v0.34.71 已发布。Letta Cloud API 分支为非默认会话写入子代理生命周期，按会话和状态分页读取。其他后端从进程内状态列出匹配父会话的子代理。写入创建或状态更新失败时客户端记录调试日志，子代理的执行仍可继续。发布标签指向的提交可沿父链追溯到这项变更。

变更或发行 UTC 2026-11-26T06:53:25Z，固定来源观测截至 2026-11-26T16:37:54.020Z。证据等级 `code_inspected`。

[变更记录](https://github.com/letta-ai/letta-code/releases/tag/v0.34.71) · [生命周期写入条件](https://github.com/letta-ai/letta-code/blob/ed518ca012cc62dfc5841590f2f611ba8de0d209/src/tools/impl/subagent-persistence.ts#L13-L51) · [列表的云端与本地分支](https://github.com/letta-ai/letta-code/blob/ed518ca012cc62dfc5841590f2f611ba8de0d209/src/tools/impl/list-agents.ts#L25-L113) · [云端写入失败处理](https://github.com/letta-ai/letta-code/blob/ed518ca012cc62dfc5841590f2f611ba8de0d209/src/backend/api/subagents.ts#L97-L130) · [本轮简报](../reports/briefs/20261126T163301Z-local.md)

## 2026-11-29｜v0.34.72 监听器重试

该版本的标签直接指向 `e8a2d05ecc6615f7fe1f8475a463ca61bc1103e1`，其父提交包含本次修复。监听器在 provider 重试退避后、重新发送前可把一批追加消息合入当前请求。部署中断恢复与 `noCoalesce` 跳过合并，取消可终止重试。识别为流超时的错误最多重试一次，其余可重试 provider 错误的上限为三次。发行时间为 2026-11-27T21:32:53Z，源码最后观察于 2026-11-28T16:08:17.071Z。证据等级为 `code_inspected`。

[发行](https://github.com/letta-ai/letta-code/releases/tag/v0.34.72) · [退避、合并与上限](https://github.com/letta-ai/letta-code/blob/e8a2d05ecc6615f7fe1f8475a463ca61bc1103e1/src/websocket/listener/turn-send.ts#L113-L229)

### 2026-11-30 · 远程 MemFS 能力关闭时跳过共享技能的云端查找

已合并，发行包含关系待核实。没有显式提供附属仓库清单时，客户端先检查后端的 `remoteMemfs` 能力，再走 Letta Cloud 判断。能力关闭、Cloud 判断为假或该判断抛错时，返回空的共享技能目录。传入仓库清单时仍按该清单走本地挂载发现。本地代理继续提前跳过共享发现。通过能力检查但查询仓库失败时，沿用上次成功清单并保留错误。

合并于 2026-11-28T16:21:51Z，源码观测截至 2026-11-29T16:02:48.159Z，证据等级为 `code_inspected`。

[合并提交](https://github.com/letta-ai/letta-code/commit/120685984d8f132acc1fd93656a6b715a9e44a85) · [技能入口](https://github.com/letta-ai/letta-code/blob/ac7f6962fecd5dd3af9d39c5827b87451b3bc53e/src/agent/client-skills.ts#L583-L590) · [能力检查与回退](https://github.com/letta-ai/letta-code/blob/ac7f6962fecd5dd3af9d39c5827b87451b3bc53e/src/agent/shared-memory-skills.ts#L116-L153) · [Cloud 判断](https://github.com/letta-ai/letta-code/blob/ac7f6962fecd5dd3af9d39c5827b87451b3bc53e/src/agent/memory-filesystem.ts#L539-L548) · [上游回归用例设计](https://github.com/letta-ai/letta-code/blob/ac7f6962fecd5dd3af9d39c5827b87451b3bc53e/src/agent/client-skills-shared-memory.test.ts#L345-L365) · [此前已观测发行](https://github.com/letta-ai/letta-code/releases/tag/v0.34.72) · [本轮简报](../reports/briefs/20261129T155837Z-local.md)

### 2026-12-01 · v0.34.73 包含共享技能发现修复

v0.34.73 发布于 2026-11-29T20:35:51Z，标签指向 `70b7b2b594c372f92be07462c49a4a97a9b39324`。标签源码已包含远程 MemFS 能力检查。显式传入附属仓库清单时按清单发现。隐式查找在能力关闭、Cloud 判断为假或判断报错时返回空目录。通过能力检查后，仓库查询失败时复用已有的成功清单并返回错误信息。源码观测截至 2026-11-30T16:04:15.435Z，证据等级为 `code_inspected`。[发行](https://github.com/letta-ai/letta-code/releases/tag/v0.34.73) · [客户端入口](https://github.com/letta-ai/letta-code/blob/70b7b2b594c372f92be07462c49a4a97a9b39324/src/agent/client-skills.ts#L583-L587) · [能力检查与回退](https://github.com/letta-ai/letta-code/blob/70b7b2b594c372f92be07462c49a4a97a9b39324/src/agent/shared-memory-skills.ts#L111-L153)

## 2026-12-03｜v0.34.79 的记忆工作树同步

Letta Code 的同步需要已初始化的 Git 记忆仓库和后端的远程 MemFS 能力。远端仅领先时仍尝试在原目录快进。可写仓库两端分叉时，先在独立工作树合并并验证，再尝试应用到原目录。原目录有重叠的未提交改动时可能阻塞。合并或校验失败且允许修复时，可交给修复代理。再次整合前会检查剩余冲突和未提交文件。

合并于 2026-12-01T20:54:31Z。v0.34.79 于 2026-12-02T06:57:18Z 发布，标签指向 `20ae344846145f5361e9b30d276acded9555b703`。源码观测截至 2026-12-02T16:01:21.004Z。证据等级 `code_inspected`。[合入提交](https://github.com/letta-ai/letta-code/commit/8f41961dc9dc35e2c2585a4cf817cc515c202345) · [回合后入口](https://github.com/letta-ai/letta-code/blob/20ae344846145f5361e9b30d276acded9555b703/src/agent/memory-post-turn-sync.ts#L167-L231) · [同步及工作树合并](https://github.com/letta-ai/letta-code/blob/20ae344846145f5361e9b30d276acded9555b703/src/agent/memory-sync.ts#L330-L479) · [修复结果检查](https://github.com/letta-ai/letta-code/blob/20ae344846145f5361e9b30d276acded9555b703/src/agent/memory-repair.ts#L224-L327)。

[本轮简报](../reports/briefs/20261202T155708Z-local.md)

## 2026-12-05｜v0.34.89 的记忆同步失败提示

Letta Code 针对推送失败或自动修复放弃生成简短提示。它先对 Git 错误文本做凭据脱敏，优先选取远端或认证原因；同一仓库的重复失败状态会去重。同步是否成功仍由原有结果判断。

的 v0.34.89 于 2026-12-04T04:33:39Z 发布，标签于 2026-12-04T17:26:40.949Z 读到提交 `9958d38164fd838f83bdf0af4ff0713626004bf4`，证据 `code_inspected`。[发行](https://github.com/letta-ai/letta-code/releases/tag/v0.34.89) · [合入提交](https://github.com/letta-ai/letta-code/commit/d93623d43e07d80423633022af6c0b2d62bad46e) · [通知条件](https://github.com/letta-ai/letta-code/blob/9958d38164fd838f83bdf0af4ff0713626004bf4/src/agent/memory-post-turn-sync.ts#L108-L175) · [错误摘要](https://github.com/letta-ai/letta-code/blob/9958d38164fd838f83bdf0af4ff0713626004bf4/src/agent/memory-sync-summary.ts#L7-L27)。

[本轮简报](../reports/briefs/20261204T171935Z-local.md)

## 2026-12-07｜v0.34.93 提醒核对记忆内容的时效性

Letta Code v0.34.93 读取 MemFS v2 的子目录文件时，会提示代理核对笔记中的陈旧信息。 成功读取文件时，工具在正文末尾附加核对提醒。目录浏览走独立分支。根级核心记忆已经在上下文中，直接请求会报错。CLI 摘要先移除末尾提醒，再统计正文。 缺失路径仍走原错误和路径建议。

改动于 2026-12-05T22:59:12Z 合入。v0.34.93 于 2026-12-06T09:18:11Z 发布，标签直接指向 `b644248009b968dc7460c0c1065465f5c132bfe8`。固定源码观测截至 2026-12-06T16:03:44.695Z，证据为 `code_inspected`。[发行](https://github.com/letta-ai/letta-code/releases/tag/v0.34.93) · [PR](https://github.com/letta-ai/letta-code/pull/6165) · [文件与目录分支](https://github.com/letta-ai/letta-code/blob/b644248009b968dc7460c0c1065465f5c132bfe8/src/tools/impl/memory.ts#L288-L387) · [终端摘要](https://github.com/letta-ai/letta-code/blob/b644248009b968dc7460c0c1065465f5c132bfe8/src/cli/helpers/memory-read-summary.ts#L11-L35)。

[本轮简报](../reports/briefs/20261206T155823Z-local.md)

### 2026-12-10 · Dream 提示引导自动识别轨迹格式并紧凑读取

Letta Code 的 dream 命令将传入目录解析为绝对路径，再把它带入新 Agent 的 headless 提示。trajectory Python 包可用时，模板引导 Agent 自动识别轨迹格式并使用紧凑渲染。包不可用时，模板仍要求先建立文件索引再检查内容。版本依据是 v0.34.98 的 tag 和提交父链。

Letta Code · code_inspected · 合入 2026-12-08T19:21:01Z，补充证据观测 2026-12-09T16:01:40.245Z 至 2026-12-09T16:03:37.077Z。 [合入提交](https://github.com/letta-ai/letta-code/commit/9a60a23ff847e703650e3b2ac29f73e173200f88) · [命令入口](https://github.com/letta-ai/letta-code/blob/9a60a23ff847e703650e3b2ac29f73e173200f88/src/cli/subcommands/dream.ts#L29) · [提示模板](https://github.com/letta-ai/letta-code/blob/9a60a23ff847e703650e3b2ac29f73e173200f88/src/cli/subcommands/dream/dream-prompt.md) · [v0.34.98 的实际提交](https://github.com/letta-ai/letta-code/commit/17026e2fb2f4b04127477230577a0d5ad11e155d) · [版本对比](https://github.com/letta-ai/letta-code/compare/17026e2fb2f4b04127477230577a0d5ad11e155d...9a60a23ff847e703650e3b2ac29f73e173200f88)


## 2026-12-11 补充核对

Dream 接受自定义提示文件。已合并，v0.34.98 未包含。`--prompt-file` 从指定路径读取 UTF-8 文件。默认提示和含 corpus 占位符的自定义提示都需要轨迹目录。入口将提供的目录解析为绝对路径再展开占位符，文件不可读或为空时退出。已检查的 v0.34.98 入口仍要求轨迹目录并使用内置模板。

- 证据等级 `code_inspected`。合入 2026-12-09T22:30:17Z，来源观测 2026-12-10T16:19:36.537Z 至 2026-12-10T16:20:46.772Z。 [主要来源](https://github.com/letta-ai/letta-code/commit/dd46a3c5e3e7b650e9063e66cca5675647fa4fb5) · [参数解析](https://github.com/letta-ai/letta-code/blob/dd46a3c5e3e7b650e9063e66cca5675647fa4fb5/src/cli/subcommands/dream-args.ts#L35) · [Dream 入口](https://github.com/letta-ai/letta-code/blob/dd46a3c5e3e7b650e9063e66cca5675647fa4fb5/src/cli/subcommands/dream.ts#L37) · [v0.34.98 入口](https://github.com/letta-ai/letta-code/blob/17026e2fb2f4b04127477230577a0d5ad11e155d/src/cli/subcommands/dream.ts#L33)
