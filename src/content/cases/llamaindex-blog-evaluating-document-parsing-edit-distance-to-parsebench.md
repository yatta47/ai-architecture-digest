---
type: opinion
title: ドキュメントパース評価の歴史とParseBench
title_original: 'Evaluating document parsing: from edit distance to ParseBench'
company: LlamaIndex
industry: cross-industry
cloud: []
patterns:
- document-processing
- eval
components:
- ParseBench
outcome:
  type: quality
source_id: llamaindex-blog
source_name: LlamaIndex Blog
source_url: https://www.llamaindex.ai/blog/evaluation-how-good-is-a-parse
published_at: '2026-12-07'
---

## 概要

OCRの文字認識評価から編集距離、ParseBenchまでの評価手法の変遷をたどる。パーサーが強くなると評価の盲点が見え、新しい評価が必要になる。

## 設計のポイント

- 評価は最強のパーサーの弱点を測るために更新し続ける。
- 正解キーと突き合わせて実務での失敗箇所を見つける。

## 使いどころ

- 文書パーサーを比較・選定する場面。
