---
type: announcement
title: Z.aiのGLM 5.4がAmazon Bedrockで利用可能に
title_original: Introducing GLM 5.4 on Amazon Bedrock
company: AWS
industry: cross-industry
cloud:
- aws
patterns:
- ai-agent
- multi-model-routing
components:
- Amazon Bedrock
- GLM 5.4
- OpenCode
- Amazon Bedrock Guardrails
- Amazon Bedrock AgentCore
outcome:
  type: productivity
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/introducing-glm-5-4-on-amazon-bedrock/
published_at: '2026-12-18'
---

## 概要

コーディングと多段推論に重点を置くZ.aiの最新モデルGLM 5.4が、Amazon Bedrockのトークン従量課金APIで利用可能になった。コンソール、OpenAI互換API、コーディングエージェントOpenCodeから呼び出す手順を紹介している。

## 設計のポイント

- クロスリージョン推論プロファイルは、可用性重視ならGlobal、米国内に推論を留める必要があるならUSを選ぶ。
- 長期のAPIキーより、AWS認証情報から生成する短期ベアラートークンを優先する。
- IAMは推論プロファイルと基盤モデルARNに絞り、基盤モデル側は推論プロファイル経由を条件で限定する。

## 使いどころ

- モデル配信基盤を自前で運用せずにオープン系フラッグシップモデルを試したい開発者。
- OpenAI互換クライアントやコーディングエージェントの接続先をBedrockにしたいチーム。
