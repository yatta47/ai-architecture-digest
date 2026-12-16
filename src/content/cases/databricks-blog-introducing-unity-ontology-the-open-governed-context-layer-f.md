---
type: announcement
title: データと同じカタログで統制する企業向けコンテキスト層 Unity Ontology
title_original: 'Introducing Unity Ontology: the open, governed context layer for enterprise AI'
company: Databricks
industry: cross-industry
cloud: []
patterns:
- context-engineering
- rag
- ai-agent
- text-to-sql
components:
- Unity Ontology
- Unity Catalog
- Ontology Manager
- Genie
- Model Context Protocol
outcome:
  type: quality
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/introducing-unity-ontology-open-governed-context-layer-enterprise-ai
published_at: '2026-12-16'
---

## 概要

DatabricksはGenie OntologyをUnity Catalogに組み込んだUnity Ontologyとして発表し、OSS化と標準形式対応を打ち出した。MCP互換のエージェントが統制されたビジネス文脈を取得し、学んだ内容を還元できる。

## 設計のポイント

- ビジネス定義を各エージェントに分散させず、データと同じカタログと権限で一元管理する。
- 利用履歴から自動学習した知識と人が管理する定義を併存させ、権威度の順位付けで管理定義を優先する。
- MCPとAPI、OWL/RDFなどの標準形式でエージェントや基盤に依存しない形にする。

## 使いどころ

- 複数のAIエージェントで用語定義がばらつき回答が食い違う企業。
- 文脈情報の権限管理と移植性を確保したいデータ基盤担当。
