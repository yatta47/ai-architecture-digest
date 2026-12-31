---
type: guidance
title: MatrixHubで社内モデルキャッシュを置き、vLLMレプリカのモデルロードを高速化
title_original: 'Pull once, serve every replica: Faster vLLM model loading with MatrixHub'
company: DaoCloud
industry: cross-industry
cloud:
- on-prem
patterns:
- inference-optimization
- llmops
components:
- MatrixHub
- vLLM
- SGLang
- Hugging Face Hub
- Docker Compose
- Helm
- Kubernetes
- NVIDIA GPU Operator
outcome:
  type: speed
source_id: cncf-blog
source_name: CNCF Blog
source_url: https://www.cncf.io/blog/2026/12/30/pull-once-serve-every-replica-faster-vllm-model-loading-with-matrixhub/
published_at: '2026-12-30'
---

## 概要

Hugging Face Hub API互換のセルフホスト型モデルレジストリMatrixHubを社内に置き、vLLMの重み取得を内部キャッシュに向ける手順を解説する。初回だけ上流から取得し、以降のレプリカは社内ネットワークから読み込む。

## 設計のポイント

- クライアントはHF_ENDPOINTの差し替えのみにして、モデル名や推論側の手順を変えない。
- プロキシプロジェクトで初回取得分をキャッシュし、スケールアウト時の外向き帯域の消費を抑える。
- 閉域環境ではモデルを事前に持ち込み、接続環境と同じ読み込み経路を使う。
- プロジェクト単位のロールとトークンでチーム間のモデルを分離する。

## 使いどころ

- セルフホスト推論でGPUノードを頻繁に増減させ、重みのダウンロードが起動のボトルネックになっているチーム。
- インターネット接続が制限された環境でモデルを配布したい基盤担当者。
