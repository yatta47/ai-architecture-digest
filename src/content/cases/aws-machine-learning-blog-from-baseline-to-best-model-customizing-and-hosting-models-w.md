---
type: guidance
title: エージェント主導で評価・微調整・配信まで進めるSageMaker AI optimizerの使い方
title_original: 'From baseline to best model: Customizing and hosting models with SageMaker AI optimizer'
company: AWS
industry: cross-industry
cloud:
- aws
patterns:
- fine-tuning
- eval
- prompt-optimization
- ai-agent
components:
- Amazon SageMaker AI optimizer
- Amazon SageMaker Studio
- Amazon Bedrock
- Amazon SageMaker JumpStart
- SageMaker Python SDK
outcome:
  type: productivity
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/from-baseline-to-best-model-customizing-and-hosting-models-with-sagemaker-ai-optimizer/
published_at: '2026-12-17'
---

## 概要

タスクと品質基準を伝えるとAIエージェントが計画を立て、ベースライン評価からプロンプト最適化、微調整、デプロイまで支援する機能の解説。銀行の問い合わせを77の意図に分類する例で手順を示している。

## 設計のポイント

- 先に評価指標と合格閾値を定め、既存モデルで達成できれば微調整を省略する。
- ベースライン、プロンプト最適化、微調整の順にコストの低い手段から試し、同じ基準でリーダーボードに並べる。
- リソース作成や課金が発生する手順は人の承認を必須にする。

## 使いどころ

- ドメイン特化モデルを作りたいが評価設計の知見が少ないMLエンジニアに向く。
- 問い合わせの振り分けなど分類タスクのモデル選定に使える。
