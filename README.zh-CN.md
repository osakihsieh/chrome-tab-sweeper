# chrome-tab-sweeper

[English](README.md) | [繁體中文](README.zh-TW.md) | [简体中文](README.zh-CN.md) | [한국어](README.ko.md) | [日本語](README.ja.md)

一个 agent skill，自动清理 Chrome MCP 创建的标签页分组。

## 问题

当 AI agent（Claude Code、Cursor、Gemini CLI 或任何 MCP client）通过 Chrome MCP 操作浏览器时，每次 session 都会创建新的标签页分组。这些分组在工作完成后仍然存在，久而久之 Chrome 会堆满大量空的、过时的分组。

## 兼容性

支持任何符合 [Agent Skills Specification](https://agentskills.io) 的 agent。可清理任何标准 Chrome MCP 服务器产生的标签页分组。

## 安装

```bash
npx skills add osakihsieh/chrome-tab-sweeper
```

## 使用方式

此 skill 会在任何 Chrome MCP 操作后**自动执行**。你也可以用关键词手动触发：

- `clean tabs`
- `close chrome group`
- `清理 chrome`
- `關閉分頁`

## 工作原理

1. 检查是否存在 MCP 标签页分组
2. 关闭分组中的所有标签页
3. Chrome 会自动移除空的分组

## 许可证

[MIT](LICENSE)

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/X8X71X3CIM)
