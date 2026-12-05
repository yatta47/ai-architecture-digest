---
type: guidance
title: Lakebaseのブランチ機能でAIエージェントを本番データの複製上で安全にデバッグ
title_original: How Partners Use Lakebase Postgres Branching on Azure Databricks
company: Databricks
industry: cross-industry
cloud:
- azure
patterns:
- ai-agent
- ci-cd
- llmops
components:
- Lakebase
- Azure Databricks
- GitHub Copilot
- Genie Code
- Unity Catalog
outcome:
  type: speed
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/how-partners-use-lakebase-postgres-branching-azure-databricks
published_at: '2026-12-04'
---

## 概要

Azure DatabricksのLakebase（Postgres）は、コピーオンライトで本番データベースのブランチを数秒で作れる。パートナー企業は本番への直接アクセスを求めずに、その上でAIエージェントの不具合を再現・修正し、Git経由で反映できる。

## 設計のポイント

- エージェントによる変更は、本番ではなく実データを持つコピーオンライトのブランチで検証する。
- 修正は既存のGit・コンプライアンスのワークフローで反映し、ブランチは削除する。
- 開発者やエージェントごとにブランチを分け、アイドル時はゼロスケールで費用を抑える。

## 使いどころ

- 顧客の本番データ特有の不具合を調査するSIやISV。
- 合成データでは再現できないエージェントの失敗を切り分ける場面。
