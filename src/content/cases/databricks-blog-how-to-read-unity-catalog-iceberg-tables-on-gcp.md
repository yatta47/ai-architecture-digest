---
type: guidance
title: Unity CatalogのIcebergテーブルをGCP DataprocのOSS Sparkから読み書きする
title_original: How to Read Unity Catalog Iceberg Tables on GCP
ai_relevant: false
company: Databricks
industry: cross-industry
cloud:
- gcp
patterns: []
components: []
outcome:
  type: quality
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/how-read-unity-catalog-iceberg-tables-gcp
published_at: '2026-12-04'
---

## 概要

Unity Catalog管理のIcebergテーブルを、Databricksのライブラリを使わずDataproc上のOSS SparkからIceberg REST API経由で読み書きする手順を解説している。Hive Metastoreへの登録による読み取り専用の可搬性も示すが、本番では各テーブルを単一カタログで管理することを推奨している。
