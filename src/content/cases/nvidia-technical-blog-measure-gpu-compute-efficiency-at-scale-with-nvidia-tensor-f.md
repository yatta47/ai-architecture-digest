---
type: guidance
title: GPUテレメトリから学習効率を推定するTensor Flop Utilization (TFU)
title_original: Measure GPU Compute Efficiency at Scale with NVIDIA Tensor Flop Utilization
company: NVIDIA
industry: cross-industry
cloud:
- on-prem
patterns:
- llmops
- inference-optimization
- cost-optimization
components:
- NVIDIA DCGM
- DCGM Exporter
- GB200
- Tensor Cores
- Kubernetes
- Slurm
outcome:
  type: cost
source_id: nvidia-technical-blog
source_name: NVIDIA Technical Blog
source_url: https://developer.nvidia.com/blog/measure-gpu-compute-efficiency-at-scale-with-nvidia-tensor-flop-utilization/
published_at: '2026-12-04'
---

## 概要

ワークロードごとのFLOPs計算式を使わず、Tensorパイプの稼働率とSMクロック比からGPU計算効率を推定する指標TFUを紹介する。6,144基のGB200での検証では、アプリ報告のMFUと平均1ポイント以内で一致し、174ジョブで相関0.98だった。

## 設計のポイント

- 手作業のFLOPs計算に依存するMFUの代わりに、ハードウェアテレメトリ由来の代理指標でフリート全体を常時計測する。
- DCGMのワークロードラベルでGPUとジョブを対応付け、ジョブ単位で効率を集計する。
- TFUは再計算やパディング分も数え、メモリ律速の推論などでは低く出るため、ワークロード特性を踏まえて解釈する。

## 使いどころ

- 大規模GPUクラスタの利用効率を横断的に監視したいAI基盤運用チーム。
- 学習ジョブのチューニング対象を優先順位付けしたいMLエンジニア。
