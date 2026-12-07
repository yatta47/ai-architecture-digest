---
type: case
title: Verana HealthのDatabricks Genieによる臨床データ探索
title_original: How Verana Health accelerated clinical research and patient treatments with Databricks Genie
company: Verana Health
industry: healthcare
cloud: []
patterns:
- text-to-sql
- ai-agent
- guardrails
components:
- Databricks Genie Agents
- Unity Catalog
- Declarative Automation Bundles
outcome:
  type: speed
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/how-verana-health-accelerated-clinical-research-and-patient-treatments-databricks-genie
published_at: '2026-12-07'
---

## 概要

Verana HealthがGenie Agentsで自然言語による実世界データの探索を実現した事例。回答精度は97%、洞察までの時間は5営業日から最短1時間に短縮された。

## 設計のポイント

- Unity Catalogのガバナンス上でエージェントを動かす。
- 回答にSQLと引用を付けて検証可能にする。
- コードとしてデプロイし、開発期間を短縮する。

## 使いどころ

- データサイエンティストに頼る定型分析を減らしたい組織。
