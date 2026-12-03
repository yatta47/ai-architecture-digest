---
type: case
title: 研究文献カタログの週単位バッチを毎晩の全量処理に刷新
title_original: How OpenAlex went from week-long batches to daily releases on Databricks
ai_relevant: false
company: OpenAlex
industry: cross-industry
cloud: []
patterns: []
components: []
outcome:
  type: speed
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/how-openalex-went-week-long-batches-daily-releases-databricks
published_at: '2026-12-03'
---

## 概要

OpenAlexがPostgresとPythonのパイプラインをDatabricksへ移行し、大規模修正に5〜7日かかっていた処理を8時間未満の夜間ジョブにした事例。安全チェックを通った場合のみ公開し、単件参照はLakebase Postgresで提供する。
