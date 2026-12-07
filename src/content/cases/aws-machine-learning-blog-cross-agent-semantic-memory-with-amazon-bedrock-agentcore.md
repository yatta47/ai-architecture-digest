---
type: guidance
title: AgentCore memoryでエージェント間の意味記憶を共有
title_original: Cross-agent semantic memory with Amazon Bedrock AgentCore
industry: retail
cloud:
- aws
patterns:
- memory-consolidation
- ai-agent
- multi-agent-orchestration
components:
- Amazon Bedrock AgentCore memory
outcome:
  type: quality
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/cross-agent-semantic-memory-with-amazon-bedrock-agentcore/
published_at: '2026-12-07'
---

## 概要

営業・サポート・推薦の各エージェントが、名前空間とメモリ戦略を使い1つの記憶ストアを共有する設計。顧客が同じ説明を繰り返さずに済む。

## 設計のポイント

- 階層的な名前空間で読み書き範囲を制御する。
- 会話から知識を自動抽出するメモリ戦略を使う。
- 意味検索で関連記憶を引く。

## 使いどころ

- 複数エージェントで顧客対応する企業。
