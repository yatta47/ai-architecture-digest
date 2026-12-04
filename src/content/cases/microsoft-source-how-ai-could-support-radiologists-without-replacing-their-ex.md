---
type: opinion
title: 放射線科医の判断を残しつつ周辺作業をAIで減らす読影ワークフロー
title_original: 'Radiology at the center of care: Making room for clinical judgment'
company: Microsoft
industry: healthcare
cloud: []
patterns:
- human-in-the-loop
- document-processing
- rag
components:
- PowerScribe One
- Microsoft Dragon Copilot
outcome:
  type: productivity
source_id: microsoft-source
source_name: Microsoft Source
source_url: https://www.microsoft.com/en-us/microsoft-cloud/blog/healthcare/2026/11/23/radiology-at-the-center-of-care-making-room-for-clinical-judgment/
published_at: '2026-11-25'
---

## 概要

読影レポート基盤にAIを組み込み、過去所見の要約や臨床コンテキストの提示で周辺作業を減らし、判断は放射線科医に残すという考え方を示す。小児医療センターが自作した文書検索や骨長計測などのアプリも紹介する。

## 設計のポイント

- AIは別画面にせず、既存のレポート作成ワークフロー内の必要な場面に出す。
- 周辺作業はAIに任せ、診断判断と成果物の確認は医師に残す。
- 対象集団に合わせ、自施設のデータでモデルを学習する。

## 使いどころ

- 読影支援AIの導入方法を検討する医療機関のIT・放射線部門。
- 専門家の確認を前提にした業務支援AIを設計するチーム。
