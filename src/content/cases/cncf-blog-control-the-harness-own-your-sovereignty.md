---
type: opinion
title: モデルよりハーネスを握る、エージェントAIの主権スコアカード
title_original: Control the harness, own your sovereignty
company: Infosys
industry: cross-industry
cloud:
- multi-cloud
- on-prem
patterns:
- ai-agent
- llm-gateway
- policy-as-code
- multi-model-routing
components:
- MCP
- A2A
- Kubernetes
outcome:
  type: risk-compliance
source_id: cncf-blog
source_name: CNCF Blog
source_url: https://www.cncf.io/blog/2026/11/27/control-the-harness-own-your-sovereignty/
published_at: '2026-11-27'
---

## 概要

AIの主権は処理の場所ではなく、システム全体を自らの条件で運用・監査・再現・撤退できるかで決まると論じる。モデルを包むハーネス（指示・記憶・ツール・ID・ポリシー）を制御し、データから運用まで6層のスコアカードで点検することを提案する。

## 設計のポイント

- モデルAPIはルーティングとフォールバックを最初から用意し、プロバイダ固有機能への依存を避ける。
- 元データを書き出して再埋め込み・再索引できるようにし、記憶とベクトルのロックインを防ぐ。
- MCPやA2Aは接続の可搬性に使い、認証認可やポリシー強制は別途ツール・エージェントごとに持つ。
- モデル・プロンプト・検索結果・ツール呼び出し・承認を後から追跡できる形で記録する。

## 使いどころ

- 規制地域でエージェント基盤を設計するアーキテクト。
- マネージドAI基盤の採用前に撤退可能性を評価したい組織。
