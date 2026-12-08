---
type: announcement
title: SageMaker StudioからHyperPod EKSの学習・デプロイ・観測を操作
title_original: Introducing training, model deployment, and observability capabilities for SageMaker HyperPod EKS in SageMaker
  Studio
company: Amazon Web Services
industry: cross-industry
cloud:
- aws
patterns:
- llmops
- inference-optimization
components:
- Amazon SageMaker HyperPod
- Amazon SageMaker Studio
- Amazon EKS
- Amazon Managed Grafana
- Amazon CloudWatch
- Kueue
- KubeRay
outcome:
  type: productivity
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/introducing-training-model-deployment-and-observability-capabilities-for-sagemaker-hyperpod-eks-in-sagemaker-studio/
published_at: '2026-12-07'
---

## 概要

SageMaker StudioからHyperPod EKS上の学習ジョブ投入とモデルデプロイをフォームで行えるようになった。メトリクスやログも詳細画面に統合され、kubectlやコンソール切替が不要になる。

## 設計のポイント

- YAMLプレビュー付きのフォームで、Kubernetesマニフェスト作成の負担を隠す。
- 検証済みの計算プリセットとタスクガバナンスで、マルチテナントの優先度と割当を管理する。
- 観測アドオンでメトリクスやイベントを同じ画面に出し、障害診断を短縮する。

## 使いどころ

- Kubernetesに不慣れなデータサイエンティストが分散学習やモデル配信を行う場面。
- 共有GPUクラスタを複数チームで運用する基盤チーム。
