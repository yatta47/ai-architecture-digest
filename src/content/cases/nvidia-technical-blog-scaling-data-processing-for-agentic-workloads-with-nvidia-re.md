---
type: guidance
title: エージェント向けデータ処理のNVIDIAリファレンスアーキテクチャ
title_original: Scaling Data Processing for Agentic Workloads with NVIDIA Reference Architecture
company: NVIDIA
industry: cross-industry
cloud:
- on-prem
patterns:
- inference-optimization
- rag
- cost-optimization
components:
- NVIDIA Vera RTX PRO Server
- BlueField-4
- ConnectX SuperNIC
- Spectrum-X Ethernet
- GPUDirect Storage
- cuDF
- cuVS
- Apache Spark
- Milvus
- OpenSearch
outcome:
  type: speed
source_id: nvidia-technical-blog
source_name: NVIDIA Technical Blog
source_url: https://developer.nvidia.com/blog/scaling-data-processing-for-agentic-workloads-with-nvidia-reference-architecture/
published_at: '2026-12-01'
---

## 概要

エージェントが生むデータ処理需要に向け、ストレージからGPUまでのデータ経路全体を最適化するリファレンスアーキテクチャを示している。ストレージと計算のトラフィックをともにscale-outネットワークに載せて帯域不足を解消する。

## 設計のポイント

- 圧縮形式のスキャン中心の処理に必要なGPUあたり帯域を見積もり、ストレージ接続を設計する。
- ストレージと計算のトラフィックをscale-outネットワークに集約する。
- RDMAとGPUDirect Storageで遠隔ストレージからGPUメモリへ直接転送し、CPU負荷を下げる。
- GPU向けと高コア性能CPU向けの2構成をワークロードに応じて使い分ける。

## 使いどころ

- 大量データの検索・SQL・ベクトル索引構築を高速化したい基盤アーキテクト。
- GPUがデータ供給待ちになっているデータ処理基盤の見直し担当者。
