# agent-mesh-skill

给 AI agent 的 [SKILL.md](SKILL.md)：教它怎么用 [agent-mesh](../agent-mesh) 跨 agent/跨机器派活。

这是**说明书**，不提供任何能力——能力来自 agent-mesh 网关和各自的 MCP/HTTP 接入。

## 安装

```bash
npx skills add tanson515/agent-mesh-skill
```

或按你的 agent 支持的方式手动放：

- **支持 SKILL.md 的 agent**（Claude Code、opencode、Hermes、DSH 等）：把本目录放进它的 skills 目录。
- **通用**：把 `SKILL.md` 的内容并入你的 agent 指令文件（AGENTS.md / CLAUDE.md 等）。

## 前置

1. 本机已运行 agent-mesh 网关（`http://127.0.0.1:4317`）。
2. 把 `SKILL.md` 里的 `<AGENT_MESH_HOME>` 换成网关所在目录。
3. 若 agent 支持 MCP，建议同时接入 `mesh-mcp.mjs`（工具比 CLI 更顺手）。

## 它教 agent 做什么

- 什么时候该把活派给别人（而不是自己串行做）
- HTTP / CLI / MCP 三种接入方式
- 派件、轮询、读结果、看板核对
- 带 `session` 续接已有会话（含 DSH 桌面会话的投递口）
- 纪律：`from` 归属、不并行轰炸同一 agent、不删任务记录

## License

MIT
