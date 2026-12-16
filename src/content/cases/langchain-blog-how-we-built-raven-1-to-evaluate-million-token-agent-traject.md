---
type: case
title: 数百万トークンのエージェント軌跡を安価に評価する2段モデル raven-1 の作り方
title_original: How we built raven-1 to evaluate million-token agent trajectories
company: LangChain
industry: cross-industry
cloud: []
patterns:
- eval
- llmops
- context-engineering
- inference-optimization
components:
- raven-1
- LangSmith
- Qwen
outcome:
  type: cost
source_id: langchain-blog
source_name: LangChain Blog
source_url: https://www.langchain.com/blog/how-we-built-raven-1-million-token-trajectories
published_at: '2026-12-16'
---

## 概要

LangChainはエージェント軌跡の評価専用モデルraven-1を、小型の射影モデルで関連箇所を選び、判断モデルで回答と根拠を出す2段構成で構築した。社内ベンチマークではOpus 5.5の90%の精度を450分の1のコストで達成したとする。

## 設計のポイント

- 「関連情報の特定」と「推論」を分離し、全文は小型モデルで読み、高価な処理は抽出後のトークンに限る。
- 7,000万パラメータの射影モデルが128トークン単位で質問との関連度を採点し、上位を元の順序のまま詰める。
- 大きなオープン推論モデルからMoEの判断モデルを蒸留し、単一GPUで動くよう最適化する。

## 使いどころ

- 本番の全トレースを評価したいがフロンティアモデルのコストが見合わないチーム。
- 長時間動くエージェントの失敗箇所を根拠付きで特定したいLLMOps担当。
