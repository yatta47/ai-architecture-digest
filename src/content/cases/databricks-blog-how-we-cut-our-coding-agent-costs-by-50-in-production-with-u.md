---
type: case
title: Databricks社内で検証したコーディングエージェント向けモデルルーター
title_original: How we cut our coding agent costs by 50% in production with Unity Gateway Smart Router
company: Databricks
industry: cross-industry
cloud: []
patterns:
- multi-model-routing
- cost-optimization
- llm-gateway
- eval
components:
- Unity Gateway Smart Router
- Claude Code
- Codex
outcome:
  type: cost
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/how-we-cut-our-coding-agent-costs-50-production-unity-gateway-smart-router
published_at: '2026-12-09'
---

## 概要

Databricksが、コーディングエージェントのプロンプトを品質を保ちつつ安価なモデルに振り分けるSmart Routerを紹介。社内の実作業セッションをベンチマーク化し、新モデルごとにエージェントがルーティング戦略を探索し直す改善ループを持つ。約800人の社内ランダム化比較で最大約半分のコスト削減を報告している。

## 設計のポイント

- 公開ベンチマークではなく実際のエンジニア作業セッションをリプレイ可能なタスクにして調整する
- 新モデルが出るたびにエージェントによる探索ループでルーティングの「レシピ」を更新する
- Claude CodeやCodexなど既存ハーネスにそのまま載る、マルチモデル前提のゲートウェイ設計にする
- クロスオーバー試験で品質・生産性への影響を測ってから展開する

## 使いどころ

- フロンティアモデル固定でAI費用が膨らんでいるエンジニアリング組織
- 複数プロバイダーのモデルを承認制で使い分けたい企業
