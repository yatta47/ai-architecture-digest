---
type: announcement
title: 'Ignite 2026: ソブリン環境と工場現場でAIを動かすAzure Local拡張'
title_original: 'From sovereign datacenters to the factory floor: Azure on your terms at Microsoft Ignite 2026'
company: Microsoft
industry: manufacturing
cloud:
- azure
- on-prem
patterns:
- confidential-computing
- ai-agent
- rag
components:
- Foundry Local
- Azure Local
- Agentic Retrieval
- Agent Service
- Confidential VM
outcome:
  type: risk-compliance
source_id: azure-blog
source_name: Azure Blog
source_url: https://azure.microsoft.com/en-us/blog/from-sovereign-datacenters-to-the-factory-floor-azure-on-your-terms-at-microsoft-ignite-2026/
published_at: '2026-12-02'
---

## 概要

Azure Local上でFoundry Localが一般提供となり、切断環境でもAIモデルをデータの近くで実行できる。ローカルでのAgentic RetrievalやAgent Service、AMD SEV-SNPの機密VMも発表された。

## 設計のポイント

- データがある場所にAIモデルとエージェントを置き、主権や可用性の要件を満たす。
- ローカルでの取り込み、索引、検索によりエンタープライズ知識を活用する。
- 機密VMでハードウェアによる保護を加える。

## 使いどころ

- 規制産業や政府で機微なデータを外に出さずAIを使いたい場面。
- 接続が限られる工場やエネルギー設備でAIを運用するとき。
