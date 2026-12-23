---
type: guidance
title: OpenAI APIのプロンプトエンジニアリング公式ガイド
title_original: Prompt engineering
company: OpenAI
industry: cross-industry
cloud: []
patterns:
- prompt-optimization
- context-engineering
components:
- OpenAI Responses API
- Chat Completions API
- Structured Outputs
outcome:
  type: quality
source_id: openai-docs
source_name: OpenAI Docs
source_url: https://developers.openai.com/api/docs/guides/prompt-engineering
published_at: '2025-07-21'
---

## 概要

OpenAI APIでのテキスト生成とプロンプト設計の基本をまとめた公式リファレンス。Responses APIとChat Completions APIの呼び出し方、出力の扱い方、構造化出力などを説明する。

## 設計のポイント

- 出力配列には複数の要素が入り得るため、先頭要素が本文だと決め打ちしない。
- 機械処理する出力にはStructured OutputsでJSON形式を指定する。

## 使いどころ

- OpenAI APIを使うアプリを実装し始める開発者。
- プロンプトと出力処理の基本を確認したい場合。
