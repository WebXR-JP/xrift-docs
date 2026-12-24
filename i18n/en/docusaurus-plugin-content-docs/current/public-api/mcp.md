---
sidebar_position: 2
---

# Use XRift from AI (MCP)

[`@xrift/mcp`](https://github.com/WebXR-JP/xrift-mcp) is an MCP server that lets AI assistants such as Claude use XRift. You can find worlds and events, create instances, and more, just by asking in plain language.

- "What are the three most popular worlds this week?"
- "Are there any instances with people in them right now?"
- "List the events through the end of the year."
- "Are any of my friends online?"
- "Create a friends-only instance of this world."
- "Switch my avatar."

:::note
To build worlds or items with AI, see [Building Worlds with AI Agents](/guides/ai-agents).
:::

## Requirements

- An XRift account
- Node.js 20 or later
- An AI app that runs on your computer and supports MCP (Claude Code, Claude Desktop, etc.)

It does not work with Claude on the web or on mobile yet.

## 1. Create an API key

1. Open the [XRift settings page](https://app.xrift.net/settings) and click "Create key" under "API keys"
2. Enter a key name, select the scopes for the features you want to use, and click "Create"
3. Copy the key. It is shown only once

Select only the scopes you need from the table in [What you can do](#what-you-can-do).

:::caution
Treat your API key like a password. Do not show it to others or commit it to a repository.
:::

## 2. Add it to your AI app

`xrift_sk_xxx` in the examples below is a placeholder. **Replace it with your own API key** before using them.

### Claude Code

Run this command in your terminal.

```bash
claude mcp add xrift --scope user --env XRIFT_API_KEY=xrift_sk_xxx -- npx -y @xrift/mcp
```

It is available in sessions you start after adding it.

### Claude Desktop and other apps

Add the following to your app's MCP configuration file. For Claude Desktop, this is `claude_desktop_config.json`. Restart the app after saving.

```json
{
  "mcpServers": {
    "xrift": {
      "command": "npx",
      "args": ["-y", "@xrift/mcp"],
      "env": { "XRIFT_API_KEY": "xrift_sk_xxx" }
    }
  }
}
```

## 3. Try it

Ask "What are the three most popular worlds on XRift this week?" If you get world names and links back, you are all set (this requires the `read:worlds` scope).

## What you can do

| Feature | Scope | Tools |
|---|---|---|
| Find worlds | `read:worlds` | `search_worlds` / `list_popular_worlds` / `get_world` |
| See open instances | `read:instances` | `list_instances` / `get_instance` |
| Create an instance | `write:instances` | `create_instance` |
| See events | `read:events` | `list_events` / `get_event` |
| See online friends | `read:friends` | `list_online_friends` |
| Find users | `read:users` | `search_users` |
| Find items | `read:marketplace` | `search_items` |
| See your avatars | `read:avatars` | `list_my_avatars` |
| Switch your avatar | `write:avatars` | `switch_avatar` |

Only creating an instance and switching your avatar change anything on XRift.

:::caution
With `read:friends`, the AI also receives where your friends currently are.
:::

### When creating an instance

- The API key's owner becomes the instance owner
- Visibility can be public, private, or friends only
- You can also set the name, the capacity, and whether guests can join
- An instance disappears if nobody joins within a few minutes
- You can create up to 10 instances every 10 minutes

## Troubleshooting

| Message or symptom | What to check |
|---|---|
| `Invalid API key` | Whether the key is still the `xrift_sk_xxx` placeholder, or was cut off when pasted |
| `Insufficient scope` | Whether your key has the scope shown. If not, create a new key that includes it |
| XRift tools do not appear | Whether you started a new session or restarted the app after adding the server |

To replace the key in Claude Code, remove the server with this command, then add it again.

```bash
claude mcp remove xrift --scope user
```

## Related links

- [Public API v1](/public-api/v1) — The API this MCP server uses
- [xrift-mcp (GitHub)](https://github.com/WebXR-JP/xrift-mcp) — Source code
