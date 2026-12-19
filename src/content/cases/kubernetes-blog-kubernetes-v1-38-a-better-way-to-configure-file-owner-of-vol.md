---
type: announcement
title: Kubernetes v1.38でボリューム内ファイルの所有UID指定がベータに
title_original: 'Kubernetes v1.38: A Better Way to Configure File Owner of Volume Files'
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
source_url: https://kubernetes.io/blog/2026/12/18/kubernetes-v1-38-atomic-write-volume-user-fields-beta/
published_at: '2026-12-18'
---

## 概要

Kubernetes v1.38で、configMap・secret・downwardAPI・projectedボリュームのファイル所有ユーザー(UID)指定がベータに昇格し、既定で有効になった。restricted Pod Security Standard下でも、rootのinitContainerでchownする回避策なしに所有者要件を満たせる。
