---
type: guidance
title: SageMaker AIで本番の回答品質を継続評価し、安いモデルへの置き換えを判断する
title_original: Monitor, compare, and improve models with generative AI online model monitoring in SageMaker AI optimizer
company: AWS
industry: cross-industry
cloud:
- aws
patterns:
- eval
- llmops
- fine-tuning
- cost-optimization
components:
- Amazon SageMaker AI
- SageMaker AI optimizer
- Amazon CloudWatch
- AWS Lambda
- Amazon Bedrock
- Qwen3
outcome:
  type: quality
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/monitor-compare-and-improve-models-with-generative-ai-online-model-monitoring-in-sagemaker-ai-optimizer/
published_at: '2026-12-15'
---

## 概要

SageMaker AIのオンラインモデル監視は本番トレースをサンプリングしてLLM判定などで採点し、合格率をCloudWatchに出す。記事では障害検知、シャドー比較、ファインチューニングを経て、4分の1規模のモデルが本番と同等の品質に達するまでを示す。

## 設計のポイント

- HTTP成功や遅延では分からない品質劣化を、忠実性・有用性・文体の合格率で監視する。
- 候補モデルをシャドー variant に流し、本番と同じ評価基準で比較する。
- 失敗トレースをデータセット化して再学習し、学習に使わない質問で検証する。
- トレースは全文を含むため、保持期間・KMS暗号化・アクセス制限を設定する。

## 使いどころ

- 推論コスト削減のため小型モデルへの移行を検討するチーム。
- RAGや検索ステップの不具合を品質指標で早期に捉えたい運用担当。
