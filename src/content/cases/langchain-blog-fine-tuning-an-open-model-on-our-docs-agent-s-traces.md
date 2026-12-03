---
type: case
title: 本番トレースでドキュメントQAエージェント用のオープンモデルを微調整
title_original: Fine-tuning an open model on our docs agent's traces
company: LangChain
industry: cross-industry
cloud: []
patterns:
- fine-tuning
- eval
- ai-agent
- cost-optimization
components:
- Chat LangChain
- LangSmith
- GLM 5.3 Flash
- GLM 5.3
- Gemini 3.5 Flash Lite
- GPT-6.1 Sol
outcome:
  type: cost
source_id: langchain-blog
source_name: LangChain Blog
source_url: https://www.langchain.com/blog/fine-tuning-an-open-model-on-our-docs-agents-traces
published_at: '2026-12-02'
---

## 概要

LangChainがChat LangChainの本番トレースから作ったタスクでGLM 5.3 Flashを事後学習し、本番投入した事例。ベンチマークは0.679から0.735へ向上してGPT-6.1 Solに迫り、コストはそれより83%低い。

## 設計のポイント

- 本番トレースを利用パターンに分類して評価タスク化し、改善余地が出るよう難問を多めにした保留セットを作る。
- ツールやデータを本番同等に模擬した環境で評価し、スコア差がモデル起因になるようにする。
- 学習手法はスコアだけでなくツール呼び出し数やレイテンシの変化も見て選ぶ（採用は回答のみのDPO）。
- 全面切り替えの前にトラフィックを分割し、オンライン評価で根拠性やレイテンシを確認する。

## 使いどころ

- フロンティアモデルのコストが重い特化型エージェントを運用するチーム。
- 自社トレースを使った微調整の進め方と評価設計を知りたい場面。
