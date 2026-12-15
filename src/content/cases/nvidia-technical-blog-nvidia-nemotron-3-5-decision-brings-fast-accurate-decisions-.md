---
type: announcement
title: エージェントの判断を高速化する選択肢確率モデル Nemotron 3.5 Decision
title_original: NVIDIA Nemotron 3.5 Decision Brings Fast, Accurate Decisions to AI Agents
company: NVIDIA
industry: cross-industry
cloud: []
patterns:
- decision-execution
- multi-model-routing
- guardrails
- inference-optimization
components:
- NVIDIA Nemotron 3.5 Decision
- Hugging Face
outcome:
  type: speed
source_id: nvidia-technical-blog
source_name: NVIDIA Technical Blog
source_url: https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/
published_at: '2026-12-15'
---

## 概要

状態・質問・選択肢を与えると文章を生成せず各選択肢の確率を返す8Bのオープンな判断特化モデル。ツール選択や安全確認などエージェント内の小さな判断を高速・低コストにし、低信頼な判断は大型モデルや人に回せる。

## 設計のポイント

- 判断を文章生成から切り離し、選択肢ごとの確率で返す。
- 確率を閾値にして低信頼の判断を大型モデルや人へエスカレーションする。
- 実行前の安全確認を軽量モデルで担わせる。

## 使いどころ

- ルーティング・ガードレール・関連性判定などエージェント内の高頻度判断に効く。
