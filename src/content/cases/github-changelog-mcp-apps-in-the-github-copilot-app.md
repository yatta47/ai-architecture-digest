---
type: announcement
title: GitHub Copilotアプリの会話内で対話型MCP Appsを操作できるように
title_original: MCP Apps in the GitHub Copilot app
company: GitHub
industry: cross-industry
cloud: []
patterns:
- ai-agent
components:
- GitHub Copilot
- Model Context Protocol
- Datadog MCP server
- Excalidraw MCP server
outcome:
  type: productivity
source_id: github-changelog
source_name: GitHub Changelog
source_url: https://blog.github.com/changelog/2026-12-16-mcp-apps-in-ghcp-app-public-preview/
published_at: '2026-12-16'
---

## 概要

GitHub CopilotアプリでMCP Appsがパブリックプレビューになり、接続したMCPサーバーが返すグラフやダッシュボード、フォームを会話内やサイドパネルで操作できる。

## 設計のポイント

- ツール結果をテキストではなく対話型UIとして返し、非対応ツールは従来通り動くようにする。

## 使いどころ

- 会話を離れずに監視グラフや構成図を確認したい開発者。
