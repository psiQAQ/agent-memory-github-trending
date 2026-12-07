# hindsightai/agent-memory-benchmark

面向现代长上下文 Agent Memory 的开放评测框架，分别观察准确率、检索/摄取耗时和 token 成本。

## 评测方式

上游 README 将流程拆成 ingest → retrieve → generate → judge，并单独记录 retrieval 与 ingestion 时间；部分 retrieval-only 数据集直接检查必须/不得召回的 memory ID 集合。仓库公开数据集接入、prompt、scoring logic 和运行 harness。

## 适用性

相对于仅面向长对话问答的记忆测试，该项目明确增加 Agent 场景并跟踪成本与速度，因此作为 benchmark 类项目补充工程项目占比较高的正式池。

## 登记信息

| 字段 | 登记记录 |
| --- | --- |
| 状态 | tracked / benchmark |
| 分类 | memory_benchmark / agentic_tasks / retrieval_evaluation |
| 首次发现（UTC） | 2026-09-17T16:27:32Z |
| 记录的 HEAD | `309e0065dade533f2c9c64511d20090d6cad4129` |
| 许可证 | GitHub API 未返回 SPDX；未作法律审查 |
| 证据等级 | upstream_statement；未运行评测 |

## 证据边界

[README](https://github.com/vectorize-io/agent-memory-benchmark/blob/main/README.md)；[记录的代码版本](https://github.com/vectorize-io/agent-memory-benchmark/tree/309e0065dade533f2c9c64511d20090d6cad4129)。没有执行 benchmark，未把上游结果当作独立复现。

## 2026-11-21｜LegalBench-RAG mini 增加字符级检索评测

AMB 加入 LegalBench-RAG mini，按返回证据覆盖的标注字符计算 recall@5。 已合并，已见上游结果更新。

该 split 覆盖 714 份合同与 776 道问题，每组 194 题。评估只运行检索，最多取五个结果，配置检索文本预算为 4096 tokens。评分将命中文本定位回文档，合并重叠片段，再计算覆盖的标注字符比例。默认上传中性文件名，AMB_LEGALBENCH_NAMES=original 使用语料原名。上游 #90 声称以 Hindsight fdae5ed70 与默认知识库配置重跑两种文件名设置，#83 的初始结果对应更早实现。Vectorize 同时维护 AMB 和参评系统 Hindsight，本轮仅核对协议代码和上游结果说明。

合并时间 2026-11-19T22:33:10Z，观测时间 2026-11-20T16:05:40.689Z，合并提交 5d422bea3ae4d971c84121cad2b38e6f64779401。在 2026-11-20T16:05:41.831Z 取得全部 11 个 PR 文件条目，按相关入口做静态审读。

[PR 与完整文件列表](https://github.com/vectorize-io/agent-memory-benchmark/pull/83) · [knowledge.py](https://github.com/vectorize-io/agent-memory-benchmark/blob/5d422bea3ae4d971c84121cad2b38e6f64779401/src/memory_bench/dataset/knowledge.py) · [knowledge_data.py](https://github.com/vectorize-io/agent-memory-benchmark/blob/5d422bea3ae4d971c84121cad2b38e6f64779401/src/memory_bench/dataset/knowledge_data.py) · [test_knowledge.py](https://github.com/vectorize-io/agent-memory-benchmark/blob/5d422bea3ae4d971c84121cad2b38e6f64779401/tests/test_knowledge.py) · [hindsight_knowledge.py](https://github.com/vectorize-io/agent-memory-benchmark/blob/5d422bea3ae4d971c84121cad2b38e6f64779401/src/memory_bench/memory/hindsight_knowledge.py) · [补充来源 1](https://github.com/vectorize-io/agent-memory-benchmark/pull/90) · [补充来源 2](https://github.com/vectorize-io/agent-memory-benchmark/blob/9738aa01da59cb73dae43ac0f05ea3b16a55aa99/src/memory_bench/dataset/knowledge.py)

[本轮日期稿](../reports/briefs/20261120T160119Z-local.md)。

## 2026-11-23

ATM-Bench 主表恢复 Hindsight fdae5ed70 那次摄取和检索的结果条目。 已合并，上游结果更新。

变更后的 results-manifest.json 将该条目标为 ATM-Bench 检索、1013 个查询和 recall@10。上游运行说明称 ATM-Bench 的摄取和检索均使用 fdae5ed70，ViDoRe V3 的检索另用 80bd005fc。Vectorize 同时维护该评测和 Hindsight。本次核对了结果清单和上游版本标注，压缩明细及差异原因未复核。

合并于 2026-11-21T08:24:47Z，观测于 2026-11-22T16:24:37.407Z。合并提交 f6004888820f59df2ee7b5178aae74e08b272876，PR 文件列表完整（5 个文件）。 证据等级 upstream_statement。 [PR #93](https://github.com/vectorize-io/agent-memory-benchmark/pull/93) · [results-manifest.json](https://github.com/vectorize-io/agent-memory-benchmark/blob/f6004888820f59df2ee7b5178aae74e08b272876/results-manifest.json) · [hindsight_knowledge.py](https://github.com/vectorize-io/agent-memory-benchmark/blob/f6004888820f59df2ee7b5178aae74e08b272876/src/memory_bench/memory/hindsight_knowledge.py) · [本次简报](../reports/briefs/20261122T162043Z-local.md)

## 2026-11-24

Hindsight 知识库检索评测显式请求重排。 这条变化位于 AMB 的 `hindsight-knowledge` 检索路径。每次知识库搜索都会发送 `enable_reranking: true`，请求仍携带原有 token 预算并按 `top_k` 截取结果。实际效果依赖被测服务端版本和重排器配置。Vectorize 同时维护 AMB 和 Hindsight。

本轮核对请求实现及固定默认分支提交，未测量检索分数或延迟。 提交记录日期 2026-11-23T09:01:32Z，来源读取于 2026-11-24T09:40:27.736Z。证据等级 `code_inspected`。

[固定提交](https://github.com/vectorize-io/agent-memory-benchmark/commit/01bd83f3fa5245d6be3986cfab81fdd828f26acd) · [请求参数](https://github.com/vectorize-io/agent-memory-benchmark/blob/01bd83f3fa5245d6be3986cfab81fdd828f26acd/src/memory_bench/memory/hindsight_knowledge.py#L157-L170) · [检索调用方](https://github.com/vectorize-io/agent-memory-benchmark/blob/01bd83f3fa5245d6be3986cfab81fdd828f26acd/src/memory_bench/memory/hindsight_knowledge.py#L281-L293)

## 2026-12-02｜仓库迁移

GitHub 于 2026-12-01T16:06:17.516Z 通过原登记地址回传规范名称 `hindsightai/agent-memory-benchmark`。稳定仓库 ID 为 1179100197，保留原项目卡入口和历史观测。实际迁移时间未核实。[GitHub 仓库元数据](https://api.github.com/repos/hindsightai/agent-memory-benchmark)

## 2026-12-04｜DolphinBench 的 Hermes + Hindsight 接入

默认分支已包含本项变化，发行包含关系待核实。AMB 先向 Hindsight bank 装载指定角色的历史，再让 Hermes 用 Hindsight 插件在模拟应用中完成任务。评测读取工具调用，部分检查需要模型裁判。入口仅接收 `hermes-hindsight`，执行失败、无输出或测试出错时会明确报错。当前提交提供评测入口，已有对照结果采用不同插件和环境。

DolphinBench 接入于 2026-12-03T11:50:53Z 合入，固定源码观测截至 2026-12-03T16:04:29.274Z，证据 `code_inspected`。[合入提交](https://github.com/hindsightai/agent-memory-benchmark/commit/7ac44ddfbbcafffab39af736cc91b40be33dc17c) · [固定配置和说明](https://github.com/hindsightai/agent-memory-benchmark/blob/7ac44ddfbbcafffab39af736cc91b40be33dc17c/dolphinbench/README.md) · [运行入口](https://github.com/hindsightai/agent-memory-benchmark/blob/7ac44ddfbbcafffab39af736cc91b40be33dc17c/dolphinbench/harness/run.py#L83-L105) · [错误判定](https://github.com/hindsightai/agent-memory-benchmark/blob/7ac44ddfbbcafffab39af736cc91b40be33dc17c/src/memory_bench/modes/dolphinbench.py#L37-L60)。

## 2026-12-08｜CL-Bench 与 TriageBench 的 Hermes 记忆对照

CL-Bench 的 Hermes 对照可选无记忆、原始会话日志、内置记忆及 Hindsight 的上下文注入或混合模式。默认模型为 `gpt-6-luna`，推理档位为 `high`。混合组允许覆盖插件参数和提示词。TriageBench 用独立的工单序列，并在每张工单评分后反馈正确处理方式。比较结果时应固定模型、组别、提示词和数据集。 CL-Bench 执行失败且重试耗尽时会报错，避免将无输出的运行计为零分。本轮审读未复核评测得分。

默认分支提交 `86023a61c12023fcb11abc8ffb86911e7bfa0ded` 及其固定源码于 2026-12-07T16:03:51.809Z 前观测到，证据 `code_inspected`。当轮完整增量查询未观察到 GitHub Release。[默认分支提交](https://github.com/hindsightai/agent-memory-benchmark/commit/86023a61c12023fcb11abc8ffb86911e7bfa0ded) · [CL-Bench 配置映射](https://github.com/hindsightai/agent-memory-benchmark/blob/86023a61c12023fcb11abc8ffb86911e7bfa0ded/src/memory_bench/modes/clbench.py#L28-L85) · [Hermes 对照配置](https://github.com/hindsightai/agent-memory-benchmark/blob/86023a61c12023fcb11abc8ffb86911e7bfa0ded/clbench/systems/_amb/hermes.py#L512-L579) · [TriageBench 评分与反馈](https://github.com/hindsightai/agent-memory-benchmark/blob/86023a61c12023fcb11abc8ffb86911e7bfa0ded/src/memory_bench/modes/triage.py#L1-L35)

[本轮简报](../reports/briefs/20261207T160001Z-local.md)
