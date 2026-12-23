---
type: case
title: アラビア語の意図を解釈する美容EC向けハイブリッド商品検索
title_original: 'From keywords to intent: How Nice One built AI-powered Arabic product search on Amazon Bedrock'
company: Nice One
industry: retail
cloud:
- aws
patterns:
- rag
- full-text-search
- multi-model-routing
components:
- Amazon Bedrock
- Claude Haiku
- Amazon Titan Text Embeddings V2
- Cohere Rerank
- Amazon OpenSearch Service
- Amazon ElastiCache
- Amazon ECS
- Amazon CloudFront
outcome:
  type: revenue
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/from-keywords-to-intent-how-nice-one-built-ai-powered-arabic-product-search-on-amazon-bedrock/
published_at: '2026-12-22'
---

## 概要

サウジアラビアの美容ECであるNice Oneが、キーワード検索を意図理解型の検索に置き換えた。LLMでクエリを書き換え、ハイブリッド検索と再ランキングを行う構成で、エンゲージメントが10%向上し、1日100万件超の検索を処理している。

## 設計のポイント

- 小型LLMで方言や誤字を含むクエリを意図が明確な形に書き換えてから検索する。
- キーワードとベクトルのハイブリッド検索後に再ランキングし、在庫と評価も順位に反映する。
- ゴールデンデータと人手評価で品質基準を満たしたらモデルは固定し、商品データやキャッシュの改善に投資する。

## 使いどころ

- 口語や目的ベースの検索語が多い多言語ECサイト。
- ML基盤を持たない小規模チームが意味検索を短期間で導入したい場合。
