---
type: announcement
title: 基地局の電波をAIでセンシングに使うAerial Sense
title_original: 'NVIDIA Aerial Sense: Unlocking High-Fidelity Sensing in Cellular Networks'
company: NVIDIA
industry: telecom
cloud:
- on-prem
patterns:
- inference-optimization
- event-driven
components:
- NVIDIA Aerial Sense
- NVIDIA Aerial ISAC SDK
- NeuralMTI
- NVIDIA Holoscan
- NVIDIA DGX Spark
- NVIDIA Aerial Omniverse Digital Twin
outcome:
  type: quality
source_id: nvidia-technical-blog
source_name: NVIDIA Technical Blog
source_url: https://developer.nvidia.com/blog/nvidia-aerial-sense-unlocking-high-fidelity-sensing-in-cellular-networks/
published_at: '2026-12-01'
---

## 概要

NVIDIA Aerial Senseは、無線データ取得、GPU信号処理、AIセンシングを組み合わせてAI-RAN基盤をセンシング基盤にするオープンなプラットフォーム。UE、DU、マルチモーダル、RUの4つの入口を提供し、NeuralMTIで検出精度が向上したとしている。

## 設計のポイント

- 取得できる測定値の段階（UE、DU、マルチモーダル、RU）ごとに開発の入口を分ける。
- E3インタフェースでRANのデータストリームを公開し、一度書いたdAppを複数の実装で動かせるようにする。
- 実測データの再生とデジタルツインで、実機展開前にアルゴリズムを評価する。

## 使いどころ

- 通信インフラに物体検知や衝突警告などのセンシング機能を加えたい通信事業者・開発者。
- AI-RAN上で信号処理とAIのアルゴリズムを試したい研究開発チーム。
