---
type: announcement
title: AIエージェントが指標をSQLで組み合わせられるセマンティックレイヤー機能
title_original: 'Beyond the semantic model: composable metrics for AI agents'
company: Databricks
industry: cross-industry
cloud:
- multi-cloud
patterns:
- text-to-sql
- context-engineering
components:
- Unity Catalog
- Unity Catalog metric views
- Genie
outcome:
  type: quality
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/beyond-semantic-model-composable-metrics-ai-agents
published_at: '2026-12-03'
---

## 概要

DatabricksがUnity Catalog Semanticsにクエリ時結合とリレーション制約を追加（ベータ）。別々に統治された指標ビューを、エージェントが重複集計を避けつつSQLで結合できる。

## 設計のポイント

- 分析範囲を事前に固定した巨大なセマンティックモデルを作らず、指標定義と結合はクエリ時に組み立てる。
- 結合による指標の水増し防止はクエリ生成側ではなくSQLエンジン側で保証する。
- 指標間の関係をカタログの制約として宣言し、エージェントが結合方法を発見できるようにする。

## 使いどころ

- 部門ごとに管理された指標をまたぐ質問にエージェントで答えたいデータチーム。
- text-to-SQLでの集計誤りを減らしたい場面。
