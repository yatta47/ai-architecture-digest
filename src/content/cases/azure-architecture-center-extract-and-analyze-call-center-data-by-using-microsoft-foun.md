---
type: guidance
title: コールセンター通話をバッチで解析するAzure参照アーキテクチャ
title_original: Extract and analyze call center data by using Microsoft Foundry
company: Microsoft
industry: telecom
cloud:
- azure
patterns:
- document-processing
- event-driven
components:
- Azure Blob Storage
- Azure Functions
- Azure Speech
- Microsoft Foundry
- Azure Content Understanding
- Power BI
outcome:
  type: quality
source_id: azure-architecture-center
source_name: Azure Architecture Center
source_url: https://learn.microsoft.com/en-us/azure/architecture/ai-ml/architecture/call-center-openai-analytics
published_at: '2026-12-04'
---

## 概要

通話終了後の録音を音声認識とLLMで解析し、意図や感情、要約を抽出するバッチ構成である。Azure Functionsのタイマーまたはblobトリガーで起動し、結果をPower BIやCRMへ渡す。

## 設計のポイント

- 音声認識とLLMの流れ、またはContent Understandingによる直接抽出の2経路を選べる。
- タイマーとblobトリガーでバッチ処理とアップロード即時処理を切り替える。
- 解析結果をBlob Storageに集約し、可視化やCRMへ配信する。

## 使いどころ

- リアルタイム性が不要な通話品質分析や顧客満足度改善。
- 通話の要約や理由をCRMに自動で入れたい運用。
