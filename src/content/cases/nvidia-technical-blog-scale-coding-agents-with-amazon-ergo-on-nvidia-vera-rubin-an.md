---
type: announcement
title: Amazon ErgoをVera RubinとBlackwellで配信するコーディングエージェント基盤
title_original: Scale coding agents with Amazon Ergo on NVIDIA Vera Rubin and NVIDIA Blackwell
company: NVIDIA
industry: cross-industry
cloud: []
patterns:
- inference-optimization
- ai-agent
components:
- Amazon Ergo
- SGLang
- vLLM
- NVIDIA Dynamo
- NVIDIA Vera Rubin NVL72
- NVIDIA NeMo
outcome:
  type: cost
source_id: nvidia-technical-blog
source_name: NVIDIA Technical Blog
source_url: https://developer.nvidia.com/blog/scale-coding-agents-with-amazon-ergo-on-nvidia-vera-rubin-and-nvidia-blackwell/
published_at: '2026-12-08'
---

## 概要

Amazonのオープンウェイトモデル Ergo(総1.1Tパラメータ、アクティブ55B、1Mコンテキスト)を、NVIDIAとSGLangチームがBlackwellとVera Rubin向けに最適化した。Vera Rubin NVL72ではGB300 NVL72比で最大10倍のGPUあたりスループットと6倍のドル当たりトークンを示す。

## 設計のポイント

- スライディングウィンドウと全域注意のハイブリッドで、長文脈のKVキャッシュ増加を抑える
- スパースMoEと投機的デコーディングでトークン生成を速める
- エキスパート通信を最適化し、コンテキストの再利用でエージェントの反復ターンの再計算を減らす
- Dynamoのキャッシュ対応ルーティングや分離サービングで多数のエージェントを捌く

## 使いどころ

- 長時間動くコーディングエージェントを自前GPUで大量に配信する場面
- オープンウェイトモデルに後学習やRLを行いたいチーム
