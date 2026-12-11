---
type: case
title: DevRevのComputerをMCPでGenie Oneにつなぎ、数値の変化の理由を根拠付きで説明
title_original: Turn usage signals into answers with Computer by DevRev in Genie One
company: DevRev
industry: cross-industry
cloud: []
patterns:
- ai-agent
- context-engineering
- guardrails
components:
- Computer by DevRev
- Genie One
- Databricks Marketplace
- Unity Catalog
- Unity Gateway
- MCP
outcome:
  type: productivity
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/turn-usage-signals-answers-computer-devrev-genie-one
published_at: '2026-12-10'
---

## 概要

DevRevのComputerがMCPサーバーとしてDatabricks Marketplaceから導入でき、Genie Oneがダッシュボードの数値変化の背景にあるチケットや課題をライブで取得して説明できる。Unity Catalogの権限とUnity Gatewayの監査でツール公開と呼び出し記録を統治する。

## 設計のポイント

- 外部システムのデータをレイクハウスへ取り込まず、MCPで必要時に取得する。
- Unity Catalogの権限でMCPサービスを呼べる人を、Unity Gatewayで公開ツールを制御する。
- MCP呼び出しを監査・利用テーブルに記録する。
- 数値の事実（レイクハウス）と文脈（DevRev）を分担させる。

## 使いどころ

- 利用減少の原因を当日中に調べたいカスタマーサクセス担当。
- SaaS各所のチケット情報をデータ分析に結びつけたい場面。
- MCPをガバナンス下で導入したいデータ基盤チーム。
