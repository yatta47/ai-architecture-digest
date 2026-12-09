---
type: case
title: Odysseyのワールドモデルを EC2 P6-B200 でリアルタイム推論する最適化
title_original: Odyssey's path to real-time world model inference on Amazon EC2 P6-B200
company: Odyssey
industry: cross-industry
cloud:
- aws
patterns:
- inference-optimization
components:
- Amazon EC2 P6-B200
- NVIDIA B200
- PyTorch
- Torch Compile
- FlashAttention-4
- AWS Deep Learning AMIs
outcome:
  type: speed
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/odysseys-path-to-real-time-world-model-inference-on-amazon-ec2-p6-b200/
published_at: '2026-12-08'
---

## 概要

OdysseyのワールドモデルOdyssey-2 MaxをH100からB200へ単純移行しても10FPSに留まったため、AWSのForward Deployed Engineeringと協力してプロファイルに基づく最適化を実施した。GPUアイドル時間の削減やカーネル融合などで13.3FPSまで改善し、理論比に近い高速化を得た。

## 設計のポイント

- 単純なハードウェア移行では理論性能の一部しか出ないと想定し、まずプロファイルで損失箇所を特定する
- B200ではカーネル起動オーバーヘッドが相対的に目立つため、アイドル時間とカーネル融合の機会を調べる
- ネイティブ精度での最適化(フェーズ1)後に、量子化などの品質トレードオフ(フェーズ2)へ進む二段構成にする

## 使いどころ

- 新世代GPUへ移行したが期待した速度向上が出ないリアルタイム生成モデルの運用
- 1フレームあたりの推論コストを下げたい動画・ゲーム系サービス
