---
name: agent-mesh
description: 跨机器/跨 agent 指挥：把任务转给本机或另一台机器上的 DSH / opencode / Hermes / Codex 执行并取回结果。
whenToUse: 用户要求“让另一台机器/某个 agent 干活”、把任务转给别的 agent、跨机跑命令、或查询总线里有哪些 agent/会话/任务时。
---

# agent-mesh（跨机器 agent 任务总线）

- 网关目录：`<AGENT_MESH_HOME>`（克隆 agent-mesh 的目录，例如 `~/agent-mesh`）
- 网关地址：`http://127.0.0.1:4317`（本机）；跨机时 agent 名写 `机器名/agent`，如 `d70/opencode`

## 前置检查

1. `node "$AGENT_MESH_HOME/mesh.mjs" health` 能通 → 网关在跑。
2. 不通就先启动网关：`node "$AGENT_MESH_HOME/gateway.mjs"`（Windows 可用 `start-mesh.ps1`）。
3. 还不通看 gateway 的 stdout（用 `start-mesh.ps1` 启动时会重定向到 `data/gateway.log`，直接 `node gateway.mjs` 只打到控制台）。

## 优先用 MCP 工具

如果当前 agent 已接入 `mesh` MCP，优先用原生工具，不要先开终端：

- `list_agents`：看有哪些 agent / 远端是否在线
- `send_task`：发任务（默认等到结果；长任务用 `wait:false` + `get_task`）
- `get_task`、`list_sessions`、`list_tasks`

只有 MCP 工具不可用时，才退回 CLI。

## 常用命令（在 `<AGENT_MESH_HOME>` 下）

```bash
node mesh.mjs agents                          # 本机 agent + 远端在线状态
node mesh.mjs send opencode "看一下项目状态"    # 异步：先返回 taskId，再自动等待
node mesh.mjs send hermes "帮我查下 X"
node mesh.mjs send codex "改一下这个 bug"
node mesh.mjs send dsh "只回复 OK"
node mesh.mjs send "d70/opencode" "在 D70 上跑测试"   # 跨机
node mesh.mjs sessions opencode --limit 10     # 列会话（拿 session id 续聊）
node mesh.mjs tasks --limit 10                 # 最近任务
node mesh.mjs wait <taskId>                    # 等某个任务
```

带会话续聊：`--session <id>`；指定目录：`--cwd <path>`；指定模型：`--model provider/model`。

## 什么时候用它

- 用户明确说“让另一个 agent / 另一台机器干” → 必须用 mesh，不要自己硬做。
- 长任务（视频、批量脚本）：先拿 taskId 汇报，再等结果，不要傻等。
- 需要跨机文件：先确认目标机网关在线（`agents` 里 online），文件路径用目标机本地路径。

## 注意

- 各 agent 启动耗时不同：DSH headless 5–10 秒、Hermes 60 秒起步、opencode/Codex 十几秒。
- 同一 agent 并发多任务可能互相干扰；需要并行时用不同 session 或不带 session。
- 任务结果落在 `data/tasks/<id>.json`，可直接读。
- **统一看板**：`http://127.0.0.1:4317/dashboard`，一屏看全部调用（流向/状态/耗时/指令/结果，
  可搜索、筛选、点行看详情，自动刷新）。数据接口 `GET /dashboard/data?limit=500`。
  调用方字段 `from` 由客户端传：MCP 默认 `dsh`，CLI 默认 `cli`，可用 `AGENT_MESH_CALLER` 覆盖。
- 跨机前确认两边 `token` 一致、网关监听的不是仅回环地址。
- 网关地址/令牌可用环境变量覆盖：`AGENT_MESH_URL`、`AGENT_MESH_TOKEN`；`send` 的 `timeoutMs` 默认 30 分钟，长任务要显式调大。
- **会话可见性**：Hermes 适配器新建会话带 `--source cli`（`agents.json` 的 `source` 可改），
  任务会在 Hermes 桌面版作为普通会话出现；codex 适配器在 `codex exec` 结束后会把该 thread 的来源
  从 `exec` 改标成 `cli`（Codex 桌面的 thread 列表白名单不含 exec），**下次启动 Codex 桌面**可见。
- **续接会话**：`send` 带 `session` 时，Hermes/opencode/codex 走各自原生 resume；DSH 走宿主投递口
  `POST http://127.0.0.1:3560/dsh-mesh/inject`（配套插件 dsh-mesh-inject，调 `sessionController.prompt`，
  不挑 preset），失败自动回退 headless。默认 `waitTurn=true`：等这一轮跑完并把回复原文带回；
  `waitTurn:false` 只投递不等。
