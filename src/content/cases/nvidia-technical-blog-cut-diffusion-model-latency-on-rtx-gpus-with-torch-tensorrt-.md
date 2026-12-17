---
type: guidance
title: Torch-TensorRT-RTXでRTX GPU上の拡散モデル推論を高速化する手順
title_original: Cut Diffusion Model Latency on RTX GPUs with Torch-TensorRT-RTX
company: NVIDIA
industry: cross-industry
cloud:
- on-prem
patterns:
- inference-optimization
components:
- Torch-TensorRT-RTX
- TensorRT RTX
- torch.export
- Hugging Face Diffusers
- NVIDIA Model Optimizer
- FLUX
outcome:
  type: speed
source_id: nvidia-technical-blog
source_name: NVIDIA Technical Blog
source_url: https://developer.nvidia.com/blog/cut-diffusion-model-latency-on-rtx-gpus-with-torch-tensorrt-rtx/
published_at: '2026-12-17'
---

## 概要

FP8拡散モデルの変換器部分を事前コンパイルしてDiffusersパイプラインに差し戻す手順の解説。FLUX系2モデルでPyTorch eager比最大3.30倍の高速化と、ピークGPUメモリ約4分の1の削減を報告している。

## 設計のポイント

- 計算の大半を占めるデノイズ変換器だけをコンパイル対象にし、周辺パイプラインはそのまま使う。
- 生成時と一致する形状と型のサンプル入力でエクスポートする。
- キャリブレーションやコンパイル済みエンジンはキャッシュして再利用する。

## 使いどころ

- RTX GPUで画像生成アプリの応答を速くしたいPyTorch開発者に向く。
- 量子化拡散モデルの推論基盤を検討する場面で使える。
