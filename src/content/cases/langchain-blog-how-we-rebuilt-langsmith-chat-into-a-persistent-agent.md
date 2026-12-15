---
type: case
title: LangSmith Chatを目標志向の常駐エージェントに作り替えた事例
title_original: How we rebuilt LangSmith Chat into a persistent agent
company: LangChain
industry: cross-industry
cloud: []
patterns:
- ai-agent
- context-engineering
- llmops
components:
- LangSmith Chat
- LangSmith Engine
- Slack
outcome:
  type: productivity
source_id: langchain-blog
source_name: LangChain Blog
source_url: https://www.langchain.com/blog/how-we-rebuilt-langsmith-chat-into-a-persistent-agent
published_at: '2026-12-14'
---

## 概要

トレースに関する質問に答えるチャットを、目標を持ち本番トレースを監視して改善案を出す常駐エージェント（Engine）へ統合した事例。Slackでもチームで利用できる。

## 設計のポイント

- ユーザーが目標を設定し、エージェントが継続的に追う。
- アラートやダッシュボードの作成も代行させる。

## 使いどころ

- 継続的な分析やフォローアップが必要な運用業務に効く。
