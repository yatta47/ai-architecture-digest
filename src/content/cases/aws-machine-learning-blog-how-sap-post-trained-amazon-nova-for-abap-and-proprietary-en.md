---
type: case
title: ABAPと社内コード向けにAmazon Novaを二段階で事後学習したSAPの実験
title_original: How SAP post-trained Amazon Nova for ABAP and proprietary enterprise code with Amazon Nova Forge
company: SAP
industry: cross-industry
cloud:
- aws
patterns:
- fine-tuning
- eval
components:
- Amazon Nova 2 Lite
- Amazon Nova Forge
outcome:
  type: quality
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/how-sap-post-trained-amazon-nova-for-abap-and-proprietary-enterprise-code-with-amazon-nova-forge/
published_at: '2026-12-22'
---

## 概要

SAPとAWSは、公開データの乏しいABAPと社内フレームワーク中心のコードに対し、Amazon Nova 2 Liteを継続事前学習と教師ありファインチューニングで事後学習した。コード類似度などは大きく向上したが、本番導入ではなく実験的な評価である。

## 設計のポイント

- 生コードでの継続事前学習でドメイン知識を入れ、指示データの教師あり学習で応答を整える二段階にする。
- 汎用ベンチマークはドメイン獲得を測れないため、回帰確認、類似度、LLM判定、コンパイル実行を安い順に重ねる。

## 使いどころ

- 独自言語や社内コードに対応するコーディング支援モデルを作りたい企業。
- ドメイン適応の効果を測る評価設計を検討する場合。
