---
type: announcement
title: 保険引受向けの業界コンテキストを持つ対話分析Genie
title_original: AI for insurance underwriting, built on your own data
company: Databricks
industry: financial-services
cloud: []
patterns:
- text-to-sql
- context-engineering
components:
- Genie
- Unity Catalog
- Unity Ontology
- Genie Code
- Databricks Marketplace
outcome:
  type: productivity
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/ai-insurance-underwriting-built-your-own-data
published_at: '2026-12-21'
---

## 概要

DatabricksのGenie for Financial Servicesに含まれるUnderwriting Intelligenceは、損害保険引受のオントロジーを自社データに対応付け、損害率や料率妥当性の質問に出所を示して答える。

## 設計のポイント

- 指標定義を統制されたメトリックビューに一元化し、回答は常に定義と元テーブルまで辿れるようにする。
- 公開前に専門家作成の例題を自社データで実行して回答を検証する。
- エージェントは読み取り専用にし、引受や料率の変更は人が判断する。

## 使いどころ

- 更新計画時に成長・価格・集積リスクを素早く把握したい引受責任者。
- 部門間で指標定義が食い違う保険会社のデータチーム。
