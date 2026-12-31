# Connecting

Both endpoints use Streamable HTTP and need no sign-in. They are stateless: each POST gets one
JSON response, there is no session id, and there is no server-to-client stream.

| Endpoint | Tools | Use it for |
| --- | --- | --- |
| `https://control.ampdat.com/mcp` | all five | Claude, Claude Code, any MCP client |
| `https://control.ampdat.com/free/mcp` | the four free tools | ChatGPT, or any client that should never see a price |

The free endpoint's descriptions, instructions and results never mention a price or a purchase.

## Claude (web, desktop, mobile)

1. Open Settings, then Connectors, then Add custom connector.
2. Enter the URL `https://control.ampdat.com/mcp`.
3. Leave the OAuth fields empty.

## Claude Code

```bash
claude mcp add --transport http ampdat-control https://control.ampdat.com/mcp
```

Or, inside Claude Code, install the plugin from this repository. It adds both the server and the
`check-control` skill:

```
/plugin marketplace add ampdat/control
/plugin install ampdat-control@ampdat
```

## ChatGPT

1. Turn on developer mode.
2. Add a connector with the URL `https://control.ampdat.com/free/mcp`.
3. Choose "No authentication".

## Codex CLI

```bash
codex mcp add ampdat-control --url https://control.ampdat.com/mcp
```

Use `https://control.ampdat.com/free/mcp` instead if you want only the four free tools.

## Gemini CLI

```bash
gemini mcp add --transport http ampdat-control https://control.ampdat.com/mcp
```

Or add it directly to `~/.gemini/settings.json` (use `/free/mcp` for free tools only):

```json
{
  "mcpServers": {
    "ampdat-control": {
      "httpUrl": "https://control.ampdat.com/mcp"
    }
  }
}
```

## Antigravity

Add Ampdat Control to your Antigravity MCP config (`mcp_config.json`):

```json
{
  "mcpServers": {
    "ampdat-control": {
      "serverUrl": "https://control.ampdat.com/mcp"
    }
  }
}
```

Use `https://control.ampdat.com/free/mcp` if you want only the four free tools.

## Python (official SDK, `mcp` 2.x)

```python
from mcp import Client

async with Client("https://control.ampdat.com/mcp") as client:
    result = await client.call_tool(
        "get_control_state", {"address": "0xbeef01735c132ada46aa9aa4c54623caa92a64cb"}
    )
    print(result.structured_content["summary"])
```

## MCP Inspector

```bash
npx @modelcontextprotocol/inspector --cli https://control.ampdat.com/mcp --transport http --method tools/list
```

## Without MCP

Every covered contract has a free page for people at
`https://control.ampdat.com/ethereum/<address>` or `https://control.ampdat.com/base/<address>`.
All MCP tools accept an optional `chain` parameter (`"ethereum"`, default, or `"base"`). For Base,
coverage is L2 contract-level governance only; OP-Stack L1 rollup, bridge, and sequencer upgrade
authorities on Ethereum L1 are outside v1 scope. The same facts are available over HTTP; see
[api.md](api.md).
