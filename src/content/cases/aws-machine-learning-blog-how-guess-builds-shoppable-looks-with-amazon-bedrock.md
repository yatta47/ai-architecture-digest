---
type: case
title: 意図解析・検索・コーディネート選定を分離したGUESSのバーチャルスタイリスト
title_original: How GUESS builds shoppable looks with Amazon Bedrock
company: GUESS
industry: retail
cloud:
- aws
patterns:
- rag
- generative-recommendation
- context-engineering
components:
- Amazon Bedrock
- Amazon OpenSearch Serverless
- Amazon Titan Text Embeddings V2
- Amazon Titan Multimodal Embeddings
- AWS Lambda
- Amazon API Gateway
- Amazon DynamoDB
- Amazon S3
- Amazon CloudFront
outcome:
  type: revenue
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/how-guess-builds-shoppable-looks-with-amazon-bedrock/
published_at: '2026-12-10'
---

## 概要

GUESSは、買い物客の自然文の要望から実在カタログの商品を組み合わせたコーディネートを提案するアシスタントをAmazon Bedrockで構築した。モデルが検索計画を作り、アプリケーションコードが商品を取得し、別のモデル呼び出しが候補から組み合わせを選ぶ固定フローを採る。

## 設計のポイント

- 意図解析と選定を別々のモデル呼び出しに分け、段階ごとに評価やモデル変更ができるようにする。
- 意図解析の出力を検査可能なJSON検索計画とし、モデルに検索ツールの呼び出し回数を決めさせない。
- 選定された商品はアプリケーションコードで検証してから表示する。
- テキストと画像の埋め込みは別フィールドに持ち、異なるモデルのベクトル同士は比較しない。

## 使いどころ

- 曖昧な要望から複数カテゴリの商品をまとめて提案したい小売・EC事業者。
- 再現性と段階別の評価を重視する検索・推薦システムの設計者。
