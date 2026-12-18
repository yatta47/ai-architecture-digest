---
type: announcement
title: LlamaIndexの文書解析モデルOCRia-1.7と記事一覧
title_original: LlamaIndex Blog (page 2)
company: LlamaIndex
industry: cross-industry
cloud: []
patterns:
- document-processing
components:
- OCRia-1.7
- LlamaParse
outcome:
  type: quality
source_id: llamaindex-blog
source_name: LlamaIndex Blog
source_url: https://www.llamaindex.ai/blog/page/2
published_at: '2026-12-17'
---

## 概要

LlamaIndexブログの一覧ページで、具体的な記事本文は含まれない。注目記事として、図表・表・手書きの認識を改善した文書解析モデル群OCRia-1.7が告知されている。

## 設計のポイント

- 一覧ページのため再利用できる設計の詳細は記載されていない。
- 図表や手書きを含む文書は、解析モデルの精度をベンチマークで確認して選ぶ。

## 使いどころ

- 文書解析の製品動向を追いたい人。
- LlamaParse利用者がモデル更新を把握する場面。
