---
type: case
title: HPEがAWS Quickのセマンティック層で実現したマルチクラウドFinOpsのセルフサービス化
title_original: How Hewlett Packard Enterprise (HPE) built multicloud financial management with AWS Quick
company: Hewlett Packard Enterprise
industry: cross-industry
cloud:
- aws
- multi-cloud
patterns:
- text-to-sql
- multi-tenant-analytics
- data-federation
- ai-agent
components:
- AWS Quick
- Amazon Redshift
- Amazon Athena
- Amazon S3
- SPICE
- AWS Data Exports
outcome:
  type: productivity
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/how-hewlett-packard-enterprise-hpe-built-multicloud-financial-management-with-aws-quick/
published_at: '2026-12-23'
---

## 概要

HPEは複数クラウドの請求データをRedshiftに集約し、AWS QuickのTopicによるセマンティック層で自然言語からコストを質問できる基盤を構築した。1,500超のアカウントを対象に、FinOpsチームへのチケット起票なしで多くの質問にその場で回答できるようになった。

## 設計のポイント

- クラウドごとに異なる請求スキーマの項目を共通名へ正規化してから自然言語インターフェースに載せる。
- 事業部単位のマテリアライズドビューで性能分離とアクセス制御を兼ね、ETL中も旧版を参照させて停止を抑える。
- 通常の分析はRedshiftのビュー、明細調査はAthenaの生CURビューという二段構えにする。

## 使いどころ

- マルチクラウドのコストを経営層やエンジニアが自分で調べられるようにしたいFinOpsチーム。
- 事業部間のアクセス境界を保ったまま自然言語分析を提供したい組織。
