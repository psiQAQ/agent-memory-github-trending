# Agent Memory 简报｜2026-12-05

OpenViking 会在已有会话安装自动提交策略时检查积压。
Hindsight 校准 Reflect 的召回提示。Letta Code 缩短记忆同步失败提示。Claude-Mem 的会话注入上限已发行。
使用 OpenViking 自动提交的团队可先核对积压和阈值。Claude-Mem 用户可按需启用会话上限。

## 已确认合并/发布的变更

| 项目 | 变化 | 状态 | 影响与行动 |
| --- | --- | --- | --- |
| [OpenViking](https://github.com/volcengine/OpenViking/commit/a2f7d3f0f48ae897fcbb2beaca6097cdb2c5703a) | 已有待提交消息的会话安装自动提交策略时会立即检查积压 | 已合并，发行包含关系待核实 | 启用策略时核对已有会话的积压和阈值。 |
| [Hindsight](https://github.com/hindsightai/hindsight/commit/4b8dfb644c7ec568645fa58878c8b78424276189) | Reflect 按本次可用工具生成召回指令 | 已合并，发行包含关系待核实 | 受事实类型限制的调用可检查提示词与工具表是否一致。 |
| [Letta Code](https://github.com/letta-ai/letta-code/releases/tag/v0.34.89) | 轮后记忆同步失败提示会提取简短原因 | 已发布 v0.34.89 | 看到失败提示时可区分远端或认证问题与普通 Git 失败。 |
| [Claude-Mem](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.1) | 同一来源会话的语义注入上限已进入发行 | 已发布 v17.2.1 | 已启用语义注入的会话可按需设置正整数上限。 |

OpenViking 更新会话的 `auto_commit_policy` 后，按消息写入的条件检查旧积压。仍需有待提交内容、超过 token 或消息数阈值，并满足最短提交间隔。显式设为 `null` 会关闭自动提交。调度发现已有任务或遇到异常时跳过此次尝试。

Hindsight 将 `include_recall` 同时传给 Reflect 的工具表和提示生成器。关闭该选项时，提示按可用范围指向 observation 或 mental model 检索，工具描述也会去掉要求调用 `recall` 的句子。该修复适用于本次调用不提供原始事实召回的场景。

Letta Code 针对推送失败或自动修复放弃生成简短提示。它先对 Git 错误文本做凭据脱敏，优先选取远端或认证原因；同一仓库的重复失败状态会去重。同步是否成功仍由原有结果判断。

Claude-Mem v17.2.1 的发行标签已固定。`CLAUDE_MEM_SEMANTIC_INJECT_MAX_PER_SESSION` 默认是 `0`，设为正整数才按 `memory_session_id` 裁剪已启用的语义注入候选。候选池受全局上限约束，筛选后可能少于请求数量。

## Star 变化

时间均为 UTC。相邻批次相隔 25.34 小时。7 日和 30 日基线所用批次分别相隔 7.06 日和 30.05 日，均在 ±6 小时容差内。表中列出各仓库实际元数据观测时刻。

| 项目 | 前次观测 | 本次观测 | 本次 Stars | 相邻净变化 | 7 日基线及净变化 | 30 日基线及净变化 |
| --- | --- | --- | ---: | ---: | --- | --- |
| OpenViking | 12-03 16:00:21 | 12-04 17:20:45 | 43,210 | +32 | 11-27 16:00:40，+282 | 11-04 16:05:41，+1,682 |
| Hindsight | 12-03 16:00:01 | 12-04 17:20:27 | 64,970 | +356 | 11-27 16:00:21，+1,161 | 11-04 16:04:38，+6,242 |
| Letta Code | 12-03 15:59:57 | 12-04 17:20:24 | 3,966 | +6 | 11-27 16:00:18，+43 | 11-04 16:04:18，+188 |
| Claude-Mem | 12-03 15:59:48 | 12-04 17:20:16 | 121,733 | +202 | 11-27 16:00:09，+1,591 | 11-04 16:03:54，+9,160 |

## 新候选线索对比

| 线索 | 搜索描述所列方向 | 许可证（搜索元数据） | 待核实 |
| --- | --- | --- | --- |
| [rust-self-learning-memory](https://github.com/d-o-hub/rust-self-learning-memory) | Rust 情节记忆，描述列出 Turso 和 redb | MIT | 两种存储的职责与落盘条件 |
| [graphlava](https://github.com/Volland/graphlava) | 单文件嵌入式图存储，描述列出 SPARQL 查询 | Apache-2.0 | Agent 记忆写入与维护入口 |
| [yb-zhai/agent-memory](https://github.com/yb-zhai/agent-memory) | 面向本机的多路召回与 MCP 入口 | MIT | 召回方式、存储与依赖 |

本轮覆盖 24 个仓库的元数据、HEAD 和完整增量 Release。两条无 Star 门槛的查询各取首页，共 40 条结果。四项变化来自固定源码审读，候选仅按搜索描述筛选。未运行上游代码或评测。

<details markdown="1"><summary>证据与时间</summary>

批次 `20261204T171935Z-local`，来源观测截至 2026-12-04T17:21:16.755Z。

- **OpenViking**于 2026-12-04T04:28:33Z 合入，固定源码观测截至 2026-12-04T17:27:35.262Z，证据 `code_inspected`。[提交](https://github.com/volcengine/OpenViking/commit/a2f7d3f0f48ae897fcbb2beaca6097cdb2c5703a) · [配置入口](https://github.com/volcengine/OpenViking/blob/a2f7d3f0f48ae897fcbb2beaca6097cdb2c5703a/openviking/server/routers/sessions.py#L443-L476) · [调度路径](https://github.com/volcengine/OpenViking/blob/a2f7d3f0f48ae897fcbb2beaca6097cdb2c5703a/openviking/service/session_service.py#L641-L703) · [触发阈值](https://github.com/volcengine/OpenViking/blob/a2f7d3f0f48ae897fcbb2beaca6097cdb2c5703a/openviking/service/session_service.py#L776-L815)。
- **Hindsight** 于 2026-12-04T09:39:38Z 合入，固定源码观测截至 2026-12-04T17:26:31.787Z，证据 `code_inspected`。[提交](https://github.com/hindsightai/hindsight/commit/4b8dfb644c7ec568645fa58878c8b78424276189) · [调用入口](https://github.com/hindsightai/hindsight/blob/4b8dfb644c7ec568645fa58878c8b78424276189/hindsight-api-slim/hindsight_api/engine/reflect/agent.py#L674-L703) · [提示选择](https://github.com/hindsightai/hindsight/blob/4b8dfb644c7ec568645fa58878c8b78424276189/hindsight-api-slim/hindsight_api/engine/reflect/prompts.py#L244-L257) · [工具表](https://github.com/hindsightai/hindsight/blob/4b8dfb644c7ec568645fa58878c8b78424276189/hindsight-api-slim/hindsight_api/engine/reflect/tools_schema.py#L470-L483)。
- **Letta Code** 的 v0.34.89 于 2026-12-04T04:33:39Z 发布，标签于 2026-12-04T17:26:40.949Z 读到提交 `9958d38164fd838f83bdf0af4ff0713626004bf4`，证据 `code_inspected`。[发行](https://github.com/letta-ai/letta-code/releases/tag/v0.34.89) · [合入提交](https://github.com/letta-ai/letta-code/commit/d93623d43e07d80423633022af6c0b2d62bad46e) · [通知条件](https://github.com/letta-ai/letta-code/blob/9958d38164fd838f83bdf0af4ff0713626004bf4/src/agent/memory-post-turn-sync.ts#L108-L175) · [错误摘要](https://github.com/letta-ai/letta-code/blob/9958d38164fd838f83bdf0af4ff0713626004bf4/src/agent/memory-sync-summary.ts#L7-L27)。
- **Claude-Mem** 的 v17.2.1 于 2026-12-03T18:04:59Z 发布。附注标签对象在 2026-12-04T17:27:33.358Z 确认为提交 `c0a7710afb38b0faba2c97ce81c2b3eaa0751f80`，证据 `code_inspected`。[发行](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.1) · [版本默认值](https://github.com/thedotmack/claude-mem/blob/c0a7710afb38b0faba2c97ce81c2b3eaa0751f80/src/shared/SettingsDefaultsManager.ts#L724-L730) · [版本注入路径](https://github.com/thedotmack/claude-mem/blob/c0a7710afb38b0faba2c97ce81c2b3eaa0751f80/src/services/worker/http/routes/SearchRoutes.ts#L684-L740)。
- 七个变动 HEAD 取得 compare。Cognee 和 Letta Code 的文件清单各达到 300 项，比较范围保留待查。两条发现查询均有后续页。

</details>
