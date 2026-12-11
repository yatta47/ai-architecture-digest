---
type: case
title: DataboxのAI分析官Genieに長期記憶を持たせるAgentCore Memory
title_original: How Databox built personalization into Genie with Amazon Bedrock AgentCore Memory
company: Databox
industry: other
cloud:
- aws
patterns:
- memory-consolidation
- context-engineering
- multi-tenant-rag
- ai-agent
components:
- Amazon Bedrock AgentCore Memory
- LangGraph
- Databox Genie
outcome:
  type: productivity
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/how-databox-built-personalization-into-genie-with-amazon-bedrock-agentcore-memory/
published_at: '2026-12-10'
---

## 概要

DataboxはAI分析官Genieに、会話をまたいでユーザー固有の文脈を保持する長期記憶をAgentCore Memoryで実装した。既存のLangGraphエージェントを書き換えずに組み込め、エージェント起動前に記憶をロードし、ワークスペース単位で分離する。

## 設計のポイント

- 既存エージェントを書き換えずに済むマネージドな記憶サービスを選ぶ。
- エージェント開始前に記憶をロードしてプロンプト文脈に反映する。
- 記憶をユーザー／ワークスペースごとに分離する。
- 数値計算は言語モデルでなく分析クエリエンジンに任せ、再現性を保つ。

## 使いどころ

- 毎回の文脈説明を省きたいAIアシスタント製品。
- 複数クライアントを扱う運用担当者向け分析。
- 小規模チームがメモリ基盤を自作せず導入したい場面。
