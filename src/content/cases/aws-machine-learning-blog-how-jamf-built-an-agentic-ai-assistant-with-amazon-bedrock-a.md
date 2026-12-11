---
type: case
title: Jamfの管理者向けAIアシスタント：LambdaからAgentCoreへ進化したマルチテナント構成
title_original: How Jamf built an agentic AI assistant with Amazon Bedrock AgentCore
company: Jamf
industry: other
cloud:
- aws
patterns:
- ai-agent
- multi-tenant-rag
- guardrails
- llmops
components:
- Amazon Bedrock
- Amazon Bedrock AgentCore
- Strands Agents SDK
- AWS Lambda
- API Gateway
- FastAPI
- Claude
outcome:
  type: productivity
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/how-jamf-built-an-agentic-ai-assistant-with-amazon-bedrock-agentcore/
published_at: '2026-12-10'
---

## 概要

Jamfは3,360万台超のAppleデバイスを管理する製品に、自然言語で問い合わせできるAIアシスタントを搭載した。Lambda上の自前オーケストレーションからStrands Agents SDKとAgentCore runtimeへ移行し、複数リージョン・マルチテナント分離で運用して週次利用は約3倍になった。

## 設計のポイント

- ゲートウェイのオーソライザでテナントを特定し、ユーザーコンテキストをエージェントまで伝播して既存のアクセス制御を守る。
- ツールは読み取り専用のJamf APIに限定し、出典付きで回答する。
- 製品の成熟に合わせて自前オーケストレーションからマネージド基盤へ段階移行する。
- Bedrockのアプリケーション推論プロファイルで利用を分離・把握する。

## 使いどころ

- SaaSに自然言語アシスタントを組み込みたいプロダクトチーム。
- マルチテナントでデータ分離が必須のエージェント。
- 自作エージェント基盤をマネージドへ移行する検討時。
