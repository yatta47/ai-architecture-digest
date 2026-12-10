---
type: guidance
title: 分散学習の通信障害を起動時と実行中の診断で特定するNCCLランタイム診断
title_original: Solve NCCL Communication Issues Faster with Runtime Diagnostics
company: NVIDIA
industry: cross-industry
cloud:
- on-prem
patterns:
- gpu-fleet-reliability
- root-cause-analysis
components:
- NCCL
- NVLink
- InfiniBand
outcome:
  type: reliability
source_id: nvidia-technical-blog
source_name: NVIDIA Technical Blog
source_url: https://developer.nvidia.com/blog/solve-nccl-communication-issues-faster-with-runtime-diagnostics/
published_at: '2026-12-10'
---

## 概要

NCCL 2.32のランタイム診断を使い、マルチGPU・マルチノード学習の遅延や失敗の原因となるランクや設定を特定する方法の解説。初期化時にハードウェアを実際に動かす診断と、実行中ジョブの構成差分を比較するRAS診断を使い分ける。

## 設計のポイント

- 特定ノードを疑う場合は、通信開始前に実機を負荷する能動診断（NCCL_RUN_DIAGNOSTICS=1）で確認する。
- 実行中ジョブではデータ経路に触れないRAS診断でランク間の構成の不一致を比較する。
- 診断は情報提供のみとし、検出してもジョブを中断しない。

## 使いどころ

- 大規模GPUクラスタで原因不明の学習の遅延やハングに対応するインフラ運用者。
- 再イメージ後の設定ドリフトを学習ジョブへの影響が広がる前に見つけたい場面。
