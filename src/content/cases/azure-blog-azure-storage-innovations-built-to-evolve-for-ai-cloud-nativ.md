---
type: announcement
title: Azure Storageの新機能：AIの学習・推論・エージェントのメモリを支えるストレージ
title_original: 'Azure Storage innovations: Built to evolve for AI, cloud-native, and mission-critical applications'
company: Microsoft
industry: cross-industry
cloud:
- azure
patterns:
- inference-optimization
- ai-agent
- context-engineering
components:
- Azure Blob Storage
- Blob Turbo Tier
- Blob over RDMA
- Azure Managed Lustre
- BlobFuse
- Azure Container Apps Sandboxes
- LangChain Deep Agents
- Microsoft Defender for Storage
outcome:
  type: speed
source_id: azure-blog
source_name: Azure Blog
source_url: https://azure.microsoft.com/en-us/blog/azure-storage-innovations-built-to-evolve-for-ai-cloud-native-and-mission-critical-applications/
published_at: '2026-12-09'
---

## 概要

Ignite 2026で発表されたAzure Storageの新機能をまとめた記事。AI向けにGPUへの高スループット転送、エンタープライズデータへの高速で安全なアクセス、エージェントの永続メモリと状態の3点を重視する。モデル重みの取得時間は55秒から16.3秒に、KVキャッシュ再利用ではTTFTが16倍速くなった。

## 設計のポイント

- モデル重みをノードローカルNVMeの共有キャッシュに置き、Blobを正本としてスケールアウト時の取得を速くする。
- 共有プレフィックスのKVキャッシュをローカルNVMeで再利用し、再計算を避ける。
- エージェント向けに、短命でスコープを絞ったセッション認証とユーザー委任SASで最小権限にする。
- エージェントの計画や記憶をBlobに永続化し、中断した作業を再開できるようにする。

## 使いどころ

- 推論エンドポイントのスケールアウト時に、GPUの待ち時間を減らしたい基盤担当者。
- エージェントに安全に企業データへアクセスさせ、状態を永続化したいチーム。
