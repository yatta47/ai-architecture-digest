---
type: guidance
title: Genie Codeで融資デフォルト予測モデルを実験から本番MLOpsまで構築する
title_original: Build end-to-end ML workflows with Genie Code
company: Databricks
industry: financial-services
cloud: []
patterns:
- llmops
- ai-agent
- human-in-the-loop
components:
- Genie Code
- Unity Catalog
- MLflow
- Feature Store
- Model Serving
- Genie Ontology
outcome:
  type: productivity
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/build-end-end-ml-workflows-genie-code
published_at: '2026-12-03'
---

## 概要

AIコーディング支援のGenie Codeを使い、融資データからモデルを作り、デプロイ、定期再学習、監視まで段階的に構築する手順を紹介する。ラベル設計や情報リークする特徴量の除外も支援する。

## 設計のポイント

- 開発前に既存の特徴量、パイプライン、登録モデルを調べて再利用を検討する。
- 予測時点で入手できない特徴量や結果未確定のラベルを除外し、リークを防ぐ。
- crawl・walk・runの段階を踏み、生成コードと判断は人がレビューする。

## 使いどころ

- MLモデルを本番運用まで持っていきたいデータサイエンティスト。
- Databricks上でMLOpsの型を整えたいチーム。
