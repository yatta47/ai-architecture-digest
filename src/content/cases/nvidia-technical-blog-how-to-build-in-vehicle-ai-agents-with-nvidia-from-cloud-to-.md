---
type: guidance
title: 車載エッジとクラウドを併用するキャビン向けAIエージェントの構成
title_original: 'How to Build In-Vehicle AI Agents with NVIDIA: From Cloud to Car'
company: NVIDIA
industry: manufacturing
cloud:
- on-prem
patterns:
- ai-agent
- voice-agent
- inference-optimization
- multi-model-routing
components:
- NVIDIA DRIVE AGX
- NeMo Agent Toolkit
- TensorRT-LLM
- TensorRT Edge-LLM
- Nemotron
outcome:
  type: speed
source_id: nvidia-technical-blog
source_name: NVIDIA Technical Blog
source_url: https://developer.nvidia.com/blog/how-to-build-in-vehicle-ai-agents-with-nvidia-from-cloud-to-car/
published_at: '2026-06-11'
---

## 概要

音声・映像・車両データを扱う車載AIエージェントを、DRIVE AGX上のローカル推論とクラウドのエージェントで構成する方法を解説する。低遅延とプライバシーが必要な処理は車内で、調査や複雑な計画はクラウドで行う。

## 設計のポイント

- リアルタイムの車両機能はエッジ、Web調査などはクラウドへ振り分け、文脈を共有する。
- 既存の車載システムを大きく変えずに、追加ECUのAI Boxで推論能力を補う。
- 学習はデータセンター、配備は最適化したエッジ推論という流れに分ける。

## 使いどころ

- 車内アシスタントを定型コマンド型から対話型へ刷新したい自動車メーカー。
- 遅延とプライバシー要件が厳しいエッジエージェントを設計する場合。
