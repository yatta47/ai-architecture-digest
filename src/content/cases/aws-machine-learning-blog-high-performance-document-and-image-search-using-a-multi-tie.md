---
type: case
title: AgentCore+ElastiCacheで文書エージェントの処理を4層キャッシュ化
title_original: High-performance document and image search using a multi-tiered cache with Amazon Bedrock AgentCore and Amazon
  ElastiCache
industry: cross-industry
cloud:
- aws
patterns:
- ai-agent
- document-processing
- cost-optimization
components:
- Amazon Bedrock AgentCore
- Amazon ElastiCache
- Amazon S3
- Tesseract OCR
outcome:
  type: speed
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/high-performance-document-and-image-search-using-a-multi-tiered-cache-with-amazon-bedrock-agentcore-and-amazon-elasticache/
published_at: '2026-12-07'
---

## 概要

会話型の文書エージェントが毎ターン繰り返すダウンロード・テキスト抽出・画像化・Vision呼び出しを、文書ハッシュをキーにElastiCacheへ4層でキャッシュする構成を紹介する。社内テストでは追加質問の応答が3〜12秒から1ミリ秒未満に短縮された。

## 設計のポイント

- 文書内容のハッシュをキーにして、全文・要約・ページ画像・Vision結果を層ごとにキャッシュする。
- 安価な層から順に確認し、答えられる最初の層で打ち切る。
- 要約に画像インベントリを持たせ、質問に関係するページだけをVisionに送る。

## 使いどころ

- 同じ長文マニュアルに何度も質問する技術者の対話セッション。
- Vision呼び出しコストを抑えたい文書QAエージェントの運用。
