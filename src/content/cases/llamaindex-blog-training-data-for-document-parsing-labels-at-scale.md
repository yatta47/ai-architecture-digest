---
type: guidance
title: ドキュメントパース用の学習・評価データを高品質に大規模作成する手法の変遷
title_original: 'Training Data for Document Parsing: High-Quality Labels at Scale'
company: LlamaIndex
industry: cross-industry
cloud: []
patterns:
- document-processing
components:
- PubLayNet
- DocLayNet
outcome:
  type: quality
source_id: llamaindex-blog
source_name: LlamaIndex Blog
source_url: https://www.llamaindex.ai/blog/training-data-high-quality-labels-at-scale
published_at: '2026-12-14'
---

## 概要

ドキュメントパーサの学習・ベンチマークに必要なラベル付きデータの作り方が、手書き文字のNISTデータセットから現在までどう変わったかを整理した解説。人手ラベリングは数万ページが限界で、元ファイル（XML等）からラベルを機械的に取り出す方式などが大規模化を支えてきた。人の役割はラベル作成から機械出力の検査、難しいページの処理へ移っている。

## 設計のポイント

- 元ファイルに構造情報があるPDFはXML等と突き合わせてラベルを自動取得し、一致率99%以上のページだけを採用して精度を担保する。
- 機械が下書きラベルを作り、人は検査と修正に回る分業にすることで、ラベル作成コストを下げる。
- 学習データと実運用データの分布差（例：書き手の違い）がバイアスになるため、データの代表性を確認する。

## 使いどころ

- OCRやレイアウト解析モデルを自前で学習・評価するチーム。
- ドキュメントパーサを比較するためのベンチマークデータを整備する場面。
