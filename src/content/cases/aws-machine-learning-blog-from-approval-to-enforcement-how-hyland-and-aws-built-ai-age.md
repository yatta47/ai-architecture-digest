---
type: case
title: 署名付き「パスポート」でAIエージェントの承認を実行時に強制するガバナンス基盤
title_original: 'From approval to enforcement: How Hyland and AWS built AI agent governance with AgentCore'
company: Hyland
industry: cross-industry
cloud:
- aws
patterns:
- ai-agent
- guardrails
- policy-as-code
- defense-in-depth
components:
- Amazon Bedrock AgentCore
- AgentCore Gateway
- Policy in Amazon Bedrock AgentCore
- AWS Agent Registry
- AWS KMS
- Amazon S3
- Amazon CloudFront
- AWS Step Functions
- Amazon DynamoDB
- AWS Lambda
outcome:
  type: risk-compliance
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/from-approval-to-enforcement-how-hyland-and-aws-built-ai-agent-governance-with-agentcore/
published_at: '2026-12-10'
---

## 概要

HylandとAWSは、エージェントのバージョンごとに許可内容と承認者を記した署名付き文書を発行し、起動前とツール呼び出し前の2か所で検証するプロトタイプをAmazon Bedrock AgentCore上に構築した。一時停止と失効を別々に扱い、事前に合意した11項目のチェックで完了を判定した。

## 設計のポイント

- 承認チェックはエージェントのコード外のゲートウェイに置き、エージェントの挙動に依存させない。
- 不変の署名文書と、変化する状態（一時停止リスト・失効リスト）を分けて管理し、全チェックポイントが毎回参照する。
- 本人確認と署名検証はインターセプター、個々の操作の可否はCedarポリシーと役割を分ける。
- 変更ログはS3 Object LockのCOMPLIANCEモードで管理者も改ざん・削除できないようにする。

## 使いどころ

- エージェントの承認・停止・監査の要件が厳しい企業のプラットフォームチーム。
- 複数バージョンのエージェントを並行運用し、特定版だけを即時停止したい場面。
