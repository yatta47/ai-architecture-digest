---
type: opinion
title: 全社横断のオントロジーでエージェントに共通の文脈を持たせる
title_original: Context is an enterprise-wide project, not a departmental one
company: Databricks
industry: cross-industry
cloud: []
patterns:
- context-engineering
- guardrails
components:
- Genie
- Unity Catalog
outcome:
  type: quality
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/context-enterprise-wide-project-not-departmental-one
published_at: '2026-12-17'
---

## 概要

DatabricksのKixmoeller氏へのインタビューで、部門やプロジェクトごとに作る文脈はすぐ古くなると指摘している。全社共通のオントロジーをデータと同じく統制し、ガードレールと併せて整えることを勧めている。

## 設計のポイント

- 意味定義はプロジェクト単位ではなく全社共通の層に置く。
- オントロジーもデータと同じ統制の対象にし、人手の整備に加えて自動で学習させる。
- 深い文脈とガードレールを対で設計する。

## 使いどころ

- 自律型エージェント導入前の準備を考えるCIO/CDO。
- 部門ごとのエージェントで指標の定義がばらついている組織。
