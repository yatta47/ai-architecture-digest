---
type: guidance
title: Local ZoneでPIIを遮断してBedrockを使うイスタンブール・ブリッジ
title_original: 'The Istanbul Bridge Pattern: AWS Local Zones as a PII firewall for generative AI'
industry: financial-services
cloud:
- aws
patterns:
- defense-in-depth
- guardrails
components:
- AWS Local Zones
- Amazon Bedrock
- Amazon EC2
outcome:
  type: risk-compliance
source_id: aws-architecture-blog
source_name: AWS Architecture Blog
source_url: https://aws.amazon.com/blogs/architecture/the-istanbul-bridge-pattern-aws-local-zones-as-a-pii-firewall-for-generative-ai/
published_at: '2026-12-07'
---

## 概要

トルコのデータ越境規制に対応するため、イスタンブールのLocal ZoneでPIIを検出・トークン化し、無害化した内容だけをFrankfurtのBedrockへ送る参照アーキテクチャ。

## 設計のポイント

- PII処理をLocal Zone内で完結させる。
- 応答のトークンもLocal Zone内で元の値に戻す。
- CPUのみの固定構成でコストを見通す。

## 使いどころ

- データ所在制約がある銀行・保険・医療。
