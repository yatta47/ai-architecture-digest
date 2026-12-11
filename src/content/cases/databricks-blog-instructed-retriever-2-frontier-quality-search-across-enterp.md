---
type: announcement
title: エンタープライズ検索に特化した小型エージェント検索モデルInstructed-Retriever-2
title_original: 'Instructed-Retriever-2: Frontier-Quality Search Across Enterprise Data'
company: Databricks
industry: cross-industry
cloud: []
patterns:
- rag
- ai-agent
- fine-tuning
- inference-optimization
components:
- Instructed-Retriever-2
- Genie Agents
- Genie One
- Slack
- Jira
- Google Drive
outcome:
  type: speed
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/instructed-retriever-2-frontier-quality-search-across-enterprise-data
published_at: '2026-12-11'
---

## 概要

Databricksが、クエリ生成と再ランキングを担う検索専用の小型モデルInstructed-Retriever-2を発表した。ワークスペース資産・文書・外部アプリを同一モデルで検索し、フロンティアモデルより高精度かつ約半分のレイテンシで動くとされ、Genie系で稼働している。

## 設計のポイント

- 検索クリティカルパスを汎用LLMでなく検索特化モデルに任せ、速度とコストを下げる。
- メインエージェントには上位の根拠のみ返し、コンテキストを汚さない。
- 1つのモデルで表・文書・サードパーティアプリの3種のデータを扱う。
- Wide & Deep検索で並列探索と逐次的な深掘りを使い分ける。

## 使いどころ

- 社内データが多種多様なエンタープライズエージェント。
- 検索レイテンシとトークンコストを抑えたいRAG運用者。
- 似た名前の資産が大量にあるデータ基盤での探索。
