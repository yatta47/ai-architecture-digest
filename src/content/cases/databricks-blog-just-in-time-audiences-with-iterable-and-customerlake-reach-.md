---
type: guidance
title: IterableとCustomerLakeで顧客行動を数分で配信に反映するオーディエンス更新
title_original: 'Just-in-time audiences with Iterable and CustomerLake: reach customers while it matters'
ai_relevant: false
company: Databricks
industry: retail
cloud: []
patterns: []
components: []
outcome:
  type: revenue
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/just-in-time-audiences-iterable-databricks-customerlake
published_at: '2026-12-16'
---

## 概要

クリックなどのイベントを約1分でレイクハウスに取り込み、更新したオーディエンスを毎分配信基盤へ同期する構成の解説。Kafkaを使わず、小さなアプリがエクスポートAPIをポーリングし、クリックから約3分半でメールが届いた。
