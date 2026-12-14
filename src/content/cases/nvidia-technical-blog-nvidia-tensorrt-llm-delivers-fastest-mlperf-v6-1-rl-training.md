---
type: case
title: RL学習のロールアウトを遅延予算から設計しMLPerf v6.1で最速を記録
title_original: NVIDIA TensorRT LLM Delivers Fastest MLPerf v6.1 RL Training on NVIDIA Vera Rubin
company: NVIDIA
industry: cross-industry
cloud:
- on-prem
patterns:
- reinforcement-learning
- inference-optimization
- parallel-execution
components:
- NVIDIA TensorRT LLM
- NVIDIA NeMo RL
- NeMo Gym
- NVIDIA Vera Rubin
- Ray
- Qwen3.5 397B
- GRPO
outcome:
  type: speed
source_id: nvidia-technical-blog
source_name: NVIDIA Technical Blog
source_url: https://developer.nvidia.com/blog/nvidia-tensorrt-llm-delivers-fastest-mlperf-v6-1-rl-training-on-nvidia-vera-rubin/
published_at: '2026-12-09'
---

## 概要

MLPerf Training v6.1のGRPOベンチマーク（Qwen3.5 397B）で、TensorRT LLMをロールアウトエンジンとした提出が56、64、1,024 GPUで最速を記録した事例。RLのロールアウトはオンライン推論と目的が異なるため、トレーナーのステップ時間から遅延予算を導き、GPU配分と並列構成を決めた。56 GPUでは28.47分で学習を完了している。

## 設計のポイント

- トレーナーのステップ時間と並行度からロールアウトの遅延予算を逆算し、トレーナーを遊ばせない最小のGPU数で構成する。
- ロールアウトはデコード遅延が支配的で、約30回のマルチターン呼び出しと高いプレフィックスキャッシュ率を前提に最適化する。
- プリフィルとデコードのサーバを分け、学習ステップごとの重み更新を稼働中に反映する。
- ロールアウトがトレーナーより先行できる世代数（staleness）に上限を設け、同時実行数を制御する。

## 使いどころ

- エージェント向けのポストトレーニングをRLで大規模に行う場面。
- RLのロールアウト基盤を設計し、推論エンジンの構成を決める場面。
