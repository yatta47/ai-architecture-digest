---
type: case
title: npmマルウェア検出をレイクハウスのコーパス検索とエージェント運用へ移行したMalware Aquarium
title_original: 'SQL: the supply chain scanner gets a sequel'
company: Databricks
industry: cross-industry
cloud:
- aws
patterns:
- ai-agent
- multi-agent-orchestration
components:
- Unity Catalog
- Delta Lake
- Amazon S3
- Amazon Bedrock
- GuardDog
- YARA
outcome:
  type: risk-compliance
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/sql-supply-chain-scanner-gets-sequel
published_at: '2026-12-08'
---

## 概要

npmのマルウェア調査を、段階ごとに絞り込む線形パイプライン(malware-zoo)から、全データを保持するレイクハウスのコーパス(Malware Aquarium)へ作り直した事例。新しい手がかりを後から全件にSQLで当てられ、研究自体を担うエージェントの役割をスケジュール実行する。

## 設計のポイント

- 収集は絞り込まず常に全件を保存し、検知シグナルが収集を妨げないようにする
- データをパイプライン段階ではなくドメイン別のDeltaテーブルに置き、結合で相関分析する
- 後から得た仮説をコーパス全体に遡及して検索する
- 調査を担うエージェントの役割を定期実行し、成果を台帳に残す

## 使いどころ

- 新しいキャンペーンが見つかった後に過去データを遡って調べたいセキュリティ調査
- サプライチェーン攻撃の運用者を複数ソースにまたがって突き合わせたい場面
