---
type: guidance
title: AIの利用・コスト・挙動データに基づくAIガバナンス
title_original: A data-driven approach to AI governance
company: Databricks
industry: cross-industry
cloud:
- multi-cloud
patterns:
- llm-gateway
- cost-optimization
- multi-model-routing
- guardrails
components:
- Unity Gateway
- Unity Catalog
- Genie
- Omnigent
outcome:
  type: cost
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/data-driven-approach-ai-governance
published_at: '2026-12-03'
---

## 概要

Databricksが社内経験をもとに、AIゲートウェイで利用量・コスト・トレースを集約し、予算、モデル選択、エージェント設定、セキュリティ方針を決める手法を紹介。トレース分析でMCPサーバーの不具合を見つけて無駄を削減した例も示す。

## 設計のポイント

- モデル・エージェント・MCPへのアクセスをゲートウェイに集約し、リクエストやツール呼び出しを統一トレース表に残す。
- トークン単価ではなく成功タスクあたりコストで、モデル・ハーネス・推論設定を自社の実PRベンチマークで評価する。
- タスクやサブエージェント単位の予算上限を設け、到達したら停止して人に判断を仰ぐ。

## 使いどころ

- コーディングエージェントのコスト急増に対処したいプラットフォームチームや管理者。
- エージェントのアクセス範囲や不審な挙動を把握したいセキュリティ担当。
