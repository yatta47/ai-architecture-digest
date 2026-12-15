---
type: case
title: Genieで非技術者が統制されたデータに自然言語で問い合わせる4事例
title_original: 'Ask, don''t wait: four ways organizations are putting Databricks Genie to work'
company: SunnyData
industry: cross-industry
cloud: []
patterns:
- text-to-sql
- ai-agent
- guardrails
components:
- Databricks Genie
- Unity Catalog
outcome:
  type: cost
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/ask-dont-wait-four-ways-organizations-are-putting-databricks-genie-work
published_at: '2026-12-15'
---

## 概要

SunnyDataが30社超に導入したGenieの4事例。Unity Catalogの権限を前提に自然言語で問い合わせでき、銀行の小切手処理で93%のコスト削減などを示す。

## 設計のポイント

- 権限をUnity Catalogで先に強制し、その範囲でクエリを実行する。
- 入口を一本化して適切なGenieエージェントに案内する。

## 使いどころ

- データチームへの依頼待ちを減らしたい業務部門に効く。
