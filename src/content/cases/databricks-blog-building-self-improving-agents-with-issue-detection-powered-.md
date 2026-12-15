---
type: announcement
title: 本番トレースから障害を自動検出するMLflow Issue Detection
title_original: Building Self-Improving Agents with Issue Detection powered by MLflow
company: Databricks
industry: cross-industry
cloud: []
patterns:
- llmops
- eval
- root-cause-analysis
- ai-agent
components:
- MLflow
- Databricks
outcome:
  type: quality
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/building-self-improving-agents-issue-detection-powered-mlflow
published_at: '2026-12-15'
---

## 概要

本番のエージェントトレースを継続分析して、失敗のクラスタリング、根本原因の提示、修正案、回帰監視を行うIssue Detectionの紹介。自己改善ループの起点になる。

## 設計のポイント

- 事前評価で拾えない本番の失敗を、トレース分析で継続的に発見する。
- 関連する失敗をまとめて根本原因を提示し、修正対象は開発者が選ぶ。

## 使いどころ

- 数千件規模のトレースを手動でレビューできないエージェント運用に効く。
