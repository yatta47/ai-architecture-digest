---
type: opinion
title: 文書パースの汎用VLMと専用パーサをベンチマークで比較
title_original: General VLMs vs. specialized parsers for document parsing
company: LlamaIndex
industry: cross-industry
cloud: []
patterns:
- document-processing
- eval
components:
- ParseBench
- LlamaParse
- Docling
- Gemini
- Claude Opus 5.5
outcome:
  type: quality
source_id: llamaindex-blog
source_name: LlamaIndex Blog
source_url: https://www.llamaindex.ai/blog/the-frontier-of-document-parsing
published_at: '2026-12-03'
---

## 概要

LlamaIndexがParseBench 2（4,000超の検証済みページ、56システム）で汎用VLMと専用パーサを比較した考察。テキストや表は拮抗する一方、チャートの数値化と根拠位置の特定（グラウンディング）では専用パーサが大きく上回った。

## 設計のポイント

- パース品質は単一スコアでなく、テキスト・書式・表・チャート・グラウンディング・フォームなど次元別に評価する。
- もっともらしい誤り（行ずれや値の捏造）は下流で気づきにくいため、見出しと値の対応まで検証する。
- 数値の印字がないチャートや根拠位置が重要な用途では専用パーサを優先して検討する。

## 使いどころ

- RAGや文書処理パイプラインのパーサを選定するエンジニア。
- 汎用VLMで済ませた場合に何が落ちるかを見積もりたい場面。
