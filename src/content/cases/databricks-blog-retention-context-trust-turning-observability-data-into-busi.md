---
type: guidance
title: 可観測性データをレイクハウスに長期保管し業務データと結合する構成の指針
title_original: 'Retention, Context, Trust: Turning Observability Data into Business Impact'
company: Databricks
industry: cross-industry
cloud:
- multi-cloud
patterns:
- llmops
- data-federation
- cost-optimization
components:
- Databricks
- Zerobus Ingest
- Unity Catalog
- Delta Lake
- Apache Iceberg
- Datadog
- Tsuga
- Genie One
- MCP
outcome:
  type: cost
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/retention-context-trust-turning-observability-data-business-impact
published_at: '2026-11-30'
---

## 概要

直近のテレメトリは既存の可観測性ツールに残し、長期分はZerobus Ingestでレイクハウスに送って保管する設計指針。注文や売上などの業務データと結合して障害の事業影響を把握し、データの鮮度や品質も監視する。

## 設計のポイント

- 直近7〜30日は検知・対応用のツール、長期履歴はオープン形式のレイクハウスと、保管層を役割で分ける。
- 既存ツールは置き換えず、選んだシグナルを二重送信し、クエリフェデレーションで元のUIから履歴を参照する。
- テレメトリを業務データと結合し、障害を影響顧客や売上リスクに翻訳する。
- システムの健全性だけでなく、テーブルの鮮度・量・スキーマ・品質も監視対象にする。

## 使いどころ

- エージェントやLLMのトレース急増で、保管コストと保持期間の両立に悩むSRE・プラットフォームチーム。
- 障害がどの顧客や売上に影響したかを説明したいデータ・事業分析チーム。
