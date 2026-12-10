---
type: guidance
title: クラスタごとの中間アンカーでLinkerdマルチクラスタの証明書更新を簡素化
title_original: 'Federated anchors: Simplifying Linkerd multicluster trust and certificate rotation'
ai_relevant: false
industry: cross-industry
cloud:
- multi-cloud
patterns: []
components: []
outcome:
  type: reliability
source_id: cncf-blog
source_name: CNCF Blog
source_url: https://www.cncf.io/blog/2026/12/10/federated-anchors-simplifying-linkerd-multicluster-trust-and-certificate-rotation/
published_at: '2026-12-10'
---

## 概要

Linkerdのマルチクラスタ構成では、共有トラストアンカーのローテーションを全クラスタで同時に進める必要があり事故が起きやすい。記事はクラスタごとの中間アンカーを1層追加する「federated anchors」で運用を簡素化する方法を解説する。
