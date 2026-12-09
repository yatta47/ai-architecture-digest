---
type: announcement
title: 録音済み音声を1リクエストで文字起こしするAmazon Transcribe同期API
title_original: Get transcripts in seconds with the new Amazon Transcribe synchronous API
company: Amazon Web Services
industry: cross-industry
cloud:
- aws
patterns:
- speech-to-text
components:
- Amazon Transcribe
- Amazon S3
outcome:
  type: speed
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/get-transcripts-in-seconds-with-the-new-amazon-transcribe-synchronous-api/
published_at: '2026-12-08'
---

## 概要

Amazon Transcribeに、完全な音声ファイル(最長1時間)を送ると1回のレスポンスで全文を返す同期API TranscribeAudioが追加された。ジョブ管理やストリーミング接続が不要で、話者分離、PII墨消し、カスタム語彙などバッチと同じ機能を使える。

## 設計のポイント

- バッチ、ストリーミング、同期の3方式を、音声の到着形態と必要な応答速度で使い分ける
- ターン完結型の音声アシスタントやボイスノートは同期APIで十分で、割り込みが必要な場面だけストリーミングにする
- カスタム語彙やフィルターをリクエストに直接渡し、事前セットアップを不要にする

## 使いどころ

- 録音直後に文字起こしを表示したい音声メモやボイスメールの機能
- コールセンター録音のオンデマンド書き起こし
