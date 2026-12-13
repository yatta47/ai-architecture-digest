---
type: case
title: LangSmithのトレースとevalで社内エージェントRobinのコストを42%削減
title_original: What It Actually Takes to Build on the Second Frontier of Intelligence
company: LangChain
industry: cross-industry
cloud: []
patterns:
- multi-model-routing
- eval
- cost-optimization
- llmops
components:
- LangSmith
- Robin
- Jev
- Slack
outcome:
  type: cost
source_id: langchain-blog
source_name: LangChain Blog
source_url: https://www.langchain.com/blog/second-frontier-of-intelligence
published_at: '2026-12-12'
---

## 概要

LangChainは、Slack上の社内汎用エージェントRobinにLangSmithを使って「アウトカム定義→eval→モデル選定→難易度別ルーティング→継続運用」のループを適用し、品質低下なしにスレッドあたり平均コストを42%削減した。本番トレースから、タスク完了度とユーザー摩擦をオンラインevalで採点している。

## 設計のポイント

- まず全実行をトレースとして記録し、実トラフィックからアウトカムとevalを作ってからモデル比較・ルーティングを決める。
- PRマージ率のような明確な指標が無いタスクには、決定モデルによるyes/no質問でタスク完了を、再質問の有無でユーザー摩擦を近似するオンラインevalを使う。
- 複数人が混在するSlackスレッドは、evaluatorでノイズを除去してから採点する。
- 難易度に応じて安価なモデルへルーティングし、評価ループを回し続けて維持する。

## 使いどころ

- 全リクエストをフロンティアモデルに送っていて、品質を保ったままコストを下げたいエージェント運用チーム。
- 明確な成功指標が無い業務エージェントの成果を、本番トレースから継続的に測りたいとき。
