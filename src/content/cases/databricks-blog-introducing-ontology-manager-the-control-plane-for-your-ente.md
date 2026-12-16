---
type: announcement
title: エージェントが使う業務知識を可視化・改善するOntology Manager（GA）
title_original: 'Introducing Ontology Manager: the control plane for your enterprise ontology'
company: Databricks
industry: cross-industry
cloud: []
patterns:
- context-engineering
- llmops
- human-in-the-loop
components:
- Ontology Manager
- Unity Ontology
- Unity Catalog
- Genie Code
- Power BI
outcome:
  type: quality
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/introducing-ontology-manager-control-plane-your-enterprise-ontology
published_at: '2026-12-16'
---

## 概要

Ontology ManagerがGAになり、Unity Ontologyの知識をドメイン別に探索し、利用状況の指標と推奨を基に改善できる。ドメインごとに専門家へ管理を委譲できる。

## 設計のポイント

- 学習知識に出典アセットを紐付け、元アセットの権限を継承させる。
- 検索された回数と回答で引用された回数を比べて、文脈の不足を検出する。
- 中央チームに集約せず、ドメイン単位で専門家に保守を委譲する。

## 使いどころ

- 分析エージェントの回答精度を継続的に上げたいデータチーム。
- 部門ごとに異なる指標定義を管理したい組織。
