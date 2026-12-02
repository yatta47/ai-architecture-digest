---
type: announcement
title: エージェント監視の判定モデルをGroq 3 LPXで低遅延化
title_original: Reduce Decision-Model Latency for Agent Security with NVIDIA Groq 3 LPX
company: NVIDIA
industry: cross-industry
cloud:
- on-prem
patterns:
- guardrails
- inference-optimization
- ai-agent
- defense-in-depth
components:
- NVIDIA Groq 3 LPX
- NVIDIA Vera Rubin
- OpenShell
- Jev
- Clef
- Gemma 4
- ModernBERT
outcome:
  type: speed
source_id: nvidia-technical-blog
source_name: NVIDIA Technical Blog
source_url: https://developer.nvidia.com/blog/reduce-decision-model-latency-for-agent-security-with-nvidia-groq-3-lpx/
published_at: '2026-12-01'
---

## 概要

エージェントの入出力やツール呼び出しを検査する「エージェントウォッチドッグ」向けに、単一の判定と確率を返す判定モデルをGroq 3 LPXで高速に提供する方法を紹介している。決定的な実行により遅延のばらつきも抑えられるとしている。

## 設計のポイント

- プロンプト、LLM応答、ツール呼び出しと結果の各境界で安全性判定を挟む。
- 生成モデルではなく1回のデコードで判定と確率を返すモデルを使い、検査コストを抑える。
- 確信度がしきい値を下回る場合だけ、より大きなモデルへエスカレーションする。
- サンドボックス型のエージェントランタイムと判定モデルを重ねて多層防御にする。

## 使いどころ

- エージェントの行動をリアルタイムに検査したいセキュリティ担当者。
- 1セッションで多数の判定が必要で遅延が課題のエージェント基盤チーム。
