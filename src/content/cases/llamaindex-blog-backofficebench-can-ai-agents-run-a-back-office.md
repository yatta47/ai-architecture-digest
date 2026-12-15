---
type: announcement
title: バックオフィス業務を数日間任せるエージェント評価ベンチマーク BackOfficeBench
title_original: 'BackOfficeBench: Can AI agents run a back office?'
company: LlamaIndex
industry: cross-industry
cloud: []
patterns:
- eval
- ai-agent
- document-processing
components:
- BackOfficeBench
- Hugging Face
outcome:
  type: quality
source_id: llamaindex-blog
source_name: LlamaIndex Blog
source_url: https://www.llamaindex.ai/blog/introducing-backofficebench
published_at: '2026-12-14'
---

## 概要

返金処理や特許出願管理など、文書中心で数日にわたる業務を模擬するベンチマーク。最強モデルでも20社中2社でしか全日を正解できなかった。

## 設計のポイント

- 方針を学び過去判断から暗黙知を読み、フィードバックを反映できるかを測る。
- 自分の判断の結果が後日に響く長期設計で評価する。

## 使いどころ

- エージェントに業務の責任を委ねられるか検証する場面に効く。
