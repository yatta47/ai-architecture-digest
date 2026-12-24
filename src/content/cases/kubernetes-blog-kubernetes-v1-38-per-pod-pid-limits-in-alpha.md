---
type: announcement
title: Kubernetes v1.38でPod単位のPID上限がAlpha導入、AIエージェントのサンドボックス封じ込めにも
title_original: 'Kubernetes v1.38: Per-Pod PID Limits in Alpha'
ai_relevant: false
industry: cross-industry
cloud: []
patterns: []
components: []
outcome:
  type: reliability
source_id: kubernetes-blog
source_name: Kubernetes Blog
source_url: https://kubernetes.io/blog/2026/12/23/kubernetes-v1-38-per-pod-pid-limits/
published_at: '2026-12-23'
---

## 概要

Kubernetes v1.38で、Podごとにプロセス数上限（spec.resources.limits.pids）を設定できる機能がAlphaで追加された。ノード上限より緩くはできず、信頼できないワークロードのfork bombを当該Pod内に封じ込められる。
