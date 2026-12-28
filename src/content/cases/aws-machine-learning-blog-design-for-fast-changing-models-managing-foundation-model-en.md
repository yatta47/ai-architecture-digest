---
type: guidance
title: 基盤モデルのEOLをインフラのバージョン管理と同じように扱うBedrockのモデルライフサイクル運用
title_original: 'Design for fast-changing models: Managing foundation model end-of-life on Amazon Bedrock'
industry: cross-industry
cloud:
- aws
patterns:
- llmops
components:
- Amazon Bedrock
- AWS Health
outcome:
  type: reliability
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/design-for-fast-changing-models-managing-foundation-model-end-of-life-on-amazon-bedrock/
published_at: '2026-12-28'
---

## 概要

Amazon Bedrockの基盤モデルはActive、Legacy、End-of-Lifeの3状態を持ち、EOL後のリクエストは失敗する。モデルを固定の依存ではなくライフサイクルを持つバージョン付きコンポーネントとして扱い、廃止通知の前から移行できる状態を設計段階で用意することを勧めている。

## 設計のポイント

- 代替モデルの評価と切り替えを、後付けの緊急対応ではなく日常的に行える操作として設計時に組み込む。
- 移行計画は6か月の猶予を前提にせず、モデルによっては通知期間が45日になる場合を想定する。
- ライフサイクル状態はリージョンごとに異なるため、リージョン×モデルのEOL日を一覧として管理する。
- Legacyのモデルは15日間使わないとアクセスを失う可能性があるため、たまにしか呼ばないフォールバック・DR用モデルに指定しない。

## 使いどころ

- 特定のモデルIDに固定したまま長期運用している本番AIワークロードを持つチーム。
- 多数のリージョンでBedrockを使い、モデル移行の見落としを防ぎたいプラットフォーム担当者。
- EKSやRDSのバージョン更新と同様の定例運用をモデルにも適用したい組織。
