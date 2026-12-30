---
type: case
title: Kubernetes v1.38のメモリ割り当て削減によるAPIサーバー書き込み性能向上
title_original: 'Kubernetes v1.38: Scaling API Server Write Throughput by Cutting Allocations'
ai_relevant: false
company: Google
industry: cross-industry
cloud: []
patterns: []
components: []
outcome:
  type: reliability
source_id: kubernetes-blog
source_name: Kubernetes Blog
source_url: https://kubernetes.io/blog/2026/12/29/kubernetes-v1-38-api-server-write-throughput/
published_at: '2026-12-29'
---

## 概要

大規模クラスタのボトルネックがetcdではなくkube-apiserverのGoのGCであることを受け、v1.38ではリクエストごとのメモリ割り当てを約30%削減した。etcdを変えずにPodの健全な書き込み上限が1,800 QPSから4,800 QPSへ向上し、1,000 QPS時のAPIサーバーCPUは54%減った。
