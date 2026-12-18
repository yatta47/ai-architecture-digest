---
type: announcement
title: 運用会社の自社データで投資リサーチに答えるGenieの業界向け機能
title_original: AI for investment research built on your own data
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
outcome:
  type: productivity
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/ai-investment-research-built-your-own-data
published_at: '2026-12-17'
---

## 概要

資産運用会社向けのInvestment Research Intelligenceは、作成済みのリサーチ用オントロジーを自社の保有・予想・格付けデータに対応付けてGenieから質問できるようにする。回答は出典まで追跡でき、本番前に自社データで検証する。

## 設計のポイント

- 業界共通の定義と指標を雛形にし、自社テーブルへ対応付ける。
- 指標はカタログで一元管理し、回答から出典テーブルと定義まで辿れるようにする。

## 使いどころ

- アナリストの予想精度やカバレッジの鮮度を確認したいリサーチ責任者。
- パフォーマンス要因の事後分析に数日かかっている運用チーム。
