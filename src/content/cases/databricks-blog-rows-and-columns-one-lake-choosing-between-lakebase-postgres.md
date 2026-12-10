---
type: guidance
title: トランザクションと分析のエンジン選択指針：LakebaseとLakehouse
title_original: 'Rows and columns, one lake: Choosing between Lakebase Postgres and Lakehouse'
ai_relevant: false
company: Databricks
industry: cross-industry
cloud:
- multi-cloud
patterns: []
components: []
outcome:
  type: cost
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/rows-and-columns-one-lake-choosing-between-lakebase-postgres-and-lakehouse
published_at: '2026-12-09'
---

## 概要

行単位の書き込みや点検索はLakebase Postgres、大量データのスキャンや集計はLakehouseという使い分けを解説する記事。両エンジンが同一のガバナンス下のデータを共有することで、CDCパイプラインと複製を不要にする構想を示す。
