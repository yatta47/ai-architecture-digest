---
type: guidance
title: 共有Kubernetesの推論基盤でRBACが見られないモデル利用をKyvernoで統制
title_original: Policy-as-code for multi-tenant AI inference with Kyverno and the Gateway API
industry: cross-industry
cloud: []
patterns:
- policy-as-code
- llm-gateway
- guardrails
components:
- Kubernetes
- Gateway API Inference Extension
- InferencePool
- Kyverno
- CEL
- NGINX Gateway Fabric
- ValidatingAdmissionPolicy
outcome:
  type: risk-compliance
source_id: cncf-blog
source_name: CNCF Blog
source_url: https://www.cncf.io/blog/2026/12/28/policy-as-code-for-multi-tenant-ai-inference-with-kyverno-and-the-gateway-api/
published_at: '2026-12-28'
---

## 概要

複数チームが共有するKubernetesの推論基盤では、RBACだけではルートがどのモデルにトラフィックを送るかを制御できない。Gateway API Inference Extensionの構成に対し、CELで書いたKyvernoポリシーをアドミッション時に適用して、未承認のモデル共有や利用を防ぐ方法をシナリオ形式で示している。

## 設計のポイント

- RBACは「誰がどの種類のオブジェクトを操作できるか」に使い、フィールドの中身に依存する制約はアドミッションポリシーで補う。
- チームごとの利用可能モデルはプラットフォームチームだけが編集できるConfigMapに置き、ルートのバックエンドと照合する。
- 参照を伴わない単純なCELルールはネイティブのValidatingAdmissionPolicyに自動生成し、Kyverno停止時にも強制されるようにする。
- ルート作成などのセルフサービスは残し、InferencePoolの共有のようなリスクのある操作だけをプラットフォームチームに限定する。

## 使いどころ

- 高価なGPUや機密データで学習したモデルを、複数チームで共有クラスタに載せるプラットフォームチーム。
- チームのセルフサービスを保ちつつ、モデル利用の承認ルールを自動で強制したい組織。
