---
type: opinion
title: エージェント型ワークロードの負荷特性とそれに合わせた推論基盤の協調設計
title_original: Building for the Rising Complexity of Agentic Systems with Extreme Co-Design
company: NVIDIA
industry: cross-industry
cloud:
- on-prem
patterns:
- inference-optimization
- context-engineering
- multi-agent-orchestration
components:
- NVIDIA Vera Rubin NVL72
- Vera CPU
- Groq 3 LPX
- NVIDIA Dynamo
- TensorRT-LLM
- NVFP4
outcome:
  type: speed
source_id: nvidia-technical-blog
source_name: NVIDIA Technical Blog
source_url: https://developer.nvidia.com/blog/building-for-the-rising-complexity-of-agentic-systems-with-extreme-co-design/
published_at: '2026-06-11'
---

## 概要

エージェントはチャットより大量のトークンを消費し、文脈長と遅延の要求も厳しいことをNVIDIAが分析した記事。プロンプトキャッシュや圧縮と、ハードからソフトまで協調設計した推論基盤の必要性を述べる。

## 設計のポイント

- サブエージェントに新しい文脈で狭いタスクを任せ、入力トークンと文脈劣化を抑える。
- プロンプトキャッシュの高いヒット率と文脈の圧縮で入力処理コストを下げる。

## 使いどころ

- エージェント向け推論基盤の容量と単価を見積もる基盤担当者。
- 長時間セッションのトークンコストを抑えたい場合。
