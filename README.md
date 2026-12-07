# ShinAPI for Claude Code

Search Japanese web pages. Write the query in Japanese whatever language the user asks in, and answer in the user's language. Cite each result's url and show its attribution. On out_of_scope, use a general web search.

This plugin gives Claude the `search` tool of ShinAPI's MCP server at https://api.shinapi.com/mcp, and the `shinapi` skill,
which tells it when to search and what to do with each outcome. Claude Code asks for a key when the plugin is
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
