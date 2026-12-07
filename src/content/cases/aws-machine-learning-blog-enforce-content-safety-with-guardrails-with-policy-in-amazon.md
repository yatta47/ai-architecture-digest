---
type: guidance
title: AgentCore Policyでガードレールをゲートウェイ境界に適用
title_original: Enforce content safety with guardrails with Policy in Amazon Bedrock AgentCore
industry: cross-industry
cloud:
- aws
patterns:
- guardrails
- policy-as-code
- ai-agent
components:
- Amazon Bedrock AgentCore
- Amazon Bedrock Guardrails
- AWS CDK
outcome:
  type: risk-compliance
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/enforce-content-safety-with-guardrails-with-policy-in-amazon-bedrock-agentcore/
published_at: '2026-12-07'
---

## 概要

AgentCore PolicyとBedrock Guardrailsを使い、ゲートウェイでリクエストとツール出力のコンテンツ安全性を評価する方法を解説する。エージェントのコードを変えず、認可判断としてコンテンツ安全を扱う。

## 設計のポイント

- 安全性評価をエージェント外のゲートウェイで行う。
- 入力のforbid/permitと出力のsuppressOutputで制御する。
- CDKでポリシーとログ出力まで一式デプロイする。

## 使いどころ

- 複数エージェントに共通の安全基準を適用したい基盤チーム。
