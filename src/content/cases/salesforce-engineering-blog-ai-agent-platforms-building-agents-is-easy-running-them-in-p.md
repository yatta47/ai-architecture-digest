---
type: opinion
title: エージェントは作るより運用が難しい：Salesforceの共有AI基盤の考え方
title_original: 'AI agent platforms: building agents is easy, running them in production takes a platform'
company: Salesforce
industry: cross-industry
cloud: []
patterns:
- llm-gateway
- llmops
- ai-agent
- inference-optimization
components:
- LLM Gateway
- AI Router
- Trust Layer
- Temporal
- Spark
- Ray
outcome:
  type: reliability
source_id: salesforce-engineering-blog
source_name: Salesforce Engineering Blog
source_url: https://engineering.salesforce.com/ai-agent-platforms-building-agents-is-easy-running-them-in-production-takes-a-platform/
published_at: '2026-12-21'
---

## 概要

Salesforceの技術責任者が、企業規模でエージェントを運用するには共有基盤が必要だと論じる。LLM Gateway、AI Router、マルチテナント推論、実験と可観測性からなる層構成を紹介する。

## 設計のポイント

- 共通で差別化にならず難しい部分は基盤が持ち、製品を差別化する部分はアプリ側が持つ。
- Gatewayで認証・ルーティング・容量・計量・PIIマスキングやインジェクション防御を一括提供する。
- 本番トラフィックの再生による実験と段階的ロールアウトでエージェントの挙動を安全に変える。
- 戦略が変われば作りかけの内製機能への投資は止める。

## 使いどころ

- 多数のチームがエージェントを作り始めた企業のプラットフォーム責任者。
- 内製か共有基盤利用かを判断する場面。
