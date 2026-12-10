---
type: case
title: Postgresのストレージを直接読んでCDCなしでリアルタイム分析するLTAP
title_original: Running real-time analytics directly on Postgres storage
ai_relevant: false
company: Databricks
industry: cross-industry
cloud:
- multi-cloud
patterns: []
components: []
outcome:
  type: speed
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/running-real-time-analytics-directly-postgres-storage
published_at: '2026-12-09'
---

## 概要

DatabricksのLakehouse//RTは、Lakebase Postgresのストレージを直接読み、CDCパイプラインやデータの複製なしに稼働中のアプリケーションデータを分析する。計算とストレージの分離とLSNによるバージョン管理が前提で、TPC-H派生ベンチマークではPostgresより18.5倍高速だった。
