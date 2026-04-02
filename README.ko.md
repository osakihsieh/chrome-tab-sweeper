# chrome-tab-sweeper

[English](README.md) | [繁體中文](README.zh-TW.md) | [简体中文](README.zh-CN.md) | [한국어](README.ko.md) | [日本語](README.ja.md)

Chrome MCP가 생성한 Chrome 탭 그룹을 자동으로 정리하는 agent skill입니다.

## 문제

AI agent(Claude Code, Cursor, Gemini CLI 또는 기타 MCP 클라이언트)가 Chrome MCP를 통해 브라우저를 조작할 때, 매 세션마다 새 탭 그룹이 생성됩니다. 이 그룹들은 작업이 끝난 후에도 남아 있어, 시간이 지나면 Chrome에 빈 탭 그룹이 대량으로 쌓이게 됩니다.

## 호환성

[Agent Skills Specification](https://agentskills.io)을 지원하는 모든 agent와 호환됩니다. 표준 Chrome MCP 서버가 생성한 탭 그룹을 정리합니다.

## 설치

```bash
npx skills add osakihsieh/chrome-tab-sweeper
```

## 사용법

이 skill은 Chrome MCP 작업 후 **자동으로 실행**됩니다. 다음 키워드로 수동 실행도 가능합니다:

- `clean tabs`
- `close chrome group`
- `清理 chrome`
- `關閉分頁`

## 작동 방식

1. MCP 탭 그룹이 있는지 확인
2. 그룹 내 모든 탭 닫기
3. Chrome이 빈 그룹을 자동 제거

## 라이선스

[MIT](LICENSE)

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/X8X71X3CIM)
