---
type: announcement
title: 文書解析モデルOCRia-1.7でグラフと複雑な表の読み取り精度を向上
title_original: 'OCRia-1.7: LlamaParse Agentic crosses 90 on ParseBench'
company: LlamaIndex
industry: cross-industry
cloud: []
patterns:
- document-processing
- inference-optimization
components:
- OCRia-1.7
- LlamaParse
- ParseBench-2
outcome:
  type: quality
source_id: llamaindex-blog
source_name: LlamaIndex Blog
source_url: https://www.llamaindex.ai/blog/introducing-ocria-1-7
published_at: '2026-12-17'
---

## 概要

LlamaIndexが文書解析モデルOCRia-1.7を発表し、グラフ理解、表の再構成、位置の特定を改善した。LlamaParseの2つの料金帯で提供され、上位のAgenticはParseBench-2で初めて90点を超えた。

## 設計のポイント

- グラフはPDF内の罫線と軸ラベルを使って値を補正する。
- 列の結合などの誤りを検出した表だけをモデルに再読させる。
- 精度重視と大量処理向けでモデルサイズと単価の異なる層を用意する。

## 使いどころ

- 財務諸表など数値の多い文書を取り込むRAGやエージェントに向く。
- 回答の根拠を原本ページ上に示したいアプリに使える。
