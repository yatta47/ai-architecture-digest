---
type: guidance
title: エージェント主導でファインチューニング用データを合成・検証するSageMaker AI optimizer
title_original: Accelerate data preparation with the Amazon SageMaker AI optimizer
industry: cross-industry
cloud:
- aws
patterns:
- fine-tuning
- ai-agent
- eval
- human-in-the-loop
components:
- Amazon SageMaker AI
- SageMaker AI optimizer
- Amazon SageMaker Studio
- Claude Haiku 5.5
- Qwen
outcome:
  type: speed
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/accelerate-data-preparation-with-the-amazon-sagemaker-ai-optimizer/
published_at: '2026-12-10'
---

## 概要

SageMaker AI optimizerは、対話で与えたユースケースから評価基準を作り、データ準備から評価・モデルカスタマイズ・デプロイ・監視までを1つのワークフローにつなぐエージェント機能。記事は自転車部品の出品情報から16属性を抽出する例で、ラベル付きデータが無い状態から合成データを作り小型モデルを学習させる流れを解説する。

## 設計のポイント

- 教師データが無い場合はサブカテゴリや単位系などを均等にカバーする合成データを生成し、各ラベルに信頼度を付けて低信頼レコードを除外できるようにする。
- 学習・検証用とは別シードで凍結したゴールドセットを生成し、最終評価まで使わない。
- 費用が発生する手順やデータを変更する手順の前に、内容とコストを提示して人の承認を待つ。

## 使いどころ

- フロンティアモデルでは全件処理が高コストな抽出タスクを小型モデルに置き換えたいチーム。
- ラベル付きデータが無いドメインでファインチューニングを始めたいMLエンジニア。
