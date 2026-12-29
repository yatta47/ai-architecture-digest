---
type: announcement
title: コンピュートとストレージを分離したサーバーレスPostgres「Lakebase」の内部構造
title_original: Deconstructing Lakebase
ai_relevant: false
company: Databricks
industry: cross-industry
cloud:
- multi-cloud
patterns: []
components: []
outcome:
  type: reliability
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/deconstructing-lakebase
published_at: '2026-12-28'
---

## 概要

Databricksのサーバーレス Postgres「Lakebase」の内部を解説する記事。WALを3AZのSafekeeperで永続化しPageserverがページを再構成する分離構成、オンラインで共有バッファを変える取り組み、レイクとの直接連携(LTAP)を扱う。
