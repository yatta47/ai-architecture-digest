---
type: case
title: 本番トレースで小型モデルを微調整しフィルタ生成を低コスト化
title_original: Traces are the new oil. Here's how we refined ours into a model that matches Sonnet at 1/30th the cost.
company: Arize
industry: cross-industry
cloud: []
patterns:
- fine-tuning
- reinforcement-learning
- eval
- cost-optimization
components:
- Arize AX
- Arize Phoenix
- Qwen3.5-9B
- Claude Sonnet 5
- Baseten
outcome:
  type: cost
source_id: arize-blog
source_name: Arize Blog
source_url: https://arize.com/blog/post-training-on-your-own-traces/
published_at: '2026-12-02'
---

## 概要

ArizeはAIエージェントAlyxの30日分の本番トレースから学習データを作り、小型オープンモデルをLoRAとGRPOで微調整した。トレースフィルタ生成で、フロンティアモデルに近い正答率を大幅に低いコストと遅延で達成した。

## 設計のポイント

- 反復的で範囲の狭いステップを切り出し、フロンティアモデルから自社トレースで学習した小型モデルへ置き換える。
- ホールドアウトはターン単位ではなくセッション単位で分割し、会話のリークを防ぐ。
- 本番の評価器を採点に使い、人手ラベルとの一致率を確認してから学習の報酬や比較に利用する。
- 学習ターゲットは最終ツール呼び出しに絞り、検証は推論時にサーバー側で行う。

## 使いどころ

- LLMエージェントの定型ステップの推論コストと遅延を下げたいチーム。
- モデル提供者の価格変更や廃止への依存を減らしたい組織。
