---
type: case
title: AI再利用資産をセキュリティ審査状況付きで意図検索できる「Reuse Layer」
title_original: 'Reuse layer: What compounds when AI engineers leave the room'
company: AWS
industry: cross-industry
cloud:
- aws
patterns:
- rag
- context-engineering
- ai-agent
- policy-as-code
components:
- Amazon Bedrock
- Amazon Bedrock Knowledge Bases
- Amazon OpenSearch Service
- Amazon DynamoDB
- Amazon S3
- AWS Step Functions
- AWS Lambda
- Amazon EventBridge
- Amazon SQS
- Amazon Comprehend
- MCP
outcome:
  type: productivity
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/reuse-layer-what-compounds-when-ai-engineers-leave-the-room/
published_at: '2026-12-29'
---

## 概要

顧客先に入るAIエンジニアの知見が離任とともに失われる問題に対し、再利用資産を統合カタログ化し、セキュリティ審査状況や利用実績を付与して人とAIエージェントの双方が意図で検索できるようにした事例。収集・知能化・探索推薦・利用の4層で構成し、利用結果をカタログへ戻す。

## 設計のポイント

- 資産は作られた場所のまま取り込み、審査状況・要約・利用履歴という信頼メタデータを付与して発見可能にする。
- 認可はモデルに任せず、API層で強制する。
- BM25とANNのハイブリッド検索にフィルタを組み合わせ、鮮度やセキュリティも加味してランク付けする。
- 要約や採点はSQSとLambdaで非同期化し、書き込みをモデル呼び出しで止めない。

## 使いどころ

- 複数案件で同じ基盤部品を作り直している受託・FDE型の組織。
- コーディングエージェントに審査済みの部品を使わせたいプラットフォームチーム。
