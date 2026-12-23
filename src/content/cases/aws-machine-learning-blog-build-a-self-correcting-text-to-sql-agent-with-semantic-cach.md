---
type: guidance
title: 二段階セマンティックキャッシュと自己修正を備えたText-to-SQLエージェント
title_original: Build a self-correcting Text-to-SQL agent with semantic caching on Amazon Bedrock
company: AWS
industry: cross-industry
cloud:
- aws
patterns:
- text-to-sql
- ai-agent
- cost-optimization
components:
- Amazon Bedrock
- Amazon Bedrock AgentCore
- Strands Agents SDK
- Amazon MemoryDB
- Claude Haiku
- Amazon Titan Embeddings V2
- AWS CloudFormation
outcome:
  type: speed
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/build-a-self-correcting-text-to-sql-agent-with-semantic-caching-on-amazon-bedrock/
published_at: '2026-12-22'
---

## 概要

失敗したSQLを分類して再生成する自己修正と、二段階のセマンティックキャッシュを備えたText-to-SQLエージェントの参照実装。完全に近い繰り返しの質問は、約14秒かかる処理が約170msになる。

## 設計のポイント

- エラーを構文・スキーマ不一致などに分類し、修正のヒントを渡して最大3回まで書き直させる。
- 緩い類似度で候補を拾い、小型モデルに同じSQLで答えられるかを判定させる二段階にする。
- 常時稼働のキャッシュは固定費がかかるため、問い合わせ量の損益分岐を見て導入する。

## 使いどころ

- 似た分析質問が繰り返される社内データ照会の担当チーム。
- 類似度のしきい値だけのキャッシュで誤回答が心配な場合。
