---
type: guidance
title: AgentCore Gatewayで複数バックエンドの認証を1つに集約
title_original: Unify multi-service authentication for AI agents with AgentCore Gateway
industry: cross-industry
cloud:
- aws
patterns:
- ai-agent
- defense-in-depth
components:
- Amazon Bedrock AgentCore Gateway
- Model Context Protocol
- Amazon Cognito
- AWS IAM
- GitHub App
outcome:
  type: risk-compliance
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/unify-multi-service-authentication-for-ai-agents-with-agentcore-gateway/
published_at: '2026-12-07'
---

## 概要

AIエージェントが複数のバックエンドを呼ぶ際の認証情報管理を、AgentCore Gatewayの単一MCPエンドポイントに集約する方法を解説する。ユーザーOAuth、M2M OAuth、IAM署名の3方式から各バックエンドに合うものを選ぶ。

## 設計のポイント

- エージェントは認証情報に触れず、Gatewayが保管・更新・署名を代行する。
- バックエンドごとに3LO・2LO・IAMの認証方式を使い分ける。
- 3LOの同意フローにはMCP 2025-11-25のURL-mode elicitationが必要。

## 使いどころ

- GitHubや社内CI/CDなど複数サービスを呼ぶコーディングエージェントの基盤。
- トークン期限切れによる実行中断を減らしたい運用。
