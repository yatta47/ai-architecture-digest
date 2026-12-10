---
type: announcement
title: 業界オントロジーを自社データに対応付ける金融向けGenie Context Engine
title_original: Introducing Genie for Financial Services
company: Databricks
industry: financial-services
cloud:
- multi-cloud
patterns:
- ai-agent
- context-engineering
- text-to-sql
- human-in-the-loop
components:
- Genie
- Genie Ontology
- Unity Catalog
- Databricks Marketplace
outcome:
  type: quality
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/genie-for-financial-services
published_at: '2026-12-10'
---

## 概要

Databricksは、与信リスク・財務・AML・保険引受・投資調査の5領域向けに、事前構築エージェントと参照オントロジーを組み合わせたGenie Context Engineを発表した。指標定義を自社のガバナンス下のデータに対応付け、回答をソースデータまで追跡できる。

## 設計のポイント

- 業界標準の指標定義を自社テーブルへ自動で対応付け、確信を持てないものは専門家の承認に回す。
- 指標をカタログ上のメトリクスビューにして、どの数値も同じ方法で計算されるようにする。
- 期待回答付きのベンチマーク質問を同梱し、本番投入前にエージェントを検証する。

## 使いどころ

- 監査や規制当局に根拠を説明できる回答が必要な銀行・保険会社。
- 業務ドメインのセマンティック層を短期間で立ち上げたいデータチーム。
