---
type: guidance
title: SPIREで署名アルゴリズム移行を進める暗号アジリティの考え方
title_original: When can you retire a signing algorithm?
ai_relevant: false
industry: cross-industry
cloud: []
patterns: []
components: []
outcome:
  type: risk-compliance
source_id: cncf-blog
source_name: CNCF Blog
source_url: https://www.cncf.io/blog/2026/12/25/when-can-you-retire-a-signing-algorithm/
published_at: '2026-12-25'
---

## 概要

SPIRE 1.17.0がワークロード資格情報の署名曲線の既定をP-256からP-384へ変更したことを題材に、署名アルゴリズム移行で調整が必要なリリース数を減らす方法を解説している。受信側が新旧の署名を検証できる状態を先に整え、SPIFFE IDと短命な資格情報の鍵ローテーションを使ってML-DSAなどの耐量子署名への移行に備える。
