---
type: opinion
title: 単一モデルに固定しないマルチモデル運用とGatewayによる統制
title_original: 'Multi-AI on Databricks: the 2026 models and how to choose'
company: Databricks
industry: cross-industry
cloud:
- multi-cloud
patterns:
- llm-gateway
- multi-model-routing
- eval
- cost-optimization
components:
- Databricks
- Unity Gateway
- AI Playground
- Databricks AI Index
outcome:
  type: cost
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/multi-ai-databricks-2026-models-and-how-choose
published_at: '2026-12-21'
---

## 概要

Databricksが2026年に追加した70超のモデルを振り返り、用途ごとに最適なモデルを使い分ける考え方を紹介する。Unity Gatewayで予算・アクセス・ログを共通化し、乗り換えを容易にする。

## 設計のポイント

- モデル呼び出しをゲートウェイに集約し、モデルを替えても予算・権限・ログが変わらないようにする。
- 計画はフロンティアモデル、定型ステップは安価で速いモデルに振り分ける。
- 新モデルは自社のプロンプトとデータで品質とタスク単価を測ってから切り替える。

## 使いどころ

- モデル更新の速さに追従したいAI基盤チーム。
- 用途別のモデル選定基準を作りたい開発組織。
