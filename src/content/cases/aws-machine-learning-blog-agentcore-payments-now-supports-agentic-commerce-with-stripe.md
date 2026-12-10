---
type: announcement
title: AgentCore paymentsがStripe・PayPal・Amazon Payのエージェントコマースに対応
title_original: AgentCore payments now supports agentic commerce, with Stripe, PayPal and Amazon Pay
company: AWS
industry: retail
cloud:
- aws
patterns:
- ai-agent
- guardrails
- human-in-the-loop
components:
- Amazon Bedrock AgentCore payments
- AgentCore Identity
- AgentCore Gateway
- AgentCore Policy
- AgentCore Observability
- AWS Secrets Manager
- Stripe
- PayPal
- Amazon Pay
outcome:
  type: revenue
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/agentcore-payments-now-supports-agentic-commerce-with-stripe-paypal-and-amazon-pay/
published_at: '2026-12-09'
---

## 概要

AWSはAgentCore paymentsを拡張し、ショッピングエージェントがチャット内で販売を完了できるようにした。購入者がすべての請求を承認し、即時・出荷時・事前承認額内の後払いのいずれでも承認額を超えないことを基盤が保証する。

## 設計のポイント

- エージェントはカートを提案するだけで承認は購入者が行い、カートが変われば再承認を必須にする。
- 決済プロバイダの呼び出しは基盤が担い、認証鍵をエージェントやブラウザに渡さない。
- 複数の決済プロバイダを同一APIに抽象化し、追加時の統合コストを抑える。

## 使いどころ

- 会話からの離脱によるカゴ落ちを減らしたい小売・チケット販売事業者。
- 複数の加盟店に決済対応エージェントを提供するソフトウェア事業者。
