---
type: announcement
title: kubectl drainの進捗をNode Conditionで公開（Kubernetes v1.38 alpha）
title_original: 'Kubernetes v1.38: Reporting Node Drain Progress'
ai_relevant: false
industry: cross-industry
cloud: []
patterns: []
components: []
outcome:
  type: reliability
source_id: kubernetes-blog
source_name: Kubernetes Blog
source_url: https://kubernetes.io/blog/2026/12/31/kubernetes-v1-38-kubectl-drain-node-conditions/
published_at: '2026-12-31'
---

## 概要

Kubernetes v1.38で、kubectl drainの状態をDrainInProgressとDrainedの2つのNode Conditionとして公開するalpha機能が追加された。ダッシュボードや保守コントローラーが、cordonやPodの状態から推測せずにドレインの進捗を参照できる。
