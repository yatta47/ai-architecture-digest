---
type: case
title: 小売AIアシスタントの推論コストをNemotronとプレフィックスキャッシュで計測・最適化
title_original: 'Serve More Shoppers at Once: Scale Your Retail AI Assistant with NVIDIA Nemotron'
company: NVIDIA
industry: retail
cloud:
- on-prem
patterns:
- ai-agent
- inference-optimization
- eval
- guardrails
components:
- NVIDIA Nemotron 3.5 Super VL
- NVIDIA Nemotron 3.5 Embed
- LangChain Deep Agents
- vLLM
- NVIDIA NeMo Guardrails
- Milvus
- NVIDIA cuVS
- OpenTelemetry
- Arize Phoenix
- AIPerf
- NVIDIA Dynamo
outcome:
  type: cost
source_id: nvidia-technical-blog
source_name: NVIDIA Technical Blog
source_url: https://developer.nvidia.com/blog/serve-more-shoppers-at-once-scale-your-retail-ai-assistant-with-nvidia-nemotron/
published_at: '2026-12-11'
---

## 概要

小売向けショッピングアシスタントのリファレンスエージェントで、推論コストの計測と最適化の手順を示した記事。1ターンでモデルを呼ぶのは3ステップのみで、他は決定的なコードだった。H100 4基で実トラフィックを再生すると、プレフィックスキャッシュ無効でTTFTが約2倍、スループットが最大40%悪化した。

## 設計のポイント

- モデル呼び出しを3ステップ（スキル選択・ツール利用・回答の根拠確認）に絞り、検索などは決定的コードで処理する。
- スキルのfrontmatterで許可ツールを宣言し、コード側のツールポリシーと食い違えば起動しない。
- OpenTelemetryとPhoenixで各呼び出しのプロンプトを記録し、モデルの無視と未提示を切り分ける。
- 最適化の前に評価を行い、再生した実測スループットからGPU台数を見積もる。

## 使いどころ

- 自社の小売AIアシスタントの運用コストとGPU台数を見積もりたいチーム。
- プレフィックスキャッシュやKV対応ルーティングの効果を実トラフィックで確かめたい推論基盤の担当者。
