# chrome-tab-sweeper

[English](README.md) | [繁體中文](README.zh-TW.md) | [简体中文](README.zh-CN.md) | [한국어](README.ko.md) | [日本語](README.ja.md)

一個 agent skill，自動清理 Chrome MCP 建立的分頁群組。

## 問題

當 AI agent（Claude Code、Cursor、Gemini CLI 或任何 MCP client）透過 Chrome MCP 操作瀏覽器時，每次 session 都會建立新的分頁群組。這些群組在工作完成後仍然存在，久而久之 Chrome 會堆滿大量空的、過時的群組。

## 相容性

支援任何符合 [Agent Skills Specification](https://agentskills.io) 的 agent。可清理任何標準 Chrome MCP 伺服器產生的分頁群組。

## 安裝

```bash
npx skills add osakihsieh/chrome-tab-sweeper
```

## 使用方式

此 skill 會在任何 Chrome MCP 操作後**自動執行**。你也可以用關鍵字手動觸發：

- `clean tabs`
- `close chrome group`
- `清理 chrome`
- `關閉分頁`

## 運作原理

1. 檢查是否存在 MCP 分頁群組
2. 關閉群組中的所有分頁
3. Chrome 會自動移除空的群組

## 授權

[MIT](LICENSE)

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/X8X71X3CIM)
