# chrome-tab-sweeper

[English](README.md) | [繁體中文](README.zh-TW.md) | [简体中文](README.zh-CN.md) | [한국어](README.ko.md) | [日本語](README.ja.md)

An agent skill that automatically cleans up Chrome tab groups created by Chrome MCP.

## Problem

When AI agents (Claude Code, Cursor, Gemini CLI, or any MCP client) operate Chrome via Chrome MCP, a new tab group is created for every session. These groups persist after the work is done, and over time Chrome fills up with dozens of empty, stale groups.

## Compatibility

Works with any agent that supports the [Agent Skills Specification](https://agentskills.io). Cleans up tab groups created by any standard Chrome MCP server.

## Install

```bash
npx skills add osakihsieh/chrome-tab-sweeper
```

## Usage

The skill runs **automatically** after any Chrome MCP operation. You can also trigger it manually with keywords:

- `clean tabs`
- `close chrome group`
- `清理 chrome`
- `關閉分頁`

## How It Works

1. Checks if an MCP tab group exists
2. Closes all tabs in the group
3. Chrome auto-removes the empty group

## License

[MIT](LICENSE)

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/X8X71X3CIM)
