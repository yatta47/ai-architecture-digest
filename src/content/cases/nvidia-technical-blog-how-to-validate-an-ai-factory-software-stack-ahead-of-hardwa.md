---
type: guidance
title: GPU到着前にMokkaでAIファクトリーのソフトウェアスタックを検証する
title_original: How to Validate an AI Factory Software Stack Ahead of Hardware Delivery
company: NVIDIA
industry: cross-industry
cloud:
- on-prem
patterns:
- gpu-fleet-reliability
- chaos-engineering
- ci-cd
components:
- NVIDIA Mokka
- NVIDIA DSX Air
- Kubernetes
- GPU Operator
- DCGM
- Spectrum-X
- KWOK
outcome:
  type: reliability
source_id: nvidia-technical-blog
source_name: NVIDIA Technical Blog
source_url: https://developer.nvidia.com/blog/how-to-validate-an-ai-factory-software-stack-ahead-of-hardware-delivery/
published_at: '2026-12-03'
---

## 概要

NVIDIA Mokkaは、CPUノード上でGPU・SuperNIC・スイッチファブリックのインターフェースを模擬し、KubernetesのGPUスタックを実機なしで試験できる。DSX Airと組み合わせると、ネットワークトポロジを含む多ノード環境で立ち上げや障害対応を事前に演習できる。

## 設計のポイント

- NVMLやsysfsなどソフトウェアが読む面を模擬し、本番と同じ未改変のコンポーネントを動かして検証する。
- Xidエラー注入などの障害試験をCIに組み込み、実機到着前に検知と修復の挙動を確認する。
- 模擬はCUDA実行やデータ転送を行わないため、性能検証は実機で別に行う。

## 使いどころ

- GPUクラスタの納入前に構成と運用手順を固めたい基盤チーム。
- デバイスプラグインや監視コントローラを開発し、CIで試験したいエンジニア。
