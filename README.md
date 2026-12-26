# StoryWeave MCP

[简体中文](./README.zh-CN.md) · [Connection and continuity guide](./GUIDE.md)

**Connect your AI assistant to your own StoryWeave projects.**

[StoryWeave](https://story-weave.online/en/landing/) is an author-controlled workspace for long-form fiction: outlines, world and character continuity, chapter plans, and manuscript management. You write the book; StoryWeave helps you plan it and keep it consistent. It is not an AI ghostwriter and does not generate whole books in one click.

**StoryWeave MCP** is the official remote [Model Context Protocol](https://modelcontextprotocol.io) server for StoryWeave. Once you connect it and approve access, an MCP-capable assistant (such as Cursor or Grok Bot) can read your saved projects, outlines, chapter plans, chapters, character cards, and world-building notes (codex) directly, so you no longer have to copy and paste between StoryWeave and your assistant. With write permission, it can also create, update, and delete character cards and codex entries.

> This repository contains only documentation and configuration examples. It does **not** contain the StoryWeave server source code. StoryWeave MCP is hosted by StoryWeave; there is nothing to install or run locally.

## Remote MCP endpoint

```text
https://story-weave.online/api/mcp
```

- **Transport:** Streamable HTTP (remote MCP).
- **Authentication:** OAuth 2.0 authorization code flow with PKCE (S256). Your MCP client opens the StoryWeave sign-in and consent page; you sign in with your own StoryWeave account and approve access there.
- **No API keys:** you do not need to create, paste, or store an API key, token, or client secret in any config file.
- **Your own projects only:** the connection can only reach projects in the StoryWeave account you signed in with.

### Permission scopes

StoryWeave MCP publishes two OAuth scopes (see the public metadata at [`/.well-known/oauth-protected-resource`](https://story-weave.online/.well-known/oauth-protected-resource)):

| Scope | What it allows |
| --- | --- |
| `read` | Read your saved projects, outlines, chapter plans, chapters, character cards, and codex entries. |
| `library:write` | Create, update, and delete character cards and codex entries. It does **not** allow writing outlines, chapter plans, or manuscript text. |

Review the consent page before you approve. If a connection does not have `library:write`, the write tools cannot change anything.

## Available tools

The live server currently exposes **18 tools**: 12 read tools and 6 write tools.

### Read tools (`read`)

| Tool | What it does |
| --- | --- |
| `list_projects` | Lists your non-archived projects (summaries only; no outline, plan, or manuscript text). |
| `get_project` | Reads one non-archived project and returns its saved foundation fields. The premise is returned in pages. |
| `get_outline` | Reads the current saved outline, in pages. |
| `get_chapter_plan` | Reads the current saved chapter plan, in pages. |
| `get_plan_job` | Reads the pending or running chapter-planning job, if any. This is not manuscript generation progress. |
| `list_chapters` | Lists chapter summaries, status, and saved word counts. Does not return manuscript text. |
| `get_saved_chapter` | Reads the saved text of one chapter, in pages. Unsaved edits in the editor are not included. A `done` status only reflects the status at save time; it does not mean the chapter is final. |
| `list_characters` | Lists character card summaries: name, role, gender, and last update time. |
| `get_character` | Reads one saved character card, including aliases and the character bio, in pages. |
| `list_codex` | Lists codex (world-building) entry summaries: title, type, linked chapter, tags, and length. Can be filtered by entry type. |
| `get_codex` | Reads one saved codex entry, in pages. |
| `get_connection` | Shows which account this connection uses, its granted scopes, and when it was authorized. Never returns tokens or secrets. |

### Write tools (`library:write`)

| Tool | What it does |
| --- | --- |
| `create_character` | Creates a character card (`name` is required). |
| `update_character` | Updates only the fields you pass on a character card. |
| `delete_character` | Deletes a character card. |
| `create_codex` | Creates a codex entry (`title`, `content`, and `entryType` are required). |
| `update_codex` | Updates only the fields you pass on a codex entry. |
| `delete_codex` | Deletes a codex entry. |

**Conflict protection:** `update_*` and `delete_*` require the `contentVersion` returned when the item was last read. If the item changed in StoryWeave since then, the write is rejected instead of overwriting newer content.

There are no MCP tools for writing outlines, chapter plans, or manuscript text, and none for generating text.

## Quick setup

In every client you only need the endpoint URL:

```text
https://story-weave.online/api/mcp
```

### Cursor

Add this to your global MCP config (`~/.cursor/mcp.json`) or to a project config (`.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "storyweave": {
      "url": "https://story-weave.online/api/mcp"
    }
  }
}
```

Save the file, then open Cursor's MCP settings and connect **storyweave**. When Cursor asks you to authenticate, sign in to StoryWeave in the browser and approve access.

### Grok Bot

StoryWeave is **not yet listed in the Grok Bot plugin directory**, so add it as a custom remote MCP server. You can paste this message to your bot:

```text
Please add a custom remote MCP server named StoryWeave at
https://story-weave.online/api/mcp
```

You can also add it yourself from Grok Bot's connected apps settings (**Connect apps → Add a custom connector**) with the same URL. Then sign in to StoryWeave and approve access when prompted.

### Doubao Desktop (豆包桌面端)

Custom MCP connectors work in the **Doubao desktop app**. Users have reported that the custom StoryWeave connector does not appear in the Doubao mobile app.

1. In Doubao Desktop, open **技能 · 连接器 · 伙伴** (Skills · Connectors · Partners).
2. Choose **新建 → 新建自定义连接器** (New → New custom connector).
3. Enter a name such as `StoryWeave`, choose the **HTTP** transport, and set the server URL to `https://story-weave.online/api/mcp`. Leave custom headers empty; StoryWeave uses OAuth sign-in, not an API key.
4. Save, enable the connector, and sign in to StoryWeave and approve access when prompted.

Doubao Desktop may ask you to approve access again after the app is restarted.

### WorkBuddy

WorkBuddy (personal edition) supports custom connectors. You can add StoryWeave through **连接器 → 自定义连接器** (Connectors → Custom connector), or in your personal config file `~/.workbuddy/mcp.json`:

```json
{
  "mcpServers": {
    "StoryWeave": {
      "type": "streamableHttp",
      "url": "https://story-weave.online/api/mcp",
      "name": "StoryWeave"
    }
  }
}
```

No headers, client ID, client secret, or token are needed. Sign in to StoryWeave and approve access when prompted. WorkBuddy may ask you to approve access again after the app is restarted.

### Other MCP clients

Any MCP client that supports **remote Streamable HTTP servers with OAuth** should be able to connect with the same URL. Add a remote server with `https://story-weave.online/api/mcp`, then complete the StoryWeave sign-in and consent in your browser. Clients differ in how they add remote servers, and not every client has been tested with StoryWeave.

### Check the connection

Ask your assistant: *"Use StoryWeave to check the current connection, then list my projects."* A working connection returns your account's connection details from `get_connection` and your project list from `list_projects`.

## Privacy & security

- **Your manuscripts stay in your StoryWeave account.** MCP tools read saved content from your own projects; nothing is made public by connecting.
- **You approve access.** Access is granted through StoryWeave's OAuth consent page after you sign in. Your StoryWeave password is never shared with the MCP client.
- **Data goes to your assistant's provider.** Content returned by MCP tools is passed to the AI assistant you connected, and is handled under that provider's terms and privacy policy.
- **Least privilege.** Reading needs `read`. Changing character cards or codex entries needs `library:write`. MCP cannot edit outlines, chapter plans, or manuscript text.
- **Disconnect when done.** Remove or disable the StoryWeave connector in your MCP client when you no longer use it.
- **This repository holds no secrets.** It contains documentation and config examples only: no source code, tokens, client secrets, or user data.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| The client cannot connect | Make sure the URL is exactly `https://story-weave.online/api/mcp` and uses `https`. |
| Sign-in or consent does not finish | Sign in to StoryWeave in the same browser first, then start the connection again from your client. |
| Write tools fail | The connection may not have the `library:write` scope. Check with `get_connection`. |
| An update or delete is rejected | The item changed since it was read. Read it again and retry with the new `contentVersion`. |
| A project is not found | Archived projects and projects that belong to another account are not visible through MCP. |

## Links

- Connection and continuity guide: [GUIDE.md](./GUIDE.md)
- StoryWeave (English): https://story-weave.online/en/landing/
- StoryWeave (简体中文): https://story-weave.online/landing/
- Bug reports and feature requests: open an Issue in this repository (Issues tab).

Please do **not** post passwords, tokens, manuscript text, or other private information in issues.

## License

The documentation and configuration examples in this repository are released under the [MIT License](./LICENSE). This license applies to this repository only, not to the StoryWeave web service.
