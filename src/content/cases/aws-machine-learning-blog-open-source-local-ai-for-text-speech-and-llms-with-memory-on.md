---
type: case
title: どのアプリからも呼べる端末内AI（テキスト・音声・LLM）のmacOSアプリ
title_original: Open source local AI for text, speech, and LLMs with memory on macOS
company: AWS
industry: cross-industry
cloud:
- aws
- on-prem
patterns:
- context-engineering
- memory-consolidation
components:
- Amazon Bedrock
- Gemma 4
- WhisperKit
- Kokoro-82M
outcome:
  type: productivity
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/open-source-local-ai-for-text-speech-and-llms-with-memory-on-macos/
published_at: '2026-12-21'
---

## 概要

ホットキー1つで文章の推敲・音声入力・読み上げを行うOSSのmacOSアプリ。3機能は端末内で完結でき、アプリごとの書き方の好みを学習し、Bedrockでのクラウド推論は任意で有効化する。

## 設計のポイント

- 各AI機能をプロバイダのプロトコルで抽象化し、ローカルとクラウドを差し替え可能にする（既定はローカル）。
- 利用中アプリを検出してシステムプロンプトのテンプレートを切り替える。
- 履歴を定期的に短い好みの要約へ圧縮し、閲覧・編集・削除できるメモリにして明示ルールを優先する。

## 使いどころ

- 機密文章をクラウドのチャットに送れない組織の利用者。
- ユーザー可視なパーソナライズ記憶を設計したいアプリ開発者。
