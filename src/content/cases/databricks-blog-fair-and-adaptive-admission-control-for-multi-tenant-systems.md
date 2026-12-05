---
type: case
title: Databricks：マルチテナントRPC基盤の適応型アドミッション制御
title_original: Fair and Adaptive Admission Control for Multi-Tenant Systems
ai_relevant: false
company: Databricks
industry: cross-industry
cloud: []
patterns: []
components: []
outcome:
  type: reliability
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/fair-and-adaptive-admission-control-multi-tenant-systems
published_at: '2026-12-04'
---

## 概要

Databricksは、プロセスの健全性に応じて同時実行数を調整し、テナント公平性を保つ適応型アドミッション制御（AAC）を統一RPCフレームワークに組み込んだ。類似の過負荷インシデント比較で、原因でないテナントの可用性は91.43%から99.79%に、p90遅延は327msから52msに改善した。
