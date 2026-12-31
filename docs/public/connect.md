# Connect Nexus to your own setup

`nexus mcp` lets an AI tool ask what your agents did on this computer: which sessions ran, what they changed, what was stopped. It speaks the
Model Context Protocol (MCP) over standard input and output, so any tool that can start a local MCP server can use it.

It is **read-only**. No tool in it changes a file, a rule or an approval, and none is planned: decisions are made inside the agent's loop,
not over a connection.

## Claude Code

```bash
claude mcp add nexus -- nexus mcp                  # this project
claude mcp add --scope user nexus -- nexus mcp     # every project
```

## Codex and the ChatGPT desktop app

```bash
codex mcp add nexus -- nexus mcp
```

The ChatGPT desktop app and Codex share one MCP configuration (`~/.codex/config.toml`), so this covers both. In the app you can also use
Settings, MCP servers, Add server, STDIO.

## Claude desktop, Cursor and others

Add this to the tool's MCP settings. For Claude desktop that is `claude_desktop_config.json`, for Cursor `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "nexus": { "command": "nexus", "args": ["mcp"] } } }
```

If the app can't find `nexus`, give the full path that `which nexus` prints.

## Not yet: ChatGPT and Claude in the browser

A web page can't start a program on your computer. It needs a hosted address, and Nexus does not offer one yet.

## What it can answer

| Tool | Answers |
|---|---|
| `nexus_list_sessions` | Which sessions ran, newest first |
| `nexus_get_session` | One session: when, where, and counts per kind of event |
| `nexus_get_session_activity` | Its timeline: requests, changes, stops, checks |
| `nexus_get_session_logs` | The raw records behind it |
| `nexus_list_services` | Health of services that report through the Nexus SDKs |

`nexus mcp --list-tools` prints the same list with every detail.

**Who sees the answers.** The tool you connect reads your local record and sends what it reads to its own model, as it does with any
file you show it. How much is in the record depends on your [privacy tier](privacy.md).

## Without MCP

Scripts can use the commands directly: `nexus audit --json`, `nexus audit <session> --json` and `nexus savings --json`.
