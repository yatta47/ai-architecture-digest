---
type: announcement
title: 軌道上AI計算基盤と地理空間エージェント向けツールの発表
title_original: NVIDIA Space Computing Platform Expands Computing in Orbit and Accelerates Geospatial Agents
company: NVIDIA
industry: cross-industry
cloud: []
patterns:
- ai-agent
- inference-optimization
components:
- NVIDIA Kyber Galaxy
- NVIDIA Vera Rubin NVL72
- NVIDIA GeoNeMo
- cuVS
- Jetson AGX Orin
- NVIDIA Omniverse NuRec
- Isaac Sim
outcome:
  type: speed
source_id: nvidia-technical-blog
source_name: NVIDIA Technical Blog
source_url: https://developer.nvidia.com/blog/nvidia-space-computing-platform-expands-computing-in-orbit-and-accelerates-geospatial-agents/
published_at: '2026-12-01'
---

## 概要

NVIDIAは軌道データセンター向けのKyber Galaxyと、AIエージェントを地理空間の専門家にするツールキットGeoNeMoを紹介している。Planet Labsは画像の前処理と埋め込み生成の高速化にGeoNeMoを採用している。

## 設計のポイント

- 衛星側のエッジ計算で観測を前処理し、必要な観測だけを大型の共有計算基盤へ送る。
- 大規模推論やマルチセンサー融合は、複数の衛星群で共有する基盤に集約する。

## 使いどころ

- 衛星画像から変化を素早く問い合わせたい地理空間サービス事業者。
- データ発生源の近くで推論する分散AI基盤を検討する担当者。
