# Agent Memory 简报｜2026-12-08

OpenViking v0.5.8 支持将大型 OVPack 导出和备份分片，导入和恢复可读取完整的分片目录。
Claude-Mem v17.2.5 给 Cloud Sync 月度试用增加了独立开通入口。Hindsight 的 AMB 增加了可单独选择的记忆对照配置。
迁移 OpenViking 数据前，保留清单和全部分片，并用目标版本做一次隔离恢复。

## 已确认合并/发布的变更

| 项目 | 变化 | 状态 | 影响与行动 |
| --- | --- | --- | --- |
| [OpenViking](https://github.com/volcengine/OpenViking/releases/tag/v0.5.8) | OVPack 支持流式传输和多文件分片 | 已发布 v0.5.8 | 大包迁移时保留清单和全部分片。全量备份用 restore 恢复。 |
| [Claude-Mem](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.5) | Cloud Sync 月度试用可先于设备绑定开通 | 已发布 v17.2.5 | 安装时无法连接设备的试用用户可在浏览器开通，随后返回设置连接。 |
| [Hindsight AMB](https://github.com/hindsightai/agent-memory-benchmark/commit/86023a61c12023fcb11abc8ffb86911e7bfa0ded) | CL-Bench 和 TriageBench 增加可查阅的 Hermes 记忆对照 | 已合并，发行待核实 | 阅读评测结果时核对模型、组别、提示词和数据集。 |

单文件打包超过服务端上限时会拒绝。传入 `--max-part-size` 可生成 `manifest.json` 和分片，超过分片阈值的单个业务文件会独占一片。备份按文件在线读取，要求同一时点一致性的部署应在备份窗口暂停写入。

Claude-Mem 安装器启动设备配对失败时，仅在月度 Cloud Sync 试用分支打开独立注册页，并报告设备尚未连接。浏览器设置中，符合试用条件的页面在 `paid` 状态前提供入口。

CL-Bench 的 Hermes 对照可选无记忆、原始会话日志、内置记忆及 Hindsight 的上下文注入或混合模式。默认模型为 `gpt-6-luna`，推理档位为 `high`。混合组允许覆盖插件参数和提示词。TriageBench 用独立的工单序列，并在每张工单评分后反馈正确处理方式。比较结果时应固定模型、组别、提示词和数据集。

## Star 变化

观测时刻为 UTC，表中列出本轮审读的三个仓库。相邻区间约 24.026 至 24.027 小时，7 日实际跨度约 6.9992 日，30 日实际跨度约 29.9904 至 29.9906 日。

| 项目 | 前次观测 | 本次观测 | 本次 Stars | 相邻净变化 | 7 日基线及净变化 | 30 日基线及净变化 |
| --- | --- | --- | ---: | ---: | --- | --- |
| OpenViking | 12-06 15:59:34 | 12-07 16:01:09 | 43,315 | +49 | 11-30 16:02:21，+255 | 11-07 16:14:58，+1,575 |
| Claude-Mem | 12-06 15:59:05 | 12-07 16:00:38 | 122,108 | +144 | 11-30 16:01:50，+1,300 | 11-07 16:14:12，+7,788 |
| Hindsight AMB | 12-06 15:59:37 | 12-07 16:01:12 | 174 | 0 | 11-30 16:02:25，+1 | 11-07 16:15:06，+9 |

## 新候选线索对比

| 线索 | 搜索描述所列方向 | 许可证（搜索元数据） | 待核实 |
| --- | --- | --- | --- |
| [dream-skill](https://github.com/timoncool/dream-skill) | Claude Code 记忆整理，可先只读检查 | MIT | 何时进入自动写入，快照支持的回滚范围 |
| [Xermes](https://github.com/jordanmrash/Xermes) | Hermes 记忆整理提案及 SQLite 记忆图 | MIT | 证据检查及提案应用如何衔接 |
| [Dhakira](https://github.com/noah-hayes-dev/dhakira) | 面向 LLM Agent 的阿拉伯语记忆评测 | MIT | 评测样本、评分及检查器 |
| [LongMemOS benchmarks](https://github.com/LongmemOS/longmemos-benchmarks) | 汇总公开长期记忆评测的逐题验证材料 | 未核实 | 数据集拆分、材料可读性与授权 |
| [memory-bench](https://github.com/XnneHangLab/memory-bench) | 面向长期数字陪伴的记忆评测设计 | 未核实 | 公开数据、基线及评分实现 |
| [LF3551 benchmark](https://github.com/LF3551/agent-memory-benchmark) | 比较 FTS5、pgvector 和混合时序检索 | 未核实 | 测试事件构造及各后端比较条件 |

元数据、HEAD 和完整增量 Release 各覆盖 24 个仓库。两项无 Star 门槛的查询只取第一页，分别返回 19 和 20 条。六条候选按描述初筛，登记池共 50 项。三项变化经过固定源码审读，上游代码与评测均未运行。

<details markdown="1"><summary>证据与时间</summary>

批次 `20261207T160001Z-local`，来源观测截至 2026-12-07T16:01:42.196Z。

- **OpenViking**。PR #8816 于 2026-12-03T07:50:26Z 合入。v0.5.8 于 2026-12-07T06:03:13Z 发布，标签直接指向 `f3c0d54902086a38d07e45b0aec04404026c65e4`。对应 CLI 和服务端源码观测截至 2026-12-07T16:03:45.324Z，证据 `code_inspected`。[发行](https://github.com/volcengine/OpenViking/releases/tag/v0.5.8) · [PR](https://github.com/volcengine/OpenViking/pull/8816) · [CLI 入口](https://github.com/volcengine/OpenViking/blob/f3c0d54902086a38d07e45b0aec04404026c65e4/crates/ov_cli/src/commands/pack.rs#L17-L119) · [服务端输入与下载](https://github.com/volcengine/OpenViking/blob/f3c0d54902086a38d07e45b0aec04404026c65e4/openviking/server/routers/pack.py#L235-L389) · [分片与恢复指南](https://github.com/volcengine/OpenViking/blob/f3c0d54902086a38d07e45b0aec04404026c65e4/docs/zh/guides/09-ovpack.md#L134-L157)
- **Claude-Mem**。PR #6869 于 2026-12-07T14:06:40Z 合入。v17.2.5 于 2026-12-07T15:06:10Z 发布，注释标签指向 `a09f84e3015bcf00fcfb190c4c1dbad216f7e082`。固定源码观测截至 2026-12-07T16:03:49.773Z，证据 `code_inspected`。[发行](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.5) · [PR](https://github.com/thedotmack/claude-mem/pull/6869) · [安装器回退](https://github.com/thedotmack/claude-mem/blob/a09f84e3015bcf00fcfb190c4c1dbad216f7e082/src/npx-cli/commands/install.ts#L3343-L3367) · [浏览器入口](https://github.com/thedotmack/claude-mem/blob/a09f84e3015bcf00fcfb190c4c1dbad216f7e082/src/ui/my-work/src/setup/screens/checkout-screen.tsx#L156-L163)
- **Hindsight AMB**。默认分支提交 `86023a61c12023fcb11abc8ffb86911e7bfa0ded` 及其固定源码于 2026-12-07T16:03:51.809Z 前观测到，证据 `code_inspected`。当轮完整增量查询未观察到 GitHub Release。[默认分支提交](https://github.com/hindsightai/agent-memory-benchmark/commit/86023a61c12023fcb11abc8ffb86911e7bfa0ded) · [CL-Bench 配置映射](https://github.com/hindsightai/agent-memory-benchmark/blob/86023a61c12023fcb11abc8ffb86911e7bfa0ded/src/memory_bench/modes/clbench.py#L28-L85) · [Hermes 对照配置](https://github.com/hindsightai/agent-memory-benchmark/blob/86023a61c12023fcb11abc8ffb86911e7bfa0ded/clbench/systems/_amb/hermes.py#L512-L579) · [TriageBench 评分与反馈](https://github.com/hindsightai/agent-memory-benchmark/blob/86023a61c12023fcb11abc8ffb86911e7bfa0ded/src/memory_bench/modes/triage.py#L1-L35)
- 本轮取得五个变动 HEAD 的比较。Letta Code 的后台容量范围变更、TencentDB Agent Memory 的中文说明更新，以及 OpenViking v0.5.8 的其他改动均留待审读。

</details>
