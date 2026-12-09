---
type: announcement
title: Microsoftの音声認識モデルMAI Transcribe 2.5
title_original: 'MAI Transcribe 2.5: Microsoft''s new AI model turns speech into text'
company: Microsoft
industry: cross-industry
cloud:
- azure
patterns:
- speech-to-text
components:
- MAI Transcribe 2.5
outcome:
  type: quality
source_id: microsoft-source
source_name: Microsoft Source
source_url: https://microsoft.ai/news/mai-transcribe-2-5/
published_at: '2026-12-04'
---

## 概要

MicrosoftがMAI Transcribe 2.5を公開した。65言語対応で、語誤り率を前世代比23%削減し、複雑な会議の話者帰属誤りを66%削減、1万語のキーワードバイアスにも対応する。1時間の音声を6秒未満で処理し、料金は音声1時間あたり0.10ドルとしている。

## 設計のポイント

- 最大1万語のキーワードを渡して、製品名や薬品名など専門用語の認識を補正できる
- 話者分離と単語単位のタイムスタンプで、会議要約や診療記録の下流処理を支える
- ノイズ・アクセント・多言語を含む実環境音声の評価で幻覚的な誤りを抑える

## 使いどころ

- コールセンター、会議、診察などで話者別の文字起こしが必要な場面
- 専門用語の多い業務音声の書き起こし
