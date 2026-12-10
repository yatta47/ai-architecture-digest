---
type: guidance
title: 購入者の署名付き承認で会話内決済を安全に実行するAgentCore payments
title_original: Enable safe agentic payments through your agent with AgentCore payments
company: AWS
industry: retail
cloud:
- aws
patterns:
- ai-agent
- guardrails
- human-in-the-loop
- policy-as-code
components:
- Amazon Bedrock AgentCore payments
- AgentCore Identity
- AgentCore Gateway
- Policy in Amazon Bedrock AgentCore
- Stripe
- PayPal
- Amazon Pay
outcome:
  type: risk-compliance
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/enable-safe-agentic-payments-through-your-agent-with-agentcore-payments/
published_at: '2026-12-09'
---

## 概要

ショッピングエージェントが会話内で決済まで完了できるようにするAgentCore paymentsの解説。購入者がホストされたウィジェットで内容を承認し、署名された承認の範囲でのみ決済が実行される。

## 設計のポイント

- 支払いインテントはモデルではなくコードがカタログ価格から作成し、エージェントにはIDと状態だけを返す。
- 決済プロバイダの認証情報とカード情報はエージェントを経由させず、プロンプトインジェクションの影響範囲外に置く。
- ツール呼び出しはゲートウェイ経由に限定し、Cedarポリシーで数量などの上限を決定的に検査する。
- 事前承認の後払いでも、承認額を超える請求は基盤側で拒否する。

## 使いどころ

- 自社サイトのショッピングエージェントに決済を組み込みたい事業者や構築パートナー。
- エージェントに金銭を扱わせる際の信頼境界を設計する場面。
