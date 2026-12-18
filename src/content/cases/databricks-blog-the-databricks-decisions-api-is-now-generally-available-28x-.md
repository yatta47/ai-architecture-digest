---
type: announcement
title: 分類・スコアリング・ルーティング特化のDatabricks Decisions API
title_original: The Databricks Decisions API is now generally available
company: Databricks
industry: cross-industry
cloud: []
patterns:
- decision-execution
- multi-model-routing
- inference-optimization
components:
- Databricks Decisions API
- Unity Gateway
- Document AI
- Databricks SQL
outcome:
  type: cost
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/databricks-decisions-api-now-generally-available-28x-faster-and-10x-cheaper-frontier-llms
published_at: '2026-12-18'
---

## 概要

分類、スコアリング、ルーティングに特化したDecisions APIが一般提供され、マルチモーダルにも対応した。同社の評価では中央値70msで、小型のフロンティアLLMより平均28倍速く10倍安いとしている。

## 設計のポイント

- 分類や判定は汎用の生成LLMではなく判定特化モデルに分離する。
- プロンプトの複雑さや文書レイアウトを先に判定し、軽量モデルと重いモデルを振り分ける。
- 対話用途はREST API、大量バッチはSQLと、呼び出し経路を使い分ける。

## 使いどころ

- 不正検知や問い合わせ振り分けを低レイテンシで自動化したいアプリ開発者。
- 大量のチケット分類や学習ラベル生成を安価に回したいデータチーム。
