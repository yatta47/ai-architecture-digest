---
type: guidance
title: GPUノードをまたぐ大規模モデル学習の分割レイアウトと配置の設計手順
title_original: 'Where to split large models across GPU nodes, Part 1: Training'
company: AWS
industry: cross-industry
cloud:
- aws
patterns:
- parallel-execution
- llmops
- cost-optimization
components:
- Amazon EKS
- Amazon SageMaker HyperPod
- AWS ParallelCluster
- EFA
- Amazon FSx for Lustre
- Amazon S3
- Amazon CloudWatch
- NVIDIA NeMo Framework
- NCCL
outcome:
  type: speed
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/where-to-split-large-models-across-gpu-nodes-part-1-training/
published_at: '2026-12-17'
---

## 概要

複数GPUノードでの学習で、モデルの分割方法とノード配置がスループットに与える影響を実測し、5段階の手順にまとめた記事。検証環境では分割レイアウトの影響が大きく配置の影響は小さく、EFAからTCPソケットへの無警告フォールバックは64%の性能低下を招いた。

## 設計のポイント

- NCCLがEFAを使っていることを全ジョブの合格条件にし、ソケットへ静かにフォールバックした実行結果は破棄する。
- 全層で通信するテンソル並列はノード内に収め、データ並列とパイプライン並列をノード間にまたがせる。
- ネットワークトポロジーを取得し、NCCLのリングが最短リンクを使うようにランク順を並べる。

## 使いどころ

- 複数ノードで大規模モデルを学習するML基盤チームのレイアウト設計に使える。
- 学習スループットが想定より低いときの通信経路の切り分けに役立つ。
