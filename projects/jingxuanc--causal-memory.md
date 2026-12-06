# JingxuanC/causal-memory

Rust 本地记忆库与 MCP 服务，在 SQLite 中保留事实和决策–结果关系。

## 记忆机制

[SQLite schema](https://github.com/JingxuanC/causal-memory/blob/b05d671fc45d1f73c99c36a58f05c0bdd673cb88/crates/causal-memory/src/store/mod.rs)把原始会话日志与可检索片段分表，[写入代码](https://github.com/JingxuanC/causal-memory/blob/b05d671fc45d1f73c99c36a58f05c0bdd673cb88/crates/causal-memory/src/store/write.rs)保存带类型的 `caused`、`enabled`、`prevented` 等关系。[检索入口](https://github.com/JingxuanC/causal-memory/blob/b05d671fc45d1f73c99c36a58f05c0bdd673cb88/crates/causal-memory/src/store/retrieve/mod.rs)提供关键词、语义、实体与多跳关系查询。边类型表示系统记录的关系，因果判断的可靠性仍需实验核实。

## 部署和依赖

[Rust workspace](https://github.com/JingxuanC/causal-memory/blob/b05d671fc45d1f73c99c36a58f05c0bdd673cb88/Cargo.toml)使用 bundled SQLite。[CLI](https://github.com/JingxuanC/causal-memory/blob/b05d671fc45d1f73c99c36a58f05c0bdd673cb88/crates/causal-memory-cli/src/lib.rs)默认启动 stdio MCP，数据库路径可配置。语义功能取决于所用构建和模型配置。此处已核对本地存储和入口，离线运行及宿主接入待实测。

## 评测证据

从 [MemDev-Bench v1 附录 F 表 9](https://arxiv.org/html/2610.27524v1) 的参评名单发现。该表覆盖相关历史条件下的固定 150 项任务，每个参评系统只运行一次。[上游 AMC 说明](https://github.com/JingxuanC/causal-memory/blob/b05d671fc45d1f73c99c36a58f05c0bdd673cb88/docs/benchmarks/amc-2026.md)指出第一周期另用了参评检索实现。这里的固定源码、MemDev-Bench 参评配置和 AMC 服务分别保留证据。

## 登记信息

| 字段 | 登记记录 |
| --- | --- |
| 状态 | tracked / engineering |
| 仓库 ID | 1312924592 |
| 创建时间（UTC） | 2026-07-26T15:37:51Z |
| 首次发现（UTC） | 2026-11-17T08:45:22.765Z |
| 首次公开 | 未核实 |
| 审读版本 | [固定提交](https://github.com/JingxuanC/causal-memory/tree/b05d671fc45d1f73c99c36a58f05c0bdd673cb88)，证据观察至 2026-11-17T08:47:44.561Z |
| 观察到的 GitHub Release | [v0.10.0](https://github.com/JingxuanC/causal-memory/releases/tag/v0.10.0)，发布于 2026-10-16T07:12:13Z |
| 许可证 | [固定版本 LICENSE](https://github.com/JingxuanC/causal-memory/blob/b05d671fc45d1f73c99c36a58f05c0bdd673cb88/LICENSE)，GitHub API 识别为 Apache-2.0 |
| 证据等级 | code_inspected；尚无本仓库运行或评测结果 |

Release 记录用于建立跟踪基线。每日采集将分别记录元数据、默认分支 HEAD 和完整增量 Release。

## 2026-12-07｜图检索修正共现边的权重递推

图检索有种子且启用权重更新时，已有有效共现边先保留旧权重的 99.5%，两个端点都被激活时再加 0.02，上限为 2.0。默认图检索入口启用更新，内部新颖性检测显式关闭。 默认种子权重为 0.2 时，第一次共同激活由旧式的 0.021 变为 0.219。数值来自公式推导，修改作用于内存图中的有效共现边。 没有种子时图检索直接返回空结果。持久化与召回效果仍待独立验证。

修复于 2026-12-06T04:14:48Z 合入默认分支。固定源码观测截至 2026-12-06T16:03:08.517Z，证据为 `code_inspected`。增量查询返回的既有 Release 为 v0.10.0，本次改动的发行包含关系待核实。[合入提交](https://github.com/JingxuanC/causal-memory/commit/9d1319f1e6c2846ecf4caed92b5bd280fca1b3f1) · [图检索入口](https://github.com/JingxuanC/causal-memory/blob/9d1319f1e6c2846ecf4caed92b5bd280fca1b3f1/crates/causal-memory/src/hippocampus/mod.rs#L526-L553) · [调用与参数](https://github.com/JingxuanC/causal-memory/blob/9d1319f1e6c2846ecf4caed92b5bd280fca1b3f1/crates/causal-memory/src/hippocampus/mod.rs#L677-L697) · [权重递推](https://github.com/JingxuanC/causal-memory/blob/9d1319f1e6c2846ecf4caed92b5bd280fca1b3f1/crates/causal-memory/src/hippocampus/mod.rs#L1038-L1054) · [权重上限](https://github.com/JingxuanC/causal-memory/blob/9d1319f1e6c2846ecf4caed92b5bd280fca1b3f1/crates/causal-memory/src/hippocampus/utils.rs#L4) · [回归用例设计](https://github.com/JingxuanC/causal-memory/blob/9d1319f1e6c2846ecf4caed92b5bd280fca1b3f1/crates/causal-memory/tests/advanced_dynamics.rs#L224-L261) · [既有 Release](https://github.com/JingxuanC/causal-memory/releases/tag/v0.10.0)。

[本轮简报](../reports/briefs/20261206T155823Z-local.md)
