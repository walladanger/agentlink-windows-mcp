# AgentLink Windows MCP

A local stdio MCP server for policy-gated Windows desktop controls. It is safe to register in OpenCode and OpenBot with every capability disabled; enable only the minimum needed through environment variables.

## Tools

- `window_list` — bounded top-level window metadata.
- `window_focus` — focus one unambiguous window.
- `clipboard_read` / `clipboard_write` — bounded plain-text clipboard access.
- `ui_find` — inspect allow-listed Windows UI Automation controls.
- `ui_invoke` — invoke or toggle one matching allow-listed control.
- `opencode_models` / `opencode_session_list` — list OpenCode models and sessions.
- `opencode_run` — run an OpenCode task with `--auto`; disabled unless explicitly enabled.
- `task_status` / `task_result` — read a task from the shared task store.
- `task_cancel` — cancel a queued or running task; disabled unless explicitly enabled.
- `connection_health` — report task store location and task count.

Write operations are marked destructive in MCP metadata. Selectors are bounded and UI control types are allow-listed. Windows tools, `opencode_run` and `task_cancel` are audited; records omit text, title, name, automation-ID and message values. Values passed to PowerShell are base64-encoded, never interpolated as quoted strings.

## Local setup

Requires Node.js 20 or later:

```powershell
npm test
node index.mjs
```

Copy the object in `opencode.mcp.example.json` into the `mcp` object of OpenCode's configuration. The checked-in example keeps every Windows capability disabled. Set only the required environment variable to `1`:

- `AGENTLINK_MCP_ALLOW_WINDOW_LIST`
- `AGENTLINK_MCP_ALLOW_WINDOW_MUTATION`
- `AGENTLINK_MCP_ALLOW_CLIPBOARD`
- `AGENTLINK_MCP_ALLOW_UI_AUTOMATION`
- `AGENTLINK_MCP_ALLOW_OPENCODE_RUN` (runs an OpenCode agent that approves its own tool calls)
- `AGENTLINK_MCP_ALLOW_TASK_CONTROL` (allows `task_cancel`)

`AGENTLINK_MCP_MAX_CLIPBOARD_BYTES` defaults to 65,536 and is capped at 1 MiB. Set `AGENTLINK_MCP_AUDIT_LOG` to choose the audit-log location.

## ChatGPT and OpenBot

OpenBot can register this as a local stdio MCP with command `C:\Program Files\nodejs\node.exe` and argument `D:\GitHub\agentlink-windows-mcp\index.mjs`.

For ChatGPT, use the OpenAI Secure MCP Tunnel with this same stdio command. The tunnel keeps the local server private and requires a user-provisioned tunnel ID and runtime key; never expose this server directly to the network.
