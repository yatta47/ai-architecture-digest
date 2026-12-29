---
type: guidance
title: 無人実行のコーディングエージェントにM2M認証でモデル利用を統制するゲートウェイ構成
title_original: 'No human, no browser, no problem: governed model access with Amazon Bedrock AgentCore'
company: AWS
industry: cross-industry
cloud:
- aws
patterns:
- llm-gateway
- ai-agent
- defense-in-depth
- ci-cd
components:
- Amazon Bedrock AgentCore gateway
- Amazon Bedrock AgentCore runtime
- AgentCore identity
- Amazon Bedrock
- Amazon Cognito
- AWS IAM
- Claude Code
- Okta
outcome:
  type: risk-compliance
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/no-human-no-browser-no-problem-governed-model-access-with-amazon-bedrock-agentcore/
published_at: '2026-12-29'
---

## 概要

CIなど人のいない環境で動くコーディングエージェントに、OAuth 2.0クライアントクレデンシャルで独自IDを与え、AgentCore gateway経由でBedrockのモデルを使わせる構成の手引き。エージェント自体はBedrockの権限を持たない。

## 設計のポイント

- エージェント(またはその種類)ごとにIdPのOAuthクライアントとして登録し、短命JWTで認証する。
- モデル呼び出しのIAM権限はゲートウェイのロールだけに付与し、エージェントにはAWSの認可情報を持たせない。
- 失効はIdP側のクライアント無効化で完結させ、影響範囲を1クライアントに限定する。

## 使いどころ

- CIパイプラインやチケット起点でエージェントを無人実行したいチーム。
- LLM利用のコスト・アクセス・監査を一元化したい企業のプラットフォーム担当。
