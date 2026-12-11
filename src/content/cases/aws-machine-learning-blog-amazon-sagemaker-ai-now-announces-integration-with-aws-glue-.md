---
type: announcement
title: SageMaker AIがGlue Data CatalogとAWS Contextに統合しAI資産を一元管理
title_original: Amazon SageMaker AI now announces integration with AWS Glue Data Catalog and AWS Context
company: AWS
industry: cross-industry
cloud:
- aws
patterns:
- llmops
- data-federation
- policy-as-code
components:
- Amazon SageMaker AI
- AWS Glue Data Catalog
- AWS Context
- SageMaker AI Studio
- OpenLineage
- AWS IAM
outcome:
  type: risk-compliance
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-ai-now-announces-integration-with-aws-glue-data-catalog-and-aws-context/
published_at: '2026-12-10'
---

## 概要

SageMaker AIのモデル・特徴量グループ・評価器・データセットがGlue Data Catalogに自動登録され、元データから学習・デプロイまでの系譜（OpenLineage互換）を追えるようになった。AWS Contextのナレッジグラフにより、業務用語でAI資産を検索できる。

## 設計のポイント

- データ資産とAI資産を同一カタログに置き、既存のIAM制御で統治する。
- 学習データから推論エンドポイントまでのリネージで監査対応を容易にする。
- ナレッジグラフで業務上の意味から資産を検索し、人にもエージェントにも使わせる。

## 使いどころ

- モデル・特徴量の再利用を進めたいデータサイエンスチーム。
- モデルの根拠データを示す必要があるリスク・コンプライアンス部門。
- AIエージェントに資産探索をさせたい場面。
