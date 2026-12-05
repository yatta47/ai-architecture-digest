---
type: guidance
title: NVIDIA NIM：エージェントによる実測ゲート付きチューニングでオープンモデルの推論スループットを向上
title_original: How NVIDIA NIM Tuning Delivers 2x Throughput for Open Models
company: NVIDIA
industry: cross-industry
cloud: []
patterns:
- inference-optimization
- ai-agent
- llmops
- eval
components:
- NVIDIA NIM
- vLLM
- SGLang
- NVIDIA Dynamo AIPerf
- EAGLE3
outcome:
  type: speed
source_id: nvidia-technical-blog
source_name: NVIDIA Technical Blog
source_url: https://developer.nvidia.com/blog/how-nvidia-nim-tuning-delivers-2x-throughput-for-open-models/
published_at: '2026-12-04'
---

## 概要

NVIDIA NIMは、モデル重み・精度・GPU構成・コンテキスト長を固定したまま実行時設定だけを自動チューニングし、既定のオープンソースエンジン比でGPUあたり出力トークンスループットを最大2倍にした。37モデル・58のモデル×GPU組み合わせの幾何平均は1.39倍だが、既定設定とほぼ差が出ない組み合わせもある。

## 設計のポイント

- モデル重みや精度などを固定し、KVキャッシュ型・バッチ予算・CUDAグラフサイズ・投機的デコードなど実行時設定だけを変えて比較する。
- 平均ITL 20ms以下・TTFT 10s以下の遅延制約を置き、その中でGPUあたりスループットを最大化する。
- エラー率1%超の測定点は捨て、本番の起動経路で再実行して基準と既存プロファイルの両方を上回った設定だけを出荷する。
- 効果はモデル構造とGPUで大きく変わるため、組み合わせごとにプロファイルを持つ。

## 使いどころ

- 新しいオープンモデルを短期間で本番投入したい推論基盤チーム。
- 推論GPUのコストを下げるために配信設定を体系的に評価したい場面。
