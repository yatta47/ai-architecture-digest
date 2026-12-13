---
type: case
title: Placer.aiのオンライン分析配信をLakehouse//RTに一本化した事例
title_original: Placer.ai goes real-time with Databricks
ai_relevant: false
company: Placer.ai
industry: retail
cloud:
- gcp
patterns: []
components: []
outcome:
  type: speed
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/placerai-goes-real-time-databricks
published_at: '2026-12-13'
---

## 概要

Placer.aiは、Spark・クラウドDWH・KVS・DuckDB・ClickHouseに分散していたオンライン分析の配信基盤を、Databricks Lakehouse//RT（Reydenエンジン）とUnity Catalogのガバナンス下テーブルに集約した。p50レイテンシは約5〜6倍高速化し、週次配信コストも約8%低下した。自然言語データエージェント、埋め込みダッシュボード等の3ワークロードが同一基盤で動く。
