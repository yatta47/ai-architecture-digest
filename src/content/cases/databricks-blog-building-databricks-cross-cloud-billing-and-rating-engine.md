---
type: case
title: 3クラウド横断で1つの請求にまとめるDatabricksの課金・レーティングエンジン内製
title_original: Building Databricks’ cross-cloud billing and rating engine
ai_relevant: false
company: Databricks
industry: other
cloud:
- multi-cloud
patterns: []
components: []
outcome:
  type: reliability
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/building-databricks-cross-cloud-billing-and-rating-engine
published_at: '2026-12-16'
---

## 概要

DatabricksはAWS・Azure・GCPの日次数十億件の利用イベントを処理する課金エンジンを、サードパーティ製から内製へ置き換えた。追記のみの訂正とストリーミング処理で99.999%の照合精度を保ち、月次締めを25%短縮した。
