# Agent Memory 简报｜2026-12-01

Letta Code v0.34.73 已包含共享技能发现修复。后端关闭远程 MemFS 时，客户端跳过隐式云端查找。
OpenClaw 长提示词使用 OpenViking 自动召回时可保留查询末尾。Claude-Mem 的历史聊天导入仍处于源码试用阶段。
依赖共享技能的团队可核对 Letta Code 版本。等 OpenViking 插件的发行包含关系明确后，再用长提示词验证召回。

## 已确认合并/发布的变更

| 项目 | 变化 | 状态 | 影响与行动 |
| --- | --- | --- | --- |
| [Letta Code](https://github.com/letta-ai/letta-code/releases/tag/v0.34.73) | 共享技能的隐式云端查找先检查远程 MemFS 能力 | 已发布，v0.34.73 标签源码已核对 | 检查当前版本、后端能力以及调用方是否显式传入附属仓库清单。 |
| [OpenViking OpenClaw 插件](https://github.com/volcengine/OpenViking/commit/2ddcfc340fda0c83149eecbcaeec722063bacd63) | 长查询截断时保留首尾 | 已合并，插件发行包含关系待核实 | 使用自动召回且常在长上下文末尾提问的 OpenClaw 用户受影响。 |
| [Claude-Mem](https://github.com/thedotmack/claude-mem/commit/4c71a74495ff699b2cd82cd083024d250d75dab8) | 将近期聊天回放为保留原日期的项目观察记录 | 已合并，核对的 v17.1.1 标签不含该提交 | 有历史导入需求时先预览范围。实际写入需要本机 SQLite worker 和本地 Ollama 模型。 |

### 适用条件

**Letta Code**。未传附属仓库清单时，客户端先检查后端的 `remoteMemfs` 能力，再判断是否使用 Letta Cloud。能力关闭、Cloud 判断为假或判断报错时，返回空的共享技能目录。显式清单继续走挂载目录发现。实际查询仓库报错时，有上次成功清单就复用并保留此次错误。本地代理分支会提前退出。

**OpenViking OpenClaw 插件**。自动召回默认开启，可显式关闭。获准读取对话时用 `before_prompt_build`，否则从上下文组装路径召回。清理后的查询超过 4,000 个 UTF-16 代码单元时，从中间省略文本并保留两端。短于 5 个代码单元的查询和失败的预检会跳过检索。此次改动作用于发给检索的查询，尚无运行结果可判断召回质量。

**Claude-Mem**。导入入口可扫描当前工作区的 Claude Code 或 Codex 历史，也可读取显式提供的导出文件。默认预览 30 天范围，显式启用写入才逐轮用本机 Ollama 生成观察。写入沿用已有 Cloud Sync 设置。已完成且源内容一致的轮次复用回执，内容变化会保留旧记录并报错，未验证轮次可重试。

## Star 变化

以下时间为 UTC。相邻观测约相隔 24.03–24.04 小时。三个项目最接近 7 日目标的基线实际相隔约 6.456 日，已超出 ±6 小时容差。

| 项目 | 前次观测 | 本次观测 | 本次 Stars | 相邻净变化 | 7 日净变化 | 30 日基线与净变化 |
| --- | --- | --- | ---: | ---: | --- | --- |
| Letta Code | 11-29 15:59:53 | 11-30 16:01:59 | 3,939 | +8 | — | 10-31 16:06:44，29.997 日，+191 |
| OpenViking | 11-29 16:00:14 | 11-30 16:02:21 | 43,060 | +51 | — | 10-31 16:08:20，29.996 日，+1,815 |
| Claude-Mem | 11-29 15:59:45 | 11-30 16:01:50 | 120,808 | +227 | — | 10-31 16:06:24，29.997 日，+13,496 |

## 新候选线索对比

| 线索 | 搜索描述所列方向 | 许可证（搜索元数据） | 待核实 |
| --- | --- | --- | --- |
| [Open Agent Memory Benchmark](https://github.com/rocke2020/open-agent-memory-benchmark) | 比较记忆系统的答案准确率、模型可见上下文和索引开销 | Apache-2.0 | 样本拆分、统一模型与适配器 |
| [Agent Memory Benchmark](https://github.com/HenghanDong/agent-memory-benchmark) | 用归档轨迹和离线回放评估记忆对行动及任务恢复的影响 | 未核实 | 轨迹来源、评分规则和公开复核入口 |
| [鲸鱼娘桌宠](https://github.com/Yifan-Chang-Jerry/dsh-whale-companion) | DeepSeek Harness 桌面应用，描述中包括长期记忆 | 未核实 | 可读的记忆持久化与检索实现、宿主依赖 |

本轮覆盖 24 个项目的元数据、HEAD 和完整增量 Release，完成三项静态审读。两条无 Star 门槛的查询各取首页，共 25 条结果。候选仅根据搜索描述初筛，未新增收录。

<details markdown="1"><summary>证据与时间</summary>

批次 `20261130T160021Z-local`。来源观测截至 2026-11-30T16:02:56.160Z。三项实现结论为 `code_inspected`。

- **Letta Code**。v0.34.73 发布于 2026-11-29T20:35:51Z，标签直接指向 `70b7b2b594c372f92be07462c49a4a97a9b39324`。标签及源码观测截至 2026-11-30T16:04:15.435Z。[发行](https://github.com/letta-ai/letta-code/releases/tag/v0.34.73) · [客户端入口](https://github.com/letta-ai/letta-code/blob/70b7b2b594c372f92be07462c49a4a97a9b39324/src/agent/client-skills.ts#L583-L587) · [能力判定与回退](https://github.com/letta-ai/letta-code/blob/70b7b2b594c372f92be07462c49a4a97a9b39324/src/agent/shared-memory-skills.ts#L111-L153)
- **OpenViking OpenClaw 插件**。该提交合入于 2026-11-30T11:41:43Z，补充证据观测截至 2026-11-30T16:06:34.609Z。[合入提交](https://github.com/volcengine/OpenViking/commit/2ddcfc340fda0c83149eecbcaeec722063bacd63) · [截断实现](https://github.com/volcengine/OpenViking/blob/2ddcfc340fda0c83149eecbcaeec722063bacd63/examples/openclaw-plugin/auto-recall.ts#L63-L84) · [默认开关](https://github.com/volcengine/OpenViking/blob/2ddcfc340fda0c83149eecbcaeec722063bacd63/examples/openclaw-plugin/config.ts#L669-L674) · [两种入口](https://github.com/volcengine/OpenViking/blob/2ddcfc340fda0c83149eecbcaeec722063bacd63/examples/openclaw-plugin/index.ts#L395-L413) · [回归用例设计](https://github.com/volcengine/OpenViking/blob/2ddcfc340fda0c83149eecbcaeec722063bacd63/examples/openclaw-plugin/tests/ut/prompt-recall-hook.test.ts#L176-L179)。同批观察到的 React 0.3.0 与 SuperAgent 0.5.7-preview 属于不同发行组件。该插件在审读提交的包版本为 `2026.11.19`，尚未核实含修复的插件产物。
- **Claude-Mem**。导入提交合入于 2026-11-30T00:43:09Z，补充证据观测截至 2026-11-30T16:06:37.222Z。剥离 v17.1.1 注释标签后得到 `8d3bd1f57a8e52e977ebbe86a0a00571f34e12fc`，留存提交父链显示它是导入提交的祖先。[发行](https://github.com/thedotmack/claude-mem/releases/tag/v17.1.1) · [导入提交](https://github.com/thedotmack/claude-mem/commit/4c71a74495ff699b2cd82cd083024d250d75dab8) · [预览与写入](https://github.com/thedotmack/claude-mem/blob/4c71a74495ff699b2cd82cd083024d250d75dab8/src/services/history-import/cli.ts#L34-L80) · [本机模型约束](https://github.com/thedotmack/claude-mem/blob/4c71a74495ff699b2cd82cd083024d250d75dab8/src/services/history-import/local-observer.ts#L41-L53) · [回放与未验证轮次](https://github.com/thedotmack/claude-mem/blob/4c71a74495ff699b2cd82cd083024d250d75dab8/src/services/history-import/replay.ts#L213-L240) · [事务和回执](https://github.com/thedotmack/claude-mem/blob/4c71a74495ff699b2cd82cd083024d250d75dab8/src/services/history-import/store.ts#L16-L77)
- 两条搜索于 2026-11-30T16:02:54.475Z 和 16:02:56.160Z 返回。第一条返回 20 条且有下一页。第二条返回 5 条，当前查询无下一页。Claude-Mem 和 OpenViking 的 compare 文件清单均达到 300 条，本轮只审读表内变化。

</details>
