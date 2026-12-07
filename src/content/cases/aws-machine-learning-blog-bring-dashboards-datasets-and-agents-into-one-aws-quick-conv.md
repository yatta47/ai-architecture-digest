---
type: case
title: MCPとAgentCore Gatewayでダッシュボード・データセット・エージェントを1つの会話に統合
title_original: Bring dashboards, datasets, and agents into one AWS Quick conversation
company: AWS
industry: cross-industry
cloud:
- aws
patterns:
- ai-agent
- text-to-sql
- context-engineering
components:
- AWS Quick
- Amazon Bedrock AgentCore Gateway
- Model Context Protocol
outcome:
  type: productivity
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/bring-dashboards-datasets-and-agents-into-one-aws-quick-conversation/
published_at: '2026-12-07'
---

## 概要

AWS社内で14個に増えた分析ツールやエージェントを、AWS QuickとMCP、AgentCore Gatewayで1つの会話に統合した事例。ユーザーが情報源を選ばず質問できる。

## 設計のポイント

- 大きな1エージェントではなく、MCPで多数のツールを束ねる。
- ドメイン文脈を毎回確実に適用する仕組みを用意する。
- ユーザーIDをホップ間で引き継ぎ、行レベルセキュリティを保つ。

## 使いどころ

- 既存ダッシュボードが多い組織の会話型分析。
- エージェント乱立を整理したい社内基盤チーム。
