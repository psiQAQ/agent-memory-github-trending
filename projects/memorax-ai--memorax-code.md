# memorax-ai/memorax-code

面向 Coding Agent 的记忆插件，组合云端工程经验检索、本地仓库知识和用户习惯。

## 记忆机制

[宿主 Hook 接入](https://github.com/memorax-ai/memorax-code/blob/89c7c041dd56d713c7a968d27c5ac8c543c206bf/packages/ts/memorax-code-backend/src/memory/service.ts)将 Codex、Claude Code 等宿主的会话事件交给本地 Backend。[自动回写路径](https://github.com/memorax-ai/memorax-code/blob/89c7c041dd56d713c7a968d27c5ac8c543c206bf/packages/ts/memorax-code-backend/src/memory/automatic-writeback.ts)对会话内容做有界处理，按配置和仓库作用域决定是否发送。[MemoraX 适配器](https://github.com/memorax-ai/memorax-code/blob/89c7c041dd56d713c7a968d27c5ac8c543c206bf/packages/ts/memorax-code-backend/src/provider/memorax/adapter.ts)调用远端 Add/Search 服务。[Repo Memory](https://github.com/memorax-ai/memorax-code/blob/89c7c041dd56d713c7a968d27c5ac8c543c206bf/packages/ts/memorax-code-adapter-common/src/repo-memory/repo-memory-shared-bundle.mjs)依据本地远端跟踪分支管理共享仓库知识，供不同 worktree 复用。用户偏好及流程记忆的本地保存规则见[固定 README](https://github.com/memorax-ai/memorax-code/blob/89c7c041dd56d713c7a968d27c5ac8c543c206bf/README.md)。

## 部署和依赖

[npm 包](https://github.com/memorax-ai/memorax-code/blob/89c7c041dd56d713c7a968d27c5ac8c543c206bf/packages/npm/memorax-code/package.json)提供 CLI 和宿主入口。云端 Coding Memory 需要 MemoraX 用户标识和 API 凭据，缺失时[配置解析](https://github.com/memorax-ai/memorax-code/blob/89c7c041dd56d713c7a968d27c5ac8c543c206bf/packages/ts/memorax-code-backend/src/provider/memorax/config.ts)返回失败。上游说明完成配置后会启用自动回写，支持的宿主默认保留本地 trace，具体记录内容随宿主和配置变化。MIT 范围对应客户端仓库，云端服务内部存储与模型未核实。

## 评测证据

由用户提供线索。[上游跨会话示例](https://github.com/memorax-ai/memorax-code/blob/89c7c041dd56d713c7a968d27c5ac8c543c206bf/README.md)用于说明预期操作。[Agent Memory Leaderboard 第一周期](https://agentmemoryleaderboard.ai/home)的 Coding 表登记的是 `MemoraX v0.5` 参评 API，其版本与本项目卡所审查的公开插件不同，榜单结果只对应参评 API。

## 登记信息

| 字段 | 登记记录 |
| --- | --- |
| 状态 | tracked / engineering |
| 仓库 ID | 1318893208 |
| 创建时间（UTC） | 2026-08-01T02:13:37Z |
| 首次发现（UTC） | 2026-11-17T08:45:21.870Z |
| 首次公开 | 未核实 |
| 审读版本 | [固定提交](https://github.com/memorax-ai/memorax-code/tree/89c7c041dd56d713c7a968d27c5ac8c543c206bf)，证据观察至 2026-11-17T08:49:14.514Z |
| 观察到的 GitHub Release | [v0.1.23](https://github.com/memorax-ai/memorax-code/releases/tag/v0.1.23)，发布于 2026-11-12T01:35:56Z |
| 许可证 | [固定版本 LICENSE](https://github.com/memorax-ai/memorax-code/blob/89c7c041dd56d713c7a968d27c5ac8c543c206bf/LICENSE)，GitHub API 识别为 MIT |
| 证据等级 | code_inspected；尚无本仓库运行或评测结果 |

Release 记录用于建立跟踪基线。每日采集将分别记录元数据、默认分支 HEAD 和完整增量 Release。

### 2026-12-10 · Pi 适配接入会话记忆写回

Pi 扩展先核对本机已启用的适配状态与对应版本，npm 包要求 Node.js 20 或更新版本。自动写回要求已保存的会话、唯一匹配的交互或 RPC 输入以及完成的助手输出。临时会话、切换分支和中断的轮次会跳过或以中断状态结束。后端接受排队后，仍需检查最终写回结果。

Memorax Code · code_inspected · 发布 2026-12-09T06:42:46Z，补充证据观测 2026-12-09T16:01:46.553Z 至 2026-12-09T16:03:37.872Z。 [发行](https://github.com/memorax-ai/memorax-code/releases/tag/v0.1.27) · [npm 入口与 Node 要求](https://github.com/memorax-ai/memorax-code/blob/f706b56b7c762152c70da22286d7be25d0adca72/packages/npm/memorax-code/package.json#L41) · [启停判定](https://github.com/memorax-ai/memorax-code/blob/f706b56b7c762152c70da22286d7be25d0adca72/packages/ts/memorax-code-pi-adapter/src/runtime-observation.mjs#L7) · [会话入口](https://github.com/memorax-ai/memorax-code/blob/f706b56b7c762152c70da22286d7be25d0adca72/packages/ts/memorax-code-pi-adapter/src/extension.mjs#L96) · [写回判定](https://github.com/memorax-ai/memorax-code/blob/f706b56b7c762152c70da22286d7be25d0adca72/packages/ts/memorax-code-pi-adapter/src/extension.mjs#L167) · [后端](https://github.com/memorax-ai/memorax-code/blob/f706b56b7c762152c70da22286d7be25d0adca72/packages/ts/memorax-code-backend/src/clients/pi/memory-hook-runtime.ts#L128)


## 2026-12-11 补充核对

Procedure Memory 提醒改为主题目录。已发布 v0.1.28。支持原生提醒的会话按配置间隔收到目录索引，默认从首轮起每 5 轮触发一次。主题行取文件名、标题和适用场景，缺少场景时可取正文首行。构建器扫描全局记忆目录下的直接 Markdown 文件，最多检查 100 个文件，索引限 6,000 字符。目录缺失时不生成索引，跳过无法读取、符号链接或超过 64 KiB 的主题。发行注释 tag 指向已检查的提交。

- 证据等级 `code_inspected`。发布 2026-12-10T02:45:00Z，来源观测 2026-12-10T16:19:39.070Z 至 2026-12-10T16:20:48.477Z。 [主要来源](https://github.com/memorax-ai/memorax-code/releases/tag/v0.1.28) · [目录构建](https://github.com/memorax-ai/memorax-code/blob/24fd5769a2cbb8602d82b07bfadfdc3ecfd8addc/packages/ts/memorax-code-adapter-common/src/personal-memory/procedure-memory-context.mjs#L13) · [提醒配置](https://github.com/memorax-ai/memorax-code/blob/24fd5769a2cbb8602d82b07bfadfdc3ecfd8addc/docs/configuration.md#L1359) · [v0.1.28 注释 tag](https://api.github.com/repos/memorax-ai/memorax-code/git/tags/d092bd768338f758e96ddb61ccea54c8c0fa906a)
