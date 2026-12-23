---
type: announcement
title: チャットでTableau/Power BIのダッシュボードを移行するAWS QuickのBI移行機能
title_original: Centralize your dashboards in AWS Quick with agentic BI migration
company: AWS
industry: cross-industry
cloud:
- aws
patterns:
- ai-agent
- human-in-the-loop
components:
- AWS Quick
- Amazon Quick Sight
- Tableau
- Power BI
outcome:
  type: productivity
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/centralize-your-dashboards-in-aws-quick-with-agentic-bi-migration/
published_at: '2026-12-23'
---

## 概要

AWS Quickに、TableauやPower BIのダッシュボード定義を読み取りQuick Sightの分析として再構築する組み込みスキルが追加された。エージェントが移行計画を提示し、承認後に構築と自己検証を行い、移行できた項目・近似した項目・できなかった項目を報告する。

## 設計のポイント

- 構築前にデータセットの項目と型を照合し、移行計画を人が承認してから実行する。
- 構築後に計画と突き合わせて不一致を自動修正し、移行済み・近似・未移行を理由つきで報告する。
- 移行対象はダッシュボード設計に限定し、データは事前に用意したデータセットを使う。

## 使いどころ

- BIツール統合で大量のダッシュボードを作り直す必要があるBIチーム。
- 本格移行の前に代表的な10〜15件で工数を見積もりたい場合。
