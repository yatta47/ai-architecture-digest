---
type: guidance
title: ドキュメントパース用VLMの学習手順：事前学習、SFT、RLと報酬設計
title_original: 'How VLMs Learn to Parse: SFT, RL, and Reward Design'
company: LlamaIndex
industry: cross-industry
cloud: []
patterns:
- document-processing
- fine-tuning
- reinforcement-learning
components:
- OCRia-1
- Nougat
outcome:
  type: quality
source_id: llamaindex-blog
source_name: LlamaIndex Blog
source_url: https://www.llamaindex.ai/blog/training-how-vlms-learn-to-parse
published_at: '2026-12-20'
---

## 概要

ドキュメントパース用のVLMが、事前学習、教師ありファインチューニング（SFT）、強化学習（RL）の順にどう育つかを、1枚の表ページを例に解説する。アーキテクチャの差は小さくなっており、学習方法、とくに何を報酬にするかが性能を分けると述べている。

## 設計のポイント

- パースではSFTが出力構造（HTML表、結合セルなど）を教える役割を担い、OCRia-1ではSFTに約10万ページ、RLに約1.1万ページを使った。
- SFTには、教師強制による露出バイアスで出力が繰り返しループしたり、重要なトークンと些末なトークンが同じ重みで扱われたりする弱点がある。
- RLでは、モデルが抜け穴を突くところを見つけて報酬設計で塞ぐことが難所になる。

## 使いどころ

- 自社のドキュメント解析モデルをfine-tuneしようとしているチーム。
- パーサーの出力崩れ（セルの欠落や繰り返し）の原因を整理したい人。
