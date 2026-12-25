---
type: guidance
title: OpenEverestによるKubernetes上の自前DBaaS構築とプロバイダ分離設計
title_original: How to build your own DBaaS
ai_relevant: false
company: Solanica
industry: cross-industry
cloud: []
patterns: []
components: []
outcome:
  type: productivity
source_id: cncf-blog
source_name: CNCF Blog
source_url: https://www.cncf.io/blog/2026/12/24/how-to-build-your-own-dbaas/
published_at: '2026-12-24'
---

## 概要

CNCF Sandboxとなったオープンソースの「OpenEverest」を使い、Kubernetesのデータベースオペレーターを束ねて自前のDBaaSを構築する方法を解説している。v2ではエンジン固有のロジックをコアから独立リリースできるプロバイダへ切り出し、共通のInstanceリソースとUIスキーマで拡張できるようにした。
