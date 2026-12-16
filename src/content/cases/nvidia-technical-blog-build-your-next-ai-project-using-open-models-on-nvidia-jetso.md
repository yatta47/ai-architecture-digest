---
type: guidance
title: Jetson上でオープンモデルを組み合わせるエッジAIの4つの作例
title_original: Build Your Next AI Project Using Open Models on NVIDIA Jetson
company: NVIDIA
industry: cross-industry
cloud:
- on-prem
patterns:
- inference-optimization
- multi-model-routing
- video-intelligence
- voice-agent
components:
- NVIDIA Jetson
- NVIDIA Cosmos 3
- TensorRT Edge-LLM
- NVIDIA Isaac GR00T
- Nemotron 3.5
- Liquid AI d1
outcome:
  type: speed
source_id: nvidia-technical-blog
source_name: NVIDIA Technical Blog
source_url: https://developer.nvidia.com/blog/build-your-next-ai-project-using-open-models-on-nvidia-jetson/
published_at: '2026-12-16'
---

## 概要

NVIDIA Jetson上で、カメラ映像の説明、ロボットの言語操作、会話ロボット、交通映像監視の4つをオープンモデルで構築する作例を紹介する。LLM・VLM・VLA・判断モデルを役割ごとに組み合わせる。

## 設計のポイント

- 軽量な判断モデルで映像を選別し、必要な場面だけ重いVLMを呼ぶ2段構成で計算資源を節約する。
- 用途（描写・対話・動作予測・有界な判定）ごとにモデル系統を分け、精度・メモリ・応答時間で組み合わせを決める。
- ロボット操作は出力を実行と結果確認につなぎ、ポリシーは対象ロボットに適応させる。

## 使いどころ

- クラウドに頼らずエッジで映像理解や音声対話を動かしたい開発者。
- ロボティクスや現場監視のPoCの出発点を探すチーム。
