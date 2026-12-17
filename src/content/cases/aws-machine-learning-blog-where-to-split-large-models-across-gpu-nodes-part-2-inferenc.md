---
type: guidance
title: GPUノードをまたぐLLM推論配信のレイアウト選択指針
title_original: 'Where to split large models across GPU nodes, Part 2: Inference'
company: AWS
industry: cross-industry
cloud:
- aws
patterns:
- inference-optimization
- parallel-execution
- llmops
- cost-optimization
components:
- vLLM
- Amazon EKS
- Amazon SageMaker HyperPod
- EFA
- NIXL
- LeaderWorkerSet
- Kueue
outcome:
  type: cost
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/where-to-split-large-models-across-gpu-nodes-part-2-inference/
published_at: '2026-12-17'
---

## 概要

LLMを複数GPUノードで配信する際の分割方法を、DeepSeek-V3とKimi K2の実測から判断フローにした記事。1ノードに収まるモデルは複製し、収まらない場合はノード間をパイプライン並列、ノード内をテンソル並列にするのが基本となる。

## 設計のポイント

- モデルとKVキャッシュが1ノードに収まるなら、分割せずノードごとに複製する。
- 収まるかどうかは重みのサイズだけでなく、コンテキスト長と同時実行数を含めて判定する。
- 長いプロンプトが多く遅延を安定させたい場合は、prefillとdecodeを別ノードに分離する。
- 複数ノードの1レプリカは同じ最下層ネットワークノード配下にスケジュールする。

## 使いどころ

- 大規模モデルを自前配信するチームのトークン単価と遅延の最適化に使える。
- エージェントの長いプロンプトでprefillが重い配信構成の検討に向く。
