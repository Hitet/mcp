# Connect an AI assistant to Hitet MCP

[Tool directory](../README.md#tool-reference) · [Test your connection](#verify-the-connection) · [Troubleshooting](#troubleshooting)

Use the hosted endpoint `https://hitet.com/mcp`. Your client handles the connection and sign-in. Opening the endpoint in a browser alone does not test MCP. If Hitet is already connected, skip to verification.

## Authentication

Use OAuth for interactive access. For clients without browser sign-in, create a personal agent token under Account settings → Agents. Store it in the client's secret manager and send it as `Authorization: Bearer <token>`. Prefer read-only access for inspection. Revoke unused tokens in Agents. Refresh discovery after upgrades.

## ChatGPT

In Plugins, choose + → Add custom MCP server. Enter Hitet and the HTTPS endpoint, choose OAuth, review permissions and create the plugin. Sign in and review discovered tools. Older clients may show Settings → Apps → Create. Workspace policies can restrict creation and write access.

[OpenAI guide to custom MCP servers](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)

## Claude

In the connector settings, add a custom connector named **Hitet** and paste the remote URL. Connect your account and enable the connector in the conversation. In a managed organization, an administrator may need to add it first.

### Claude Code

Register the server from a terminal:

```sh
claude mcp add --transport http hitet https://hitet.com/mcp
```

Open `/mcp` in Claude Code to check the connection and complete authentication if prompted.

[Claude Code MCP documentation](https://code.claude.com/docs/en/mcp)

## Cursor

Merge the following entry into your MCP configuration, for example `.cursor/mcp.json` for a project. Preserve the other entries under `mcpServers`. Enable Hitet and follow the login prompt.

```json
{
  "mcpServers": {
    "hitet": {
      "url": "https://hitet.com/mcp"
    }
  }
}
```

[Cursor MCP configuration](https://hitet.com/guides/ai-agents-mcp)

## VS Code

For a project, merge this entry into `.vscode/mcp.json`. VS Code uses the top-level key `servers`. Start Hitet from the MCP server list and review the trust prompt before signing in.

```json
{
  "servers": {
    "hitet": {
      "type": "http",
      "url": "https://hitet.com/mcp"
    }
  }
}
```

[VS Code MCP documentation](https://code.visualstudio.com/docs/agent-customization/mcp-servers)

## Codex

Add this table once to your user configuration at `~/.codex/config.toml`:

```toml
[mcp_servers.hitet]
url = "https://hitet.com/mcp"
```

If authentication is required, run `codex mcp login hitet` and follow the browser prompt. Check registration with `codex mcp list`.

[Codex MCP configuration](https://learn.chatgpt.com/docs/extend/mcp?surface=cli)

## Verify the connection

1. Ask “Use Hitet to list my workspaces. Make no changes.” Check that the expected account and team are represented.
2. Ask “Find the doc titled [your title] in Hitet and show the matching text.” Substitute a title you can open. An empty search alone does not imply a failed connection.
3. If you want to test writes, ask “Create a personal Hitet doc called MCP connection test with the text Hello from MCP. Return its link.” Open the result and check the content. This creates a real file.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| No Hitet tools appear | Verify the full URL including `/mcp`, enable the server in this session and refresh the tool list. Check whether the client supports remote HTTP servers and interactive login. |
| Login succeeds but files are missing | Confirm the signed-in account. Try a known file link with [get_file](tools.md#get_file). Search omits archived and trashed files. |
| Reads work but changes fail | Check file edit permissions, client tool approvals and organization policies. A public survey link alone does not grant access to answers. |
| A file appeared in the wrong workspace | Check the ID returned by [list_workspaces](tools.md#list_workspaces) and include it as `workspace_id` when creating a team file. |
| A write timed out | Inspect recent files or read the target before retrying. A previous call may already have created a file, appended text or copied responses. |
| A tool rejects an argument | Compare against the current server tool list. Check exact field names, nested IDs and enum values. |

Keep credentials in your client's authentication flow. Never put tokens in shared configuration files or GitHub issues.
