---
type: announcement
title: LangSmith Engine Goals：事業目標を起点に本番トレースからエージェントを改善する
title_original: Toward goal-oriented agent improvement with LangSmith Engine
company: LangChain
industry: cross-industry
cloud: []
patterns:
- llmops
- eval
- ai-agent
components:
- LangSmith
- LangSmith Engine
- Slack
outcome:
  type: quality
source_id: langchain-blog
source_name: LangChain Blog
source_url: https://www.langchain.com/blog/goal-oriented-agent-improvement-langsmith-engine
published_at: '2026-12-04'
---

## 概要

自然言語で目標を伝えると、LangSmith Engineが指標の定義を支援し、本番トレースを調査して改善案を出すGoals機能の発表。社内の制作エージェントでは、小さな修正依頼で動画全体が再生成される問題を特定し、該当シーンだけを直す修正につなげた。

## 設計のポイント

- 事業成果の指標をトレース単位のフィードバックとして記録し、成功例と失敗例の実行経路を比較できるようにする。
- 本番で見つけた失敗を回帰データセットに追加し、修正は全件評価してから出荷する。
- 反復修正では全体を再生成せず、承認済みの成果物を再利用して該当部分だけを更新する。

## 使いどころ

- 本番エージェントの改善優先度を事業指標で決めたいチーム。
- トレースは大量にあるが調査に手が回らないLLMOps担当。
