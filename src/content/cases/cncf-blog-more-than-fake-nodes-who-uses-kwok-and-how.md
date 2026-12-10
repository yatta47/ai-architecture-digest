---
type: guidance
title: 本番クラスタの状態をKWOKで再現して変更を検証するKubernetes運用パターン
title_original: 'More than fake nodes: Who uses KWOK and how'
ai_relevant: false
company: Adobe
industry: cross-industry
cloud: []
patterns: []
components: []
outcome:
  type: reliability
source_id: cncf-blog
source_name: CNCF Blog
source_url: https://www.cncf.io/blog/2026/12/10/more-than-fake-nodes-who-uses-kwok-and-how/
published_at: '2026-12-10'
---

## 概要

kubeletなしでノードとPodを模擬するKWOKの採用状況と使い方を紹介する記事。Adobeは本番クラスタのスナップショットを模擬クラスタに再生し、スケジューリングやオートスケーリングの変更をCIで出荷前に検証している。
