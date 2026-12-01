---
type: guidance
title: PromptfooでAIアプリの評価とレッドチーミングを始める
title_original: Get started with Promptfoo
company: OpenAI
industry: cross-industry
cloud: []
patterns:
- eval
- llmops
components:
- Promptfoo
- Codex
- OpenAI API
outcome:
  type: quality
source_id: openai-docs
source_name: OpenAI Docs
source_url: https://developers.openai.com/api/docs/guides/promptfoo-codex
published_at: '2025-07-21'
---

## 概要

OSSのPromptfooでテストケースとアサーションを定義し、プロンプトやモデルを比較評価する入門ガイド。CLIでの例と、Codexに評価の構築を任せる手順を示し、敵対的入力によるリスク探索にも触れる。

## 設計のポイント

- 通常・境界・敵対的な入力のテストケースを用意し、ベースライン後に1点ずつ変更して比較する。
- 比較中はアサーションを固定し、改善と劣化を遅延・コストも含めて報告する。
- アサーション通過は特定条件の確認に過ぎないため、出力自体も目視する。

## 使いどころ

- プロンプトやモデル変更の影響を再現可能に確かめたい開発者。
- AIアプリの公開前に脆弱性を探りたいチーム。
