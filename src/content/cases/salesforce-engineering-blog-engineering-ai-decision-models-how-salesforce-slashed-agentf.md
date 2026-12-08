---
type: case
title: 単一トークン予測でAgentforceのルーティングを30倍高速化
title_original: 'Engineering AI Decision Models: How Salesforce Slashed Agentforce Routing Latency by More Than 30x'
company: Salesforce
industry: cross-industry
cloud: []
patterns:
- ai-agent
- inference-optimization
- fine-tuning
components:
- Koa Decisions
- HyperClassifier
- Agentforce
- Gemma
outcome:
  type: speed
source_id: salesforce-engineering-blog
source_name: Salesforce Engineering Blog
source_url: https://engineering.salesforce.com/engineering-ai-decision-models-how-salesforce-slashed-agentforce-routing-latency-by-more-than-30x/
published_at: '2026-12-07'
---

## 概要

SalesforceはGemmaをベースに判断専用モデルKoa Decisionsを開発し、分類を単一トークン予測として扱うことでAgentforceのトピックルーティング遅延を30倍以上削減した。1.5秒の判断を50〜150ミリ秒に短縮する。

## 設計のポイント

- 推論や生成が要る処理と離散的な判断だけの処理を分け、後者に専用モデルを使う。
- 出力を単一トークンの予測に再定式化し、逐次デコードのボトルネックを避ける。
- デコーダ型LLMの言語理解を保ちつつ、出力を高速で予測可能な部品として扱う。

## 使いどころ

- 応答時間の制約が厳しいエージェントのルーティングや分類。
- 汎用LLMのコストと遅延を下げたい企業向けAI基盤。
