---
type: announcement
title: レイクハウス上のバッチベクトル検索を高速化するVector Optimization
title_original: Accelerating vector search in the lakehouse with Vector Optimization
company: Databricks
industry: cross-industry
cloud: []
patterns:
- vector-search
components:
- NEAREST BY
- Vector Optimization
- Predictive Optimization
- Lakebase Search
outcome:
  type: speed
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/accelerating-vector-search-lakehouse-vector-optimization
published_at: '2026-12-07'
---

## 概要

Databricksは、レイクハウスのデータに対するバッチベクトル検索(NEAREST BY SQL結合)を、インデックスで近似最近傍検索にするVector OptimizationをBetaで提供する。数十億ベクトルの大規模バッチで20倍超の高速化を示す。

## 設計のポイント

- エンティティ解決や重複排除などのバッチ用途をSQL結合として表現し、サービング基盤を経由しない
- 埋め込み列に1文でインデックスを有効化し、Predictive Optimizationで非同期に維持する
- 新規追加データはインデックス反映前でも検索結果に含める

## 使いどころ

- 数百万〜数十億件の候補に対する名寄せ、重複排除、分類、オフライン推薦
