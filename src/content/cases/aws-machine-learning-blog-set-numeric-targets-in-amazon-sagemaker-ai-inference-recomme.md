---
type: announcement
title: SLOの数値目標を満たす最安の推論構成を探すSageMaker AI推奨機能
title_original: Set numeric targets in Amazon SageMaker AI inference recommendations
company: AWS
industry: cross-industry
cloud:
- aws
patterns:
- inference-optimization
- cost-optimization
- llmops
components:
- Amazon SageMaker AI
- Amazon S3
- Boto3
- AWS Price List
outcome:
  type: cost
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/set-numeric-targets-in-amazon-sagemaker-ai-inference-recommendations/
published_at: '2026-12-18'
---

## 概要

SageMaker AIの推論レコメンデーションで、レイテンシ・スループット・コストの数値目標を指定できるようになった。実GPUインスタンスで候補構成をベンチマークし、目標を満たすもの(MET)を安い順に返し、満たすものがなければ不足幅の小さい候補を示す。

## 設計のポイント

- 最安や最速といった方向性の最適化ではなく、p90レイテンシなどのSLOを数値の制約にしてから最安構成を選ぶ。
- レイテンシはモデル1コピーで、スループットとコストはデプロイ全体で判定するというように、指標ごとに評価単位を分ける。
- 失敗リクエストが1%を超える測定は目標達成と扱わず、パーセンタイル算出に足る完了数も確認する。

## 使いどころ

- 生成AIの推論エンドポイントでSLOとコストを両立するインスタンスやGPU並列構成を決めたいMLエンジニア。
- 自作ベンチマークスクリプトの準備や後片付け、価格計算の手間を減らしたいチーム。
