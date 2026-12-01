---
type: announcement
title: 外部ベンダーの専門知識をSkillとして配布・統制するDatabricks Marketplace
title_original: Make your agents experts with Databricks Marketplace skills
company: Databricks
industry: cross-industry
cloud:
- multi-cloud
patterns:
- ai-agent
- context-engineering
components:
- Databricks Marketplace
- Unity Gateway Skills
- Unity Catalog
- Genie
- Genie Code
- Unity Gateway CLI
- NVIDIA NeMo AutoModel
- MCP
outcome:
  type: productivity
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/make-your-agents-experts-databricks-marketplace-skills
published_at: '2026-12-01'
---

## 概要

Databricks Marketplaceで、データやツールの提供元がAgent Skills仕様のSkillを公開できるようになった（ベータ）。利用者は自分のUnity Catalogに導入し、権限と監査ログの下でGenieや各種コーディングエージェントから使える。

## 設計のポイント

- Skillは必要なタスクの時だけ読み込ませ、コンテキストを膨らませずに多数の専門知識を持たせる。
- Skillをカタログのsecurableとして扱い、テーブルと同じ権限・タグ・監査で統制する。
- データ提供者はテーブルの結合方法などをSkillとして同梱し、利用側エージェントの正しいクエリ生成を助ける。

## 使いどころ

- 外部データ商品を買った直後からエージェントに正しく扱わせたい分析チーム。
- 社内外のSkillを統制付きで配布したいプラットフォーム担当。
