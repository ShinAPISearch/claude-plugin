# ShinAPI for Claude Code and Antigravity

Search Japanese web pages. Returns passages with their URLs and credit lines.

This plugin gives Claude the `japanese_web_search` tool of ShinAPI's MCP server at https://api.shinapi.com/mcp, and the `shinapi` skill,
which tells it when to search and what an answer means. Claude Code asks for a key when the plugin is
enabled and keeps it in the system's credential store. Get one at https://console.shinapi.com.

## Install

```
/plugin marketplace add ShinAPISearch/claude-plugin
/plugin install shinapi@shinapi
```

## Antigravity

```
agy plugin install https://github.com/ShinAPISearch/claude-plugin
```

Antigravity gives its agent the same tool and skill. It needs no key: the first search opens ShinAPI's sign-in, and
the searches are charged to the workspace you allow.

## What it sends

Each search sends its query and options, with the key or sign-in, to https://api.shinapi.com/mcp, and is charged to its workspace. The plugin
runs nothing on your machine: it holds no hook, command or script. The privacy policy is at https://shinapi.com/en/privacy/.

Read the docs at https://docs.shinapi.com.
