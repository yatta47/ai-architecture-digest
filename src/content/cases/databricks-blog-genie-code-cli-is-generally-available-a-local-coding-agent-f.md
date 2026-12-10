---
type: announcement
title: データ基盤の文脈と権限を引き継ぐローカルコーディングエージェントGenie Code CLI
title_original: 'Genie Code CLI is generally available: A local coding agent for data and AI'
company: Databricks
industry: cross-industry
cloud:
- multi-cloud
patterns:
- ai-agent
- context-engineering
- llm-gateway
components:
- Genie Code CLI
- Genie Ontology
- Unity Catalog
- Unity Gateway
outcome:
  type: productivity
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/genie-code-cli-generally-available-local-coding-agent-data-and-ai
published_at: '2026-12-10'
---

## 概要

Databricksは、ローカルのファイル編集とワークスペース上のリソース構築・クエリ実行を行うコーディングエージェントGenie Code CLIを一般提供した。モデル利用、予算管理、権限はDatabricks側の既存の仕組みを使う。

## 設計のポイント

- すべての操作を利用者本人のIDと権限で実行し、エージェントに追加の権限を与えない。
- 認定テーブルや指標定義などの組織の文脈をオントロジーから供給し、動くが誤ったデータを使うコードを防ぐ。
- ベンダー提供のスキルを読み込ませ、各開発者の端末で個別に設定を保守しなくて済むようにする。

## 使いどころ

- パイプライン・ダッシュボード・アプリをローカル環境から構築するデータエンジニア。
- コーディングエージェントの予算と権限を一元管理したい管理者。
