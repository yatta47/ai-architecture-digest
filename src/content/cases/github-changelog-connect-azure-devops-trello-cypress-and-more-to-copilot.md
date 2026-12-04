---
type: announcement
title: GitHub CopilotのMCPコネクタにAzure DevOpsやCypressなど17サービスが追加
title_original: Connect Azure DevOps, Trello, Cypress, and more to Copilot
company: GitHub
industry: cross-industry
cloud: []
patterns:
- ai-agent
- context-engineering
components:
- GitHub Copilot
- MCP
- Azure DevOps
- Cypress Cloud
- Trello
- Semgrep
- ClickHouse
outcome:
  type: productivity
source_id: github-changelog
source_name: GitHub Changelog
source_url: https://blog.github.com/changelog/2026-12-03-connect-azure-devops-trello-cypress-and-more-to-copilot/
published_at: '2026-12-03'
---

## 概要

GitHub検証済みのMCPサーバーであるコネクタが17種追加され、パブリックプレビューで利用できる。作業項目の実装やテスト失敗の原因調査と修正を、同じセッションで行える。

## 設計のポイント

- 外部ツールの情報は検証済みMCPサーバー経由でエージェントに接続する。
- 組織ではMCP許可リストとプレビュー機能ポリシーで利用可能な接続先を統制する。

## 使いどころ

- チケットやテスト結果を行き来せずにCopilotで開発を進めたい開発者。
