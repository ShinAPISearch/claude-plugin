# ShinAPI for Claude Code

Search Japanese web pages. Returns their URLs, with short excerpts and credit lines.

This plugin gives Claude the `japanese_web_search` tool of ShinAPI's MCP server at https://api.shinapi.com/mcp, and the `shinapi` skill,
which tells it when to search and what an answer means. Claude Code asks for a key when the plugin is
enabled and keeps it in the system's credential store. Get one at https://console.shinapi.com.

## Install

```
/plugin marketplace add ShinAPISearch/claude-plugin
/plugin install shinapi@shinapi
```

## What it sends

Each search sends its query and options, with the key, to https://api.shinapi.com/mcp, and is charged to the key's workspace. The plugin
runs nothing on your machine: it holds no hook, command or script. The privacy policy is at https://shinapi.com/en/privacy/.

Read the docs at https://docs.shinapi.com.
