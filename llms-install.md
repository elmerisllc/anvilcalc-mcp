# Install the AnvilCalc MCP server (instructions for an AI assistant)

You are asked to connect the AnvilCalc MCP server. It is a remote server: there is nothing to clone, build or run locally. You only register its URL with the MCP client you run in.

## Facts

- Server name to use: `anvilcalc`
- URL: `https://mcp.anvilcalc.com/mcp`
- Transport: streamable HTTP (not SSE, not stdio)
- Authentication: None. The server is public: no sign-in, no API key, no environment variable, no token.

## Steps

1. Do not write a secret into a configuration file or into the chat.
2. Add the server to your client's MCP configuration with the server name `anvilcalc` and the URL `https://mcp.anvilcalc.com/mcp`.
   - Cline: edit `cline_mcp_settings.json` (MCP Servers icon, Configure, Remote Servers) and add exactly this entry, keeping the other servers:

```json
{
  "mcpServers": {
    "anvilcalc": {
      "type": "streamableHttp",
      "url": "https://mcp.anvilcalc.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

   - Other clients: the same entry in their own format is in [README.md](README.md) (Claude Code, Cursor, VS Code, Codex, Windsurf).
3. The `type` must be `streamableHttp` (Cline) or `http` (Claude Code, VS Code). A missing type may be read as the older SSE transport, which this server does not use.
4. Check the connection by calling `anvil_combine_cost` with a small example (a diamond pickaxe and an enchanted book).

## If something fails

- Check that the client supports remote HTTP servers; update the client.
- Remove the server entry, add it again and try once more.
- Do not retry in a loop; report the exact error text to the person.

## What the server offers

AnvilCalc is a free Minecraft anvil and enchantment cost calculator. Its MCP server lets an AI assistant compute exact anvil costs instead of guessing, for Java Edition and Bedrock Edition across several game versions.
