---
type: guidance
title: PSIでKubernetesのCPU競合を診断する
title_original: 'Beyond CPU Utilization: Using PSI to Diagnose Kubernetes Resource Contention'
ai_relevant: false
industry: cross-industry
cloud: []
patterns: []
components: []
outcome:
  type: reliability
source_id: kubernetes-blog
source_name: Kubernetes Blog
source_url: https://kubernetes.io/blog/2026/12/01/using-psi-to-diagnose-kubernetes-resource-contention/
published_at: '2026-12-01'
---

## 概要

CPU使用率では分からない実行待ちを、Kubernetes v1.36で安定版となったPSIメトリクスで測る方法を実験で解説している。高使用率でも低圧力の場合や、CPU limitによるスロットリングで低使用率でも高圧力になる場合を区別できる。
