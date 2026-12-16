---
type: case
title: オープンウェイトモデルと長時間自律エージェントでタンパク質バインダーを設計
title_original: Advancing scientific discovery with Deep Agents, LangSmith and open-weight models
company: LangChain
industry: healthcare
cloud:
- aws
patterns:
- ai-agent
- context-engineering
- llmops
components:
- Deep Agents
- LangGraph
- LangSmith
- Amazon Bedrock
- Amazon EC2
- Kimi K3
- GLM-5.3
outcome:
  type: quality
source_id: langchain-blog
source_name: LangChain Blog
source_url: https://www.langchain.com/blog/scientific-discovery-deep-agents-langsmith-open-weight-models
published_at: '2026-12-16'
---

## 概要

LangChainはDeep AgentsとKimi K3・GLM-5.3を使い、24時間の自律キャンペーンでタンパク質バインダーを設計した。単純な標的ではフロンティアモデルに近い指標スコアを得たが、湿式実験は未実施である。

## 設計のポイント

- CPUのみのコントローラとGPU計算用インスタンスを分け、エージェントが計算ジョブを投入する。
- 長時間実行に備え、要約によるコンテキスト管理、読み書き可能なファイルシステム、サンドボックス実行、状態の復旧を用意する。
- 別のコーディングエージェントがトレースを定期監視し、インフラ障害の修正とハーネス改善を行う。

## 使いどころ

- 長時間の探索型タスクを自社管理のオープンモデルで回したい研究組織。
- 数百ターン先で起きるエージェント失敗を追跡したい開発チーム。
