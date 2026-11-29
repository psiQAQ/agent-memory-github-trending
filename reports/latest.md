# Agent Memory 简报｜2026-11-30

Letta Code 合并了共享技能发现修复。后端禁用远程 MemFS 时，跳过隐式云端查找。
Cognee MCP 的手动发布流程已接纳 dev 分支，仍上传到同一个 PyPI 包。
依赖共享技能的团队可核对后端能力和仓库清单来源。安装 Cognee MCP 时可核对包版本对应的源码标签。

## 已确认合并/发布的变更

| 项目 | 变化 | 状态 | 影响与行动 |
| --- | --- | --- | --- |
| [Letta Code](https://github.com/letta-ai/letta-code/commit/120685984d8f132acc1fd93656a6b715a9e44a85) | 后端关闭远程 MemFS 时，跳过共享技能的隐式云端仓库查找 | 已合并，发行包含关系待核实 | 使用附属仓库技能时，先检查后端能力以及仓库清单是否由调用方传入。 |
| [Cognee MCP](https://github.com/topoteretes/cognee/commit/f63e43e4bc7df671ed3ca32a3dc4cdec616fb805) | 手动发布流程接受 dev 分支 | 已合并，实际分发待核实 | 消费方可从 PyPI 版本对应的源码标签核对构建来源。 |

### 适用条件

**Letta Code**。没有显式提供附属仓库清单时，客户端先检查后端的 `remoteMemfs` 能力，再走 Letta Cloud 判断。能力关闭、Cloud 判断为假或该判断抛错时，返回空的共享技能目录。传入仓库清单时仍按该清单走本地挂载发现。本地代理继续提前跳过共享发现。通过能力检查但查询仓库失败时，沿用上次成功清单并保留错误。

**Cognee MCP**。`release_mcp.yml` 仍需手动触发，只接受 `main` 或 `dev`。两个分支使用同一个 PyPI 项目 `cognee-mcp` 和标签命名空间 `cognee-mcp-v*`。流程在构建前检查版本、标签和锁文件，生成构建溯源证明后上传，并在上传成功后打标签。上传使用发布 token 或已注册的 Trusted Publishing。实际上传和分发产物仍待核实。

## Star 变化

UTC 时间。相邻实测分别相隔约 23.94 小时。7 日与 30 日分别采用目标时间 ±6 小时内最接近的真实观测。

| 项目 | 前次观测 | 本次观测 | 本次 Stars | 相邻净变化 | 7 日基线与净变化 | 30 日基线与净变化 |
| --- | --- | --- | ---: | ---: | --- | --- |
| Letta Code | 11-28 16:03:37 | 11-29 15:59:53 | 3931 | +3 | 11-22 16:21:55，6.985 日，+37 | 10-30 16:02:08，29.998 日，+190 |
| Cognee | 11-28 16:04:06 | 11-29 16:00:23 | 33712 | +25 | 11-22 16:22:24，6.985 日，+250 | 10-30 16:04:20，29.997 日，+785 |

## 新候选线索对比

下列机制来自搜索描述。实现、依赖和评测资产待核实。

| 线索 | 描述中的机制 | 许可证（搜索元数据） | 待核实 |
| --- | --- | --- | --- |
| [AgentDream](https://github.com/mvplab-ai/agentdream) | 从会话证据合并重复记忆、更新过期资料 | MIT | 修改生效方式、宿主及模型依赖 |
| [Consolidation Drift Meter](https://github.com/Amna-Raheeba/consolidation-drift-meter) | 逐轮与基准事实比对，记录内容漂移和来源 | MIT | 基准事实构造、分类规则和评分代码 |
| [LongMemOS Benchmarks](https://github.com/LongmemOS/longmemos-benchmarks) | 提供跨多个长程记忆基准的逐题核对线索 | 未核实 | 数据许可、固定评测拆分与公开复核入口 |

本轮覆盖 24 个登记项目的元数据、HEAD 和完整增量 Release，完成两项静态源码审读。两条无 Star 门槛的查询各读首页，共 40 条结果。技术效果仍需实际运行验证。[W48 周报](../reports/weekly/2026-W48.md)

<details markdown="1"><summary>证据与时间</summary>

批次 `20261129T155837Z-local`。来源观测截至 2026-11-29T16:00:44.335Z。两项变更均为 `code_inspected`。

- **Letta Code**。合并提交于 2026-11-28T16:21:51Z，源码观测截至 2026-11-29T16:02:48.159Z。当前增量发行列表中最新为 v0.34.72，Git 标签指向 `e8a2d05ecc6615f7fe1f8475a463ca61bc1103e1`。[合并提交](https://github.com/letta-ai/letta-code/commit/120685984d8f132acc1fd93656a6b715a9e44a85) · [技能入口](https://github.com/letta-ai/letta-code/blob/ac7f6962fecd5dd3af9d39c5827b87451b3bc53e/src/agent/client-skills.ts#L583-L590) · [能力检查与回退](https://github.com/letta-ai/letta-code/blob/ac7f6962fecd5dd3af9d39c5827b87451b3bc53e/src/agent/shared-memory-skills.ts#L116-L153) · [Cloud 判断](https://github.com/letta-ai/letta-code/blob/ac7f6962fecd5dd3af9d39c5827b87451b3bc53e/src/agent/memory-filesystem.ts#L539-L548) · [上游回归用例设计](https://github.com/letta-ai/letta-code/blob/ac7f6962fecd5dd3af9d39c5827b87451b3bc53e/src/agent/client-skills-shared-memory.test.ts#L345-L365) · [此前已观测发行](https://github.com/letta-ai/letta-code/releases/tag/v0.34.72)
- **Cognee MCP**。合并提交于 2026-11-28T20:56:50Z，源码和提交观测截至 2026-11-29T16:01:39.881Z。[合并提交](https://github.com/topoteretes/cognee/commit/f63e43e4bc7df671ed3ca32a3dc4cdec616fb805) · [触发与重复版本拒绝](https://github.com/topoteretes/cognee/blob/f63e43e4bc7df671ed3ca32a3dc4cdec616fb805/.github/workflows/release_mcp.yml#L23-L25) · [分支与版本检查](https://github.com/topoteretes/cognee/blob/f63e43e4bc7df671ed3ca32a3dc4cdec616fb805/.github/workflows/release_mcp.yml#L59-L93) · [上传及标签顺序](https://github.com/topoteretes/cognee/blob/f63e43e4bc7df671ed3ca32a3dc4cdec616fb805/.github/workflows/release_mcp.yml#L138-L177) · [上游发布说明](https://github.com/topoteretes/cognee/blob/f63e43e4bc7df671ed3ca32a3dc4cdec616fb805/docs/supply_chain_provenance.md#L59-L79)
- 两条搜索分别于 2026-11-29T16:00:42.705Z 和 16:00:44.335Z 返回，均有下一页。

</details>
