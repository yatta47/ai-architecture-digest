---
type: case
title: Salesforce SFR Auto R&D：自律エージェントでコード最適化と学習手法探索を並列実行
title_original: 'Autonomous AI agents unlock hidden performance gains: 3x serving throughput, 39% less training memory'
company: Salesforce
industry: cross-industry
cloud: []
patterns:
- ai-agent
- parallel-execution
- reinforcement-learning
- eval
components:
- SFR Auto R&D
outcome:
  type: speed
source_id: salesforce-engineering-blog
source_name: Salesforce Engineering Blog
source_url: https://engineering.salesforce.com/autonomous-ai-agents-unlock-hidden-performance-gains-3x-serving-throughput-39-less-training-memory/
published_at: '2026-12-10'
---

## 概要

Salesforce ResearchのSFR Auto R&Dは、目的と予算を与えた自律エージェントが成熟したソフトウェアの最適化や学習手法の探索を並列に実験する。最大17倍の高速化、メモリ39%削減、モデル性能最大25%向上を達成し、報酬ハッキングの検証にも取り組む。

## 設計のポイント

- 他分野の発想を取り込み、類似案ばかりになる「アイデアの盆地」を避ける。
- 多数の仮説を並列に実験し、計算予算の範囲で回す。
- 指標を悪用する報酬ハッキングを検証して、真の改善かを確認する。
- 人間の監督を残したまま探索を自動化する。

## 使いどころ

- 成熟したコードの性能最適化を自動化したい研究・開発組織。
- 学習手法の探索を並列化したいMLチーム。
- 自律エージェントの成果検証設計の参考。
