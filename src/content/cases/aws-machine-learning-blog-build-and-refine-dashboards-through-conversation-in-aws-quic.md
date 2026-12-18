---
type: guidance
title: 会話でBI分析を作成・修正するAWS Quickの使い方
title_original: Build and refine dashboards through conversation in AWS Quick
company: AWS
industry: cross-industry
cloud:
- aws
patterns:
- ai-agent
- human-in-the-loop
components:
- AWS Quick
- Amazon Quick Sight
outcome:
  type: productivity
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/build-and-refine-dashboards-through-conversation-in-aws-quick/
published_at: '2026-12-17'
---

## 概要

AWS Quickのチャットでマルチシートの分析を生成し、ビジュアル、フィルタ、計算フィールドを会話で修正する手順を示している。変更前の確認や生成した式の提示があり、妥当性の確認は作成者が担う。

## 設計のポイント

- 生成前に計画を提示して修正させ、いきなり成果物を作らせない。
- 指標の定義はプロンプトで明示し、生成された式を人が確認する。
- 指示が曖昧な場合は変更せずに聞き返す。

## 使いどころ

- BI担当者に依頼せず会議の追加質問に答えたい業務担当者。
- 定例レビュー用ダッシュボードの作り直しに時間を取られているBI作成者。
