---
type: case
title: 人とエージェントが共有するID連携型MCPゲートウェイ(WEX)
title_original: How WEX built a shared, identity-aware MCP Gateway for people and agents with Amazon Bedrock AgentCore
company: WEX
industry: financial-services
cloud:
- aws
patterns:
- llm-gateway
- ai-agent
- policy-as-code
- defense-in-depth
components:
- Amazon Bedrock AgentCore gateway
- AgentCore identity
- AgentCore policy
- Cedar
- Okta
- Amazon CloudFront
- AWS WAF
- Lambda@Edge
- Amazon VPC Lattice
- Amazon CloudWatch
- Grafana Cloud
- MCP
outcome:
  type: risk-compliance
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/how-wex-built-a-shared-identity-aware-mcp-gateway-for-people-and-agents-with-amazon-bedrock-agentcore/
published_at: '2026-12-28'
---

## 概要

WEXは、約6,500人の従業員とAIエージェントがJiraやGitHubなどの社内システムに到達する共有MCPサービスをAgentCore上に構築した。呼び出しはOkta発行のIDを持ち、代理実行は本人の権限で行われる。

## 設計のポイント

- 認証・認可・認証情報の払い出し・監査を、各エージェント内ではなく共有の制御点に集約する。
- ツール呼び出しごとのCedarポリシー評価をエージェントコードの外に置く。
- 代理実行はトークン交換で本人の権限を下流まで伝え、共有サービスアカウントを使わない。

## 使いどころ

- 規制業種でエージェントの操作主体を追跡する必要があるセキュリティ担当。
- 各チームが個別に作っているツール連携を一本化したいプラットフォームチーム。
