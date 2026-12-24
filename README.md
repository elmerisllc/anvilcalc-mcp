# AnvilCalc MCP server

AnvilCalc is a free Minecraft anvil and enchantment cost calculator. Its MCP server lets an AI assistant compute exact anvil costs instead of guessing, for Java Edition and Bedrock Edition across several game versions.

- **Endpoint:** `https://mcp.anvilcalc.com/mcp` (streamable HTTP)
- **Website:** https://anvilcalc.com
- **Documentation:** https://anvilcalc.com/mcp
- **Sign-in:** none; the server is public and free to use

Everything is read-only computation: nothing is stored and no account exists.

This repository holds the connection guides, the logo and the registry entry for the server. The server itself runs at the endpoint above.

## What you can do

2 tools, all public.

- **Price one anvil step:** `anvil_combine_cost` combines an item with a sacrifice in the anvil (optionally renaming the result) and returns the level cost, whether the step is possible, and the resulting enchantments.
- **Find the cheapest order:** `anvil_migration_path` searches for the cheapest sequence of anvil steps that brings an item to a target set of enchantments. It respects the prior-work penalty, the per-step level cap and enchantment conflicts, can use only the books and items you actually own, and can aim for the fewest levels or the fewest prior-work steps.

### Try these prompts

- "What does it cost in levels to put Mending on a diamond pickaxe that already has Efficiency V, on Java?"
- "I have these enchanted books: Unbreaking III, Mending and Fortune III. What is the cheapest order to put them on a pickaxe?"
- "Plan the cheapest way to move my sword's enchantments onto a netherite sword on Bedrock."

## Connect

### Claude

Open the Claude connectors settings, choose Add custom connector and enter `https://mcp.anvilcalc.com/mcp`.

### ChatGPT

In ChatGPT, open Settings, then Connectors, and create a custom connector (on plans that offer custom connectors, developer mode may need to be turned on first). Enter `https://mcp.anvilcalc.com/mcp` as the server URL and choose no authentication.

### Claude Code

```bash
claude mcp add --transport http anvilcalc https://mcp.anvilcalc.com/mcp
```
To share the server with a project, add `--scope project`; it is written to `.mcp.json`:

```json
{"mcpServers": {"anvilcalc": {"type": "http", "url": "https://mcp.anvilcalc.com/mcp"}}}
```

### Cursor (now Grok Build)

Add this to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "anvilcalc": { "url": "https://mcp.anvilcalc.com/mcp" }
  }
}
```

Or paste this install link into your browser's address bar:

```
cursor://anysphere.cursor-deeplink/mcp/install?name=anvilcalc&config=eyJ1cmwiOiJodHRwczovL21jcC5hbnZpbGNhbGMuY29tL21jcCJ9
```

### VS Code and GitHub Copilot

Add this to `.vscode/mcp.json` in your workspace, or open **MCP: Open User Configuration** for all workspaces:

```json
{
  "servers": {
    "anvilcalc": { "type": "http", "url": "https://mcp.anvilcalc.com/mcp" }
  }
}
```

The same server works with GitHub Copilot agent mode in VS Code.

### OpenAI Codex

Add this to Codex's `config.toml`:

```toml
[mcp_servers.anvilcalc]
url = "https://mcp.anvilcalc.com/mcp"
```

### Windsurf (now Devin Desktop)

Add this to `~/.config/devin/mcp_config.json` (user) or `.devin/mcp_config.json` (project) for Devin Desktop, formerly Windsurf:

```json
{
  "mcpServers": {
    "anvilcalc": { "url": "https://mcp.anvilcalc.com/mcp" }
  }
}
```

Older Windsurf versions read `~/.codeium/windsurf/mcp_config.json` and use `"serverUrl"` instead of `"url"`.

### Cline

Open the MCP Servers icon in Cline, choose **Configure**, then the **Remote Servers** tab, and add the server with the transport Streamable HTTP. The equivalent entry in `cline_mcp_settings.json`:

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

An AI assistant can follow [llms-install.md](llms-install.md) instead.

### Any other MCP client

Use the endpoint `https://mcp.anvilcalc.com/mcp` with the streamable HTTP transport.

## Registry

Published in the official MCP registry as `com.anvilcalc/anvilcalc`; the entry is in [server.json](server.json).

## Help and security

See [SUPPORT.md](SUPPORT.md) for help and [SECURITY.md](SECURITY.md) to report a vulnerability.

## License

The text in this repository is under the [MIT License](LICENSE). The AnvilCalc name and logo are marks of Elmeris LLC and are not covered by that license.
