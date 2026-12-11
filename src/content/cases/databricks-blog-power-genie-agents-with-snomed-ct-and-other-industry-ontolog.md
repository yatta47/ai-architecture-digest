---
type: case
title: SNOMED CTオントロジーでGenie Agentの患者コホート抽出精度を向上
title_original: Power Genie Agents with SNOMED CT and other industry ontologies
company: Databricks
industry: healthcare
cloud: []
patterns:
- text-to-sql
- context-engineering
- eval
components:
- Genie Agents
- Unity Catalog
- SNOMED CT
- OHDSI Phenotype Library
outcome:
  type: quality
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/power-genie-agents-snomed-ct-and-other-industry-ontologies
published_at: '2026-12-10'
---

## 概要

SNOMED CTをUnity Catalogにテーブルとして読み込むだけでGenie Agentに業界オントロジーを与えられる。OHDSIの100のコホート定義と1万人の合成患者で、正答率は63%から86%に向上した。

## 設計のポイント

- 概念の上下関係をテーブル化して与え、サブタイプを含む定義の推測を排除する。
- カスタムツール不要で、既存のテキストtoSQL構成にオントロジー表を足す。
- 複数コホート定義×3回の試行で効果を定量評価する。

## 使いどころ

- 医療・製薬・医療機器で患者コホートを自然言語で作る分析。
- 専門用語の階層が結果を左右する業種データ。
- 他の業界オントロジーを使った精度改善。
