---
type: announcement
title: 推論エンジンを別コンテナで動かすDynamoサイドカー構成
title_original: Run Any Inference Engine in Its Own Container with a More Modular Dynamo
company: NVIDIA
industry: cross-industry
cloud: []
patterns:
- inference-optimization
components:
- NVIDIA Dynamo
- vLLM
- SGLang
- NVIDIA TensorRT-LLM
- Kubernetes
outcome:
  type: speed
source_id: nvidia-technical-blog
source_name: NVIDIA Technical Blog
source_url: https://developer.nvidia.com/blog/run-any-inference-engine-in-its-own-container-with-a-more-modular-dynamo/
published_at: '2026-12-17'
---

## 概要

NVIDIA Dynamo 1.8.0で、無改変の推論エンジンの隣にRust製サイドカーを置く構成が追加された。高並列時のAgentXベンチマークでは、インプロセス方式より20%多くトークンを返し、追加レイテンシは約2msだった。

## 設計のポイント

- 推論エンジンとの結合は内部APIではなくバージョン管理されたgRPC契約にする。
- トークン転送などのホットパスはPythonのGILを避けて別プロセスのRust実装にする。
- コンテナを分けてログとヘルスチェックを独立させ、障害箇所を切り分ける。

## 使いどころ

- Kubernetesで推論サービングを運用し、エンジン更新を頻繁に行う基盤チーム。
- 高並列のストリーミングでCPU側が詰まっているLLM配信。
