---
type: opinion
title: 大規模モデル向けAIデータセンターをシリコンから電力・冷却まで一体設計する
title_original: 'Inside the AI datacenter: How Microsoft and NVIDIA engineer for scale'
company: Microsoft
industry: cross-industry
cloud:
- azure
patterns:
- inference-optimization
- gpu-fleet-reliability
components:
- NVIDIA NVLink
- NVIDIA GB300 NVL72
- NVIDIA Vera Rubin NVL72
- Azure Fairwater
- Microsoft Foundry
- Microsoft Copilot Studio
- GitHub Copilot
outcome:
  type: speed
source_id: azure-blog
source_name: Azure Blog
source_url: https://azure.microsoft.com/en-us/blog/inside-the-ai-datacenter-how-microsoft-and-nvidia-engineer-for-scale/
published_at: '2026-12-17'
---

## 概要

MicrosoftとNVIDIAが、大規模化するモデルを支えるAIデータセンターの設計思想を語る記事。シリコン、電力、冷却、ネットワーク、ソフトウェアを1つのシステムとして共同設計し、ラックスケール構成と専用の液冷データセンターFairwaterで対応する。

## 設計のポイント

- 部品単位ではなく、シリコンから電力・冷却・ネットワーク・ソフトウェアまでをエンドツーエンドの1システムとして設計する。
- Mixture-of-Expertsモデル向けに、72基のGPUをNVLinkで結ぶラックスケール構成にしてエキスパートをGPU間に分散する。
- 発熱を主要な設計制約とみなし、後付けの空冷ではなくAIワークロード前提の液冷データセンターを用意する。

## 使いどころ

- 大規模モデルの学習・推論基盤を選定するインフラ担当者が、ラックスケール構成の意義を理解する材料になる。
- AI投資を検討する意思決定者が、業務成果から逆算してエンドツーエンドで解決策を考える際の参考になる。
