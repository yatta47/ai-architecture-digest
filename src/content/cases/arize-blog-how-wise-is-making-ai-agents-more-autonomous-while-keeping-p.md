---
type: case
title: 顧客が一度承認した「仕事」を決済側で強制するWiseの支払いエージェント
title_original: How Wise is making AI agents more autonomous while keeping payments secure
company: Wise
industry: financial-services
cloud: []
patterns:
- ai-agent
- human-in-the-loop
- guardrails
- defense-in-depth
components:
- Arize
- Kubernetes
outcome:
  type: risk-compliance
source_id: arize-blog
source_name: Arize Blog
source_url: https://arize.com/blog/wise-autonomous-ai-agents-payments-security/
published_at: '2026-12-16'
---

## 概要

Wiseは操作ごとの承認ではなく支払いジョブ全体を顧客が一度承認し、その合意を信頼できる決済サービス側で強制する設計を開発している。エージェントがプロンプトインジェクションに騙されても、承認内容は変えられない。

## 設計のポイント

- 承認対象を人が読める版と機械検証できる版の合意として固定し、決済サービスが各取引を照合する。
- 権限は承認済みジョブ・社内ポリシー・ユーザー自身のアクセス権の積集合としてコードで決め、モデルに解釈させない。
- 支払い状態を保持して再起動後の二重送金を防ぎ、条件が変われば再承認を求める。

## 使いどころ

- 送金や発注など金銭が動くエージェントを設計する金融事業者。
- 承認疲れを減らしつつ認可と監査の根拠を残したいチーム。
