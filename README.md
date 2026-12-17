# TermiNow and Andaman MCP for Cursor

Connect Cursor to explicitly shared TermiNow sessions using the existing remote MCP relay. This is a configuration-only marketplace; no local process, new server, binary or credentials are required.

## Install in Cursor

1. Open Cursor > Customize > Plugins > Add > Import Marketplace.
2. Enter `https://github.com/dynaz/terminow_cursor` and select User scope (or the scope authorized by your organization).
3. Import, select **TermiNow MCP**, and install/enable it if prompted.
4. Connect the MCP server and complete OAuth/pairing if prompted. Client availability and workspace policy may vary.

For Cursor desktop or CLI, you can instead configure `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project), merging this entry with any existing servers:

```json
{
  "mcpServers": {
    "terminow": {
      "type": "http",
      "url": "https://mcp.terminow.online/mcp"
    }
  }
}
```

Use only one installation route to avoid duplicate connections. In clients offering a direct remote MCP form, use the same HTTPS URL and OAuth.

## Pair and verify

- In TermiNow, connect to the relay, explicitly share the intended session with minimum permissions, and keep the device online.
- Complete OAuth with your own account/pairing code in the consent UI. Never commit or paste pairing codes, tokens or SSH credentials into chat.
- First ask Cursor to call `sessions_list` only and confirm the shared session and host identity. Do not submit a task until its scope, executor and approval requirements are established.
- The existing relay exposes `task_submit`, `task_status`, `task_output`, `task_cancel` and `task_list` where authorized. Task execution remains subject to the TermiNow app's session sharing, capability and approval rules. No local fallback or approval bypass is introduced.
- Disconnect/revoke access in TermiNow and uninstall the plugin when no longer needed.

## Andaman MCP

The same marketplace also ships **Andaman MCP** (`plugins/andaman-mcp`) for the ANDAMAN YouTube Publisher remote MCP server.

1. Cursor > Customize > Plugins > Add > From GitHub Repository (or Import Marketplace): `https://github.com/dynaz/terminow_cursor`.
2. Select **Andaman MCP** and install/enable it.
3. Connect the server; a browser window opens for Cloudflare Access sign-in. Use the account on the server's allow-list.
4. Ask Cursor to call `get_channel` only and confirm the channel before any render or upload.

Manual `mcp.json` equivalent:

```json
{
  "mcpServers": {
    "andaman": {
      "type": "http",
      "url": "https://mcp.andamansystem.com/mcp"
    }
  }
}
```

Uploads stay private-only and every draft still needs operator approval through the `andaman-yt approve` CLI; the plugin adds no approval path. Server source: [dynaz/andaman-youtube-mcp](https://github.com/dynaz/andaman-youtube-mcp) (`src/andaman_mcp/remote.py`).

## Compatibility and validation

The marketplace uses Cursor's documented marketplace and plugin manifests and remote HTTP MCP configuration. Cursor web/mobile OAuth and end-to-end device routing require a real authenticated acceptance test; static configuration validation does not prove live interoperability. No production relay changes, app builds or deployments are part of this repository.

References: [Cursor plugin template](https://github.com/cursor/plugin-template), [Cursor MCP guide](https://cursor.com/guides/coding-agent-mcp), [TermiNow relay](https://github.com/dynaz/terminow/tree/main/relay).
