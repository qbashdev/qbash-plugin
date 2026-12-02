# qbash MCP server and plugin

Add qbash to Claude Code, Claude, ChatGPT, Codex, Cursor or any MCP client, then ask it to build a Task: a small Python program with AI prompts inside that runs on qbash, not in your chat.

A Task runs on demand, on a schedule or from a webhook, with no chat open. Once it's saved, you and your team can call it from any of those clients. It uses the [accounts you connected in qbash](https://qbash.com/connectors), like Gmail, Slack, GitHub or a Postgres database, with your own permissions.

The server is `https://mcp.qbash.com/mcp`. You sign in with your qbash account, so there's no API key to paste. You can create an account in the sign-in window.

## Install

### Claude Code

```
/plugin marketplace add qbashdev/qbash-plugin
/plugin install qbash@qbash
```

The plugin adds the server and a skill that explains how Tasks, memories and connected apps fit together. To add only the server:

```
claude mcp add --transport http qbash https://mcp.qbash.com/mcp
```

### Codex

```
codex mcp add qbash --url https://mcp.qbash.com/mcp
```

### Cursor

Add this to `~/.cursor/mcp.json` for every project, or to `.cursor/mcp.json` in one project:

```json
{
  "mcpServers": {
    "qbash": {
      "url": "https://mcp.qbash.com/mcp"
    }
  }
}
```

### VS Code

Add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "qbash": {
      "type": "http",
      "url": "https://mcp.qbash.com/mcp"
    }
  }
}
```

### Claude (web, desktop and mobile)

Go to **Customize**, then **Connectors**, choose **+ Add**, then **Add custom connector**, and paste `https://mcp.qbash.com/mcp`.

### ChatGPT

Open [chatgpt.com/plugins](https://chatgpt.com/plugins), choose **Add**, then **Add custom MCP server**, and paste `https://mcp.qbash.com/mcp`.

### Anything else

Use `https://mcp.qbash.com/mcp` as a remote MCP server over streamable HTTP with OAuth. The [setup guide for each client](https://qbash.com/docs/clients/overview) has screenshots, team plan rules and an access token option for coding tools.

## Try it

Once you're signed in, paste one of these:

- "Build a qbash Task that checks my Gmail every morning for invoices and posts a summary to Slack."
- "Build a qbash Task that takes a company domain and returns a short brief on it."
- "Save what we just did as a qbash Task I can run again next week."

The builder asks for any account the Task needs, saves it, and gives you a link to it in qbash. Ask your client to run it, or schedule it.

## What the server gives your client

- **Tasks:** find, read, build, run and change your Tasks, and read their results and logs.
- **Connected apps:** list the apps you connected in qbash, read and write through them with your permissions, and get a link to connect a new one.
  Examples: [Gmail](https://qbash.com/connectors/gmail), [Slack](https://qbash.com/connectors/slack), [GitHub](https://qbash.com/connectors/github), [HubSpot](https://qbash.com/connectors/hubspot), [Salesforce](https://qbash.com/connectors/salesforce), [Notion](https://qbash.com/connectors/notion), [Jira](https://qbash.com/connectors/jira) and [Postgres](https://qbash.com/connectors/postgres). See the [full list of integrations](https://qbash.com/connectors).
- **Memories:** search, read and write shared folders of Markdown notes that every client and Task connected to qbash can use.

More on each tool in [the official MCP server docs](https://qbash.com/docs/mcp-servers/official-mcp-server).

## What's in this repository

| Folder | For |
| --- | --- |
| `claude/` | The plugin for Claude and Claude Code |
| `openai/` | The plugin for ChatGPT and Codex |
| `.claude-plugin/marketplace.json` | The Claude Code marketplace entry |

The plugins hold only the server address, a skill and the logo. The tools run on qbash's servers. Release steps are in [RELEASING.md](RELEASING.md).

## Your data

Tool calls send qbash what you ask for: task descriptions and inputs, memory text, and the operations you run on connected apps. The [privacy policy](https://qbash.com/privacy) and [terms](https://qbash.com/terms) cover how qbash handles it. You can remove a client's access at any time under **Your apps** on the **MCP Servers** page in qbash.

## Help

Ask your client to contact qbash support, or reach the team at [qbash.com/contact](https://qbash.com/contact).
