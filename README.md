<img src="https://sharedlayers.com/icon-512.png" alt="" width="64" height="64">

# SharedLayers MCP server

Your AI app reads the comments clients and teammates pin on your live websites, sees the element and a picture of the page, changes the code, then replies to and resolves the comments it fixed, as you.

[SharedLayers](https://sharedlayers.com) puts comments on live websites. Someone clicks an element on the page, writes what they want changed, and the comment stays pinned to that element, with a thread, a picture of the page and any images they attach. This MCP server brings those comments to the AI app you build with.

This repository holds documentation only. The server is hosted by SharedLayers; there is nothing to install or run:

```
https://sharedlayers.com/mcp
```

Remote MCP over Streamable HTTP, signed in with OAuth. You need a SharedLayers account; every plan can connect, including Free.

## Connect

Every app signs in the same way: your browser opens on SharedLayers, you sign in, and a screen names the app, says what it will see and where it sends you back to, and asks you to allow it. Nothing is shared until you do. There is no API key.

### VS Code (GitHub Copilot)

Add it to `.vscode/mcp.json` in the project, or use **Add to VS Code** under Connect AI in the SharedLayers dashboard:

```json
{
  "servers": {
    "sharedlayers": { "type": "http", "url": "https://sharedlayers.com/mcp" }
  }
}
```

Start the server and sign in when VS Code asks.

### Cursor

Add it to `~/.cursor/mcp.json` for every project, or `.cursor/mcp.json` in one:

```json
{
  "mcpServers": {
    "sharedlayers": { "url": "https://sharedlayers.com/mcp" }
  }
}
```

When Cursor asks you to sign in to sharedlayers, sign in to SharedLayers and select Allow.

### ChatGPT

SharedLayers is in ChatGPT's plugin directory: open Plugins (chatgpt.com/plugins), search for SharedLayers, select **Install plugin**, then Connect, sign in and select Allow. In a chat, type `@` and pick SharedLayers.

To add it by its address instead: Plugins > **+** > **Add custom MCP server**, name it SharedLayers, enter `https://sharedlayers.com/mcp` and choose OAuth.

### Codex

```
codex mcp add sharedlayers --url https://sharedlayers.com/mcp
codex mcp login sharedlayers
```

The CLI, app and IDE extension share this setup. Installed SharedLayers in ChatGPT? Codex signed in with the same ChatGPT account can use it too (`/plugins` in the CLI), though not in the IDE extension.

### Gemini CLI

```
gemini mcp add --transport http sharedlayers https://sharedlayers.com/mcp
```

Then start Gemini CLI and type `/mcp auth sharedlayers`.

### Claude Code

```
claude mcp add --transport http sharedlayers https://sharedlayers.com/mcp
```

Start a new session, type `/mcp`, choose sharedlayers, then Authenticate.

### Claude on the web and desktop

SharedLayers is in Claude's connectors directory: Customize > Connectors, search for SharedLayers, select **Connect to Claude** (or **Add**), then sign in and select Allow.

To add it by its address instead: Customize > Connectors > **Add custom connector**, enter `https://sharedlayers.com/mcp`, and if asked how Claude identifies itself, choose **Register automatically**.

### Any other MCP app

Any app that can add a remote MCP server (Streamable HTTP) uses the same address. An app that can only start local servers can reach it through mcp-remote:

```
npx -y mcp-remote https://sharedlayers.com/mcp
```

More detail for each app: [sharedlayers.com/docs/ai-apps](https://sharedlayers.com/docs/ai-apps).

## Use

Ask in plain words:

- What is still open on acme.com?
- Fix the critical comments on the pricing page and resolve them.
- Read the replies on the hero comment and tell me what they settled on.

Once it has fixed what a comment asked for, it resolves the comment with a reply starting "✅ Fixed:" and one sentence on what changed. It leaves open what it could not do, and asks the reviewer in a reply when it needs an answer.

## Tools

| Tool | What it does |
|---|---|
| `list_layers` | Your layers, grouped by site, with how many comments each has open. |
| `list_comments` | The comments in one layer, on one site or across all of them, newest first. Filters for status, type (comment, critical, warning, minor), page and address (staging, UAT, production). Each gives the page URL, the element it is pinned to and an id. |
| `get_comment` | One comment in full: every reply, a link that opens the page with the comment showing, the picture of the page and any attached images. |
| `reply_to_comment` | Adds a reply to a comment, as you, marked with the app's name. |
| `resolve_comment` | Resolves a comment, as you, with a reply first when one is given. |

The server also offers a `fix_comments` prompt that walks through the job: read the open comments, fix them in the code, then reply to and resolve each one fixed.

## What it can see and do

- It sees what you see in the SharedLayers dashboard: the layers you own or were invited to, their comments and replies, the picture taken with each comment and the images people attached. Nothing else on your account.
- It reads, replies and resolves, as you. A reply carries your name with the app's beside it, so reviewers can tell it apart from one you typed. It cannot edit or delete anything, and you can edit or delete its replies and reopen what it resolved.
- Every app you have allowed is listed under Connect AI in the dashboard, with a Disconnect button. A connection also ends after sixty days without use.

## Links

- Documentation: [sharedlayers.com/docs/ai-apps](https://sharedlayers.com/docs/ai-apps)
- Support: [sharedlayers.com/support](https://sharedlayers.com/support)
- Privacy policy: [sharedlayers.com/privacy](https://sharedlayers.com/privacy)
- Terms of service: [sharedlayers.com/terms](https://sharedlayers.com/terms)
- MCP Registry: `com.sharedlayers/mcp`
