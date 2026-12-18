---
type: guidance
title: Istioメッシュを耐量子暗号へ段階移行する手順
title_original: Istio and post-quantum cryptography (NSA advisory)
ai_relevant: false
company: Istio
industry: cross-industry
cloud: []
patterns: []
components: []
outcome:
  type: risk-compliance
source_id: cncf-blog
source_name: CNCF Blog
source_url: https://www.cncf.io/blog/2026/12/18/istio-pqc-update/
published_at: '2026-12-18'
---

## 概要

NSAの耐量子暗号勧告を受け、Istioプロジェクトが影響範囲と対応を解説した。1.32以降はハイブリッド鍵交換X25519MLKEM768を既定でサポートし、古典曲線の除去と署名・証明書の移行を段階的に進めることを推奨している。
