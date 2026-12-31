---
type: announcement
title: HyperPodクラスタ上で自社トラフィックを使いLLM配信構成を自動ベンチマークして推奨
title_original: Amazon SageMaker Optimized Generative AI inference recommendations are now available on your Amazon SageMaker
  HyperPod clusters
company: Amazon Web Services
industry: cross-industry
cloud:
- aws
patterns:
- inference-optimization
- cost-optimization
- llmops
components:
- Amazon SageMaker HyperPod
- Amazon EKS
- NVIDIA AIPerf
- AWS CloudFormation
- Amazon S3
- SageMaker Model Registry
- EAGLE 3
outcome:
  type: cost
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-optimized-generative-ai-inference-recommendations-are-now-available-on-your-amazon-sagemaker-hyperpod-clusters/
published_at: '2026-12-30'
---

## 概要

SageMakerの推論推奨機能がHyperPod（EKS）クラスタで利用可能になった。トラフィックと目標（スループット・TTFT・コスト）を指定すると、候補構成を一時追加ノード上で実測し、順位付きの推奨とKubernetesマニフェストを返す。

## 設計のポイント

- コンテナ・テンソル並列度・バッチサイズなどの組合せは手作業で探さず、目標指標を一つ決めて実測で順位付けする。
- ベンチマークは一時追加した専用ノードで行い、他ワークロードの影響を受けた測定値は破棄する。
- ベンチマークPodは優先度0かつプリエンプションなしにして、本番ワークロードを押しのけないようにする。
- 出力を実測済みのDeploymentとServiceのマニフェストにして、そのままデプロイへつなげる。

## 使いどころ

- HyperPodでLLMを自前配信し、GPUの利用効率を上げたいプラットフォームチーム。
- モデルや配信ソフトの更新のたびに必要になる構成チューニングを省力化したい場面。
