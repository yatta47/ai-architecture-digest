---
type: announcement
title: 常駐型エージェントを構築・運用するLangSmith Managed Agents
title_original: Introducing LangSmith Managed Agents
company: LangChain
industry: cross-industry
cloud:
- multi-cloud
- on-prem
patterns:
- ai-agent
- guardrails
- memory-consolidation
- human-in-the-loop
components:
- LangSmith Managed Agents
- Deep Agents
- LangSmith Agent Server
- LangSmith Studio
- Slack
- Gmail
outcome:
  type: productivity
source_id: langchain-blog
source_name: LangChain Blog
source_url: https://www.langchain.com/blog/langsmith-managed-agents
published_at: '2026-12-09'
---

## 概要

LangChainは、目標に向けてバックグラウンドで動き続けるエージェントを構築・デプロイするLangSmith Managed Agentsを発表した。長時間実行向けのハーネスに記憶・スケジュール・認証を同梱し、クラウド、BYOC、セルフホストで動かせる。

## 設計のポイント

- 長期稼働のため、状態の永続化・クラッシュ復旧・アイドル時の縮退・実行中の方向修正を基盤側で担う。
- 記憶はユーザー単位とエージェント単位にスコープを分ける。
- モデル/ツールゲートウェイ、外向き通信の制御、キルスイッチ、監査ログで強制的な境界を設ける。

## 使いどころ

- ハーネスやランタイムを自作せずに業務向け常駐エージェントを作りたいチーム。
- データ所在地の要件がある規制業界でのエージェント運用。
