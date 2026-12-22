---
type: case
title: AIでルールを一度だけ発見し決定的SQLで実行する帳票突合パターン
title_original: Encoding AI-discovered document linkage rules with Amazon Bedrock and Amazon Redshift
company: AWS
industry: cross-industry
cloud:
- aws
patterns:
- document-processing
- reasoning-computation-separation
- human-in-the-loop
- cost-optimization
components:
- Amazon Bedrock
- Amazon Textract
- Amazon Redshift
- Amazon MWAA
- Claude
outcome:
  type: risk-compliance
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/encoding-ai-discovered-document-linkage-rules-with-amazon-bedrock-and-amazon-redshift/
published_at: '2026-12-21'
---

## 概要

監査用の証憑一式を組み立てるため、サンプルから文書間の紐付けルールをLLMで一度だけ発見し、専門家の承認後にRedshiftのSQLとして定期実行する。フィールド抽出はTextractとClaudeで行い、紐付けの判断にはモデルを呼ばない。

## 設計のポイント

- 繰り返し使う判断はLLMにルールとして一度発見させ、実行は版管理された決定的コードにして費用・再現性・監査性を確保する。
- 分類→OCR→型ごとのプロンプトで抽出、の順に分けて各ステップの責務を絞る。
- 日付・通貨・参照番号の表記揺れはモデルでなく後処理コードで正規化する。

## 使いどころ

- 税務・監査で取引ごとの証憑を揃える経理・コンプライアンス部門。
- 判断理由の説明責任がある大量文書の突合業務。
