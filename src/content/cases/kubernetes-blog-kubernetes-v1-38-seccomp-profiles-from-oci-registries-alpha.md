---
type: announcement
title: Kubernetes v1.38でseccompプロファイルをOCIレジストリから取得可能に（alpha）
title_original: 'Kubernetes v1.38: Seccomp profiles from OCI registries (alpha)'
ai_relevant: false
company: Kubernetes
industry: cross-industry
cloud: []
patterns: []
components: []
outcome:
  type: risk-compliance
source_id: kubernetes-blog
source_name: Kubernetes Blog
source_url: https://kubernetes.io/blog/2026/12/22/kubernetes-v1-38-seccomp-profiles-from-oci-registries-alpha/
published_at: '2026-12-22'
---

## 概要

Kubernetes v1.38のalpha機能で、PodがseccompプロファイルをコンテナイメージのようにOCIレジストリから取得できるようになった。取得したプロファイルはノードの基準プロファイルとの積になるため、制限を強めることだけができる。
