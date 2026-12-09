---
type: announcement
title: 自社ドキュメントで解析・抽出精度を測るLlamaParseの評価機能
title_original: 'Evaluate in LlamaParse: Run Your Own Document AI Evals'
company: LlamaIndex
industry: cross-industry
cloud: []
patterns:
- eval
- document-processing
components:
- LlamaParse
- Evaluate
- ParseBench-2
- ExtractBench Pro
outcome:
  type: quality
source_id: llamaindex-blog
source_name: LlamaIndex Blog
source_url: https://www.llamaindex.ai/blog/introducing-evaluate-run-your-own-document-ai-evals
published_at: '2026-12-09'
---

## 概要

LlamaParseに、自社ドキュメントでParse/Extractの精度を評価できるEvaluate機能が加わった。正解データの草案を自動生成してレビュー・ロックし、同一基準で複数のティアや設定を品質とクレジットコストの両面から比較できる。

## 設計のポイント

- 正解データの草案をツール側で作り、人はレビューと修正に集中して評価準備の工数を下げる
- 正解をロックして全実行を同じ基準で採点し、変更の効果を切り分ける
- 表・テキスト・書式・位置・チャートなどパーツ別に採点し、弱い箇所を特定する
- 品質スコアとクレジットコストを並べ、上位ティアの追加費用に見合うか判断する

## 使いどころ

- 帳票や契約書など自社特有の文書でパーサーを選定する場面
- 低コスト設定で要件を満たせるかを検証したいとき
