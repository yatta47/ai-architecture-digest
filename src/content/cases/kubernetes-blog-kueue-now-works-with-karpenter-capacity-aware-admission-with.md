---
type: announcement
title: KueueがKarpenterの容量確保を待ってジョブを受け付ける
title_original: 'Kueue now works with Karpenter: capacity-aware admission with CapacityBuffers'
ai_relevant: false
company: Kubernetes
industry: cross-industry
cloud: []
patterns: []
components: []
outcome:
  type: reliability
source_id: kubernetes-blog
source_name: Kubernetes Blog
source_url: https://kubernetes.io/blog/2026/12/08/kueue-karpenter-capacitybuffers/
published_at: '2026-12-08'
---

## 概要

Kueue v0.21がCapacityBuffer admission checkを備え、Karpenterがノード容量を確保したことを確認してからワークロードを受け付けられるようになった(アルファ)。クォータがあってもノードが未起動でPodがPendingになり、クォータを占有し続ける問題を避ける。
