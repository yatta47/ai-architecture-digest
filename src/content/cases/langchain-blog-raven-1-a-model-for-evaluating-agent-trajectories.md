---
type: announcement
title: 全エージェント実行を根拠付きで評価する軌跡評価モデル raven-1 を提供開始
title_original: 'raven-1: a model for evaluating agent trajectories'
company: LangChain
industry: cross-industry
cloud: []
patterns:
- eval
- llmops
- ai-agent
components:
- raven-1
- LangSmith
- OpenRouter
outcome:
  type: cost
source_id: langchain-blog
source_name: LangChain Blog
source_url: https://www.langchain.com/blog/raven-1-evaluating-agent-trajectories
published_at: '2026-12-16'
---

## 概要

LangChainは数百万トークンの軌跡を扱い、複数の評価質問に一括で答えて根拠箇所を示すraven-1を公開した。LangSmithのオンライン評価とOpenRouterで提供し、サンプリングではなく全件評価を狙う。

## 設計のポイント

- 1回の呼び出しで複数の評価質問にまとめて回答させる。
- 判定だけでなく該当メッセージやツール呼び出しの位置（根拠スパン）を返す。
- トレースを重複排除して順序付けた軌跡に変換してから評価する。

## 使いどころ

- 本番エージェントのループ化やツール失敗、ユーザーの不満を継続監視したいチーム。
