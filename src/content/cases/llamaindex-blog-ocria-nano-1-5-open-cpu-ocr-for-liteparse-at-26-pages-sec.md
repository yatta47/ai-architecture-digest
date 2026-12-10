---
type: announcement
title: CPUだけで動く軽量OCRパイプラインOCRia-nano-1.5
title_original: 'OCRia-nano-1.5: Open CPU OCR for LiteParse at 26 pages/sec'
company: LlamaIndex
industry: cross-industry
cloud: []
patterns:
- document-processing
- inference-optimization
- cost-optimization
components:
- OCRia-nano-1.5
- LiteParse
- Hugging Face
- Modal
outcome:
  type: cost
source_id: llamaindex-blog
source_name: LlamaIndex Blog
source_url: https://www.llamaindex.ai/blog/introducing-ocria-nano-1-5
published_at: '2026-12-10'
---

## 概要

LlamaIndexがCPU向けOCRパイプラインの新版OCRia-nano-1.5を公開した。32Mパラメータで16コアCPU上で毎秒約26ページを処理し、前版からテキストや表の認識精度が向上している。

## 設計のポイント

- レイアウト解析・テキスト検出・認識を小型モデルのパイプラインに分け、GPUなしで動かす。
- 表を検出したときだけ軽量な軸方向アテンションのヘッドで行列構造を復元する。

## 使いどころ

- 大量の文書を低コストで解析したいRAG・文書処理の構築者。
- 文書を外部に送らず端末内でOCRしたい場面。
