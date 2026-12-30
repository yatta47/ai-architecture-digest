---
type: announcement
title: レガシーDWH移行の評価と計画を自動化するGenie Migrateの一般提供
title_original: 'Confidently plan your migration to the Databricks Lakehouse: Genie Migrate assessment is now generally available'
company: Databricks
industry: cross-industry
cloud:
- multi-cloud
patterns:
- ai-agent
- parallel-execution
- human-in-the-loop
components:
- Genie Migrate
- Databricks Lakehouse
- Microsoft SQL Server
- Azure Synapse Analytics
- Teradata
- Oracle
- Snowflake
- Amazon Redshift
- Google BigQuery
outcome:
  type: speed
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/confidently-plan-your-migration-databricks-lakehouse-genie-migrate-assessment-now-generally
published_at: '2026-12-29'
---

## 概要

DatabricksはGenie Migrateの移行評価・計画機能を7種類のソース向けに一般提供した。レガシーコードの棚卸しと依存関係のリネージグラフ化を行い、依存順に並んだ編集可能な段階的移行計画を作る。計画の各フェーズはエージェントが並列に変換・移行・検証する。

## 設計のポイント

- 変換の前に全コードを解析して依存グラフと欠落テーブルを把握し、変換精度を落とす抜けを先に埋める。
- 依存関係と業務優先度から移行単位（フェーズ）を区切り、単位内はエージェントで並列実行する。
- 自動で判断できない挙動の違いはアクション項目として人に確認させる。
- 解決した修正をカスタムスキルとして保存し、後続フェーズで再利用する。

## 使いどころ

- 作成者が不在のレガシーDWHを抱え、何をどの順で移すか決められないデータエンジニアリング責任者。
- 業務領域ごとに段階的に移行して早く効果を出したい組織。
