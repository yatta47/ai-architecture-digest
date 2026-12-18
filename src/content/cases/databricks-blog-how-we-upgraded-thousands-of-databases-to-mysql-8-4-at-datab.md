---
type: case
title: コーディングエージェントで数千台のDBをMySQL 8.4へ移行
title_original: How we upgraded thousands of databases to MySQL 8.4 at Databricks
company: Databricks
industry: cross-industry
cloud:
- multi-cloud
- aws
- azure
- gcp
patterns:
- ai-agent
- human-in-the-loop
- ci-cd
components:
- Temporal
- MySQL
- Percona Toolkit
- coding agents
outcome:
  type: speed
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/how-we-upgraded-thousands-databases-mysql-84-databricks
published_at: '2026-12-17'
---

## 概要

Databricksは数千のDBインスタンスをMySQL 8.4へ更新し、互換性修正にコーディングエージェントを使った。過去には複数チームで数四半期かかった作業を、2人が数週間で終えた。

## 設計のポイント

- アップグレード文書と検証で見つけた問題をチェックリスト化し、エージェントの走査計画にする。
- エージェントの修正は既存テストで検証し、担当チームが最終レビューする。
- 長時間の多クラウド作業はTemporalの耐久ワークフローで再開可能にする。

## 使いどころ

- 多数のサービスにまたがるメジャーバージョン移行を進める基盤チーム。
- 依存チームとの調整がボトルネックになる大規模なコード改修。
