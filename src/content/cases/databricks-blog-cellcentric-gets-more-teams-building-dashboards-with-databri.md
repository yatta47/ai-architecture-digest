---
type: case
title: TableauからDatabricks AI/BIへ移行しセルフサービス分析を拡大
title_original: cellcentric gets more teams building dashboards with Databricks AI/BI
company: cellcentric
industry: manufacturing
cloud: []
patterns:
- text-to-sql
- ai-agent
components:
- Databricks AI/BI
- Genie
- Genie Code
- Unity Catalog
- Databricks Apps
- Tableau
outcome:
  type: productivity
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/cellcentric-gets-more-teams-building-dashboards-databricks-aibi
published_at: '2026-12-01'
---

## 概要

燃料電池システムのcellcentricは、Genie CodeでTableauダッシュボードをDatabricks AI/BIへ移行し、手作業の再構築と比べて作業を90%以上削減した。業務部門が自らダッシュボードを作る利用も広がっている。

## 設計のポイント

- 移行はAIツールで自動化し、データチームの時間を利用者の支援に振り向ける。
- ガバナンス済みのデータプロダクトから下書きをアシスタントに作らせ、利用者が調整して公開する。
- 閲覧者ごとの権限（行フィルタ・列マスク）で参照できるデータを制御する。

## 使いどころ

- BIツールの移行コストを抑えたいデータチーム。
- 現場部門のセルフサービス分析を広げたい製造業などの組織。
