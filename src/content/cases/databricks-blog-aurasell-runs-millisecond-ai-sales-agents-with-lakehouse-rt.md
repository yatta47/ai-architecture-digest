---
type: case
title: 営業エージェント群を統制レイクハウス上でミリ秒配信するAurasellの基盤
title_original: Aurasell runs millisecond AI sales agents with Lakehouse//RT
company: Aurasell
industry: cross-industry
cloud: []
patterns:
- ai-agent
- multi-model-routing
- llm-gateway
- unified-transactional-analytical-storage
components:
- Databricks
- Lakehouse//RT
- Unity Catalog
- Unity Gateway
- Agent Builder
- MCP
outcome:
  type: cost
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/aurasell-runs-millisecond-ai-sales-agents-lakehousert
published_at: '2026-12-01'
---

## 概要

Aurasellは営業ツール群を置き換えるエージェント群を、構造化・非構造化データを一元化したDatabricks上に構築し、1人のエンジニアで4〜5か月で本番化した。Lakehouse//RTによりデータを複製せず、配信コストを7分の1、平均クエリ遅延を1〜2秒から200〜300msに削減した。

## 設計のポイント

- 構造化・非構造化データを忠実度を落とさず一箇所に集め、エージェントに業務全体の文脈を与える。
- モデル非依存とし、ゲートウェイでタスクごとに品質・遅延・コストが最適なモデルへ振り分け、障害時はフェイルオーバーする。
- 配信用にデータを別ストアへコピーせず、統制されたレイクハウスのテーブルを直接低遅延で参照する。

## 使いどころ

- 分散したGTMツールのデータをまとめ、エージェントに行動させたい営業テック企業。
- 少人数でエージェント製品の配信基盤を運用したいチーム。
