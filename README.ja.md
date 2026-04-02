# chrome-tab-sweeper

[English](README.md) | [繁體中文](README.zh-TW.md) | [简体中文](README.zh-CN.md) | [한국어](README.ko.md) | [日本語](README.ja.md)

Chrome MCPが作成したChromeタブグループを自動的にクリーンアップするagent skillです。

## 問題

AIエージェント（Claude Code、Cursor、Gemini CLI、またはその他のMCPクライアント）がChrome MCPを通じてブラウザを操作する際、セッションごとに新しいタブグループが作成されます。これらのグループは作業完了後も残り続け、時間が経つとChromeに空のタブグループが大量に溜まります。

## 互換性

[Agent Skills Specification](https://agentskills.io)に対応するすべてのエージェントで動作します。標準的なChrome MCPサーバーが生成したタブグループをクリーンアップします。

## インストール

```bash
npx skills add osakihsieh/chrome-tab-sweeper
```

## 使い方

このskillはChrome MCP操作の後に**自動的に実行**されます。以下のキーワードで手動実行も可能です：

- `clean tabs`
- `close chrome group`
- `清理 chrome`
- `關閉分頁`

## 仕組み

1. MCPタブグループが存在するか確認
2. グループ内のすべてのタブを閉じる
3. Chromeが空のグループを自動削除

## ライセンス

[MIT](LICENSE)

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/X8X71X3CIM)
