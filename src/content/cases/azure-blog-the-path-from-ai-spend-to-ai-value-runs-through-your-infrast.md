---
type: announcement
title: AIエージェントでコストと稼働状況を結び付けるAzureの継続的FinOps
title_original: The path from AI spend to AI value runs through your infrastructure
company: Microsoft
industry: cross-industry
cloud:
- azure
patterns:
- ai-agent
- cost-optimization
- human-in-the-loop
components:
- Azure Copilot
- Azure SRE Agent
- Azure Copilot Optimization Agent
- Azure Resource Manager MCP Server
- Azure MCP
- Azure Advisor
- Microsoft Cost Management
- GitHub Copilot
- Microsoft Foundry
- Agent 365
outcome:
  type: cost
source_id: azure-blog
source_name: Azure Blog
source_url: https://azure.microsoft.com/en-us/blog/the-path-from-ai-spend-to-ai-value-runs-through-your-infrastructure/
published_at: '2026-12-14'
---

## 概要

AIとエージェントの利用で変動するコストを、インフラの稼働状況と結び付けて継続的に最適化するAzureの新機能を紹介する記事。設計時の見積もりから異常調査、根拠付きの最適化提案までをエージェントが支援し、実行の判断は人が持つ。

## 設計のポイント

- コストは単独で判断せず、性能・信頼性・セキュリティの信号と同じリソース上で突き合わせてトレードオフを評価する。
- MCPサーバー経由でコーディングエージェントにコスト見積もりを渡し、デプロイ前の設計段階でコストを検討する。
- エージェントは根拠・代替案・レビュー用スクリプトを提示し、何をいつ実行するかは人が決める。

## 使いどころ

- AIワークロードの支出急増の原因を調べたい運用チームやFinOps担当者。
- 定期的なコストレビューや異常調査をエージェントで自動化し、結果をTeamsで共有したい組織。
