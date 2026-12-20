---
type: announcement
title: 機密コンピューティングと構成証明で検証可能にするソブリンAI基盤
title_original: 'Sovereignty you can verify: How Microsoft and Intel® build trust into every layer'
company: Microsoft
industry: cross-industry
cloud:
- azure
- on-prem
patterns:
- confidential-computing
- defense-in-depth
components:
- Microsoft Sovereign Cloud
- Azure Local
- Intel Xeon 6
- Intel TDX
- Intel AMX
- Azure Confidential VMs
- Azure Kubernetes Service
- Foundry Local
outcome:
  type: risk-compliance
source_id: azure-blog
source_name: Azure Blog
source_url: https://azure.microsoft.com/en-us/blog/sovereignty-you-can-verify-how-microsoft-and-intel-build-trust-into-every-layer/
published_at: '2026-12-16'
---

## 概要

MicrosoftとIntelが、パブリッククラウドから切断環境までのソブリン要件に、シリコンレベルのセキュリティと構成証明で応える取り組みを紹介する記事。Intel TDXによる機密VMや機密AKSノード、Azure Local上で動くFoundry Localにより、機微データに近い場所でAIを実行できる。

## 設計のポイント

- ワークロードごとの要件に応じてパブリック・プライベート・パートナーの配置先を選びつつ、ガバナンスと運用は一貫させる。
- 契約上の保証に頼らず、TEEで使用中データを保護し、構成証明で検証してから機微データや暗号鍵を解放する。
- 接続断や低遅延が求められる現場では、モデルをデータの近くで動かすローカル推論を選ぶ。

## 使いどころ

- 政府・重要インフラ・規制業種で、独自モデルや規制対象データを扱うAI基盤を設計する場面。
- 工場や病院など、接続性や機密性の制約でクラウドに出せないデータにAIを適用したい場面。
