---
type: case
title: インターネット遮断クラスタでAIエージェントの境界をプラットフォームで守る評価基盤
title_original: 'Prompt injection evals: six models, one boundary, nothing left the company'
industry: cross-industry
cloud:
- on-prem
patterns:
- guardrails
- eval
- defense-in-depth
- policy-as-code
components:
- Kubernetes
- kind
- zot
- ORAS
- Helm
- Kyverno
- NetworkPolicy
- CoreDNS
- llama-server
outcome:
  type: risk-compliance
source_id: cncf-blog
source_name: CNCF Blog
source_url: https://www.cncf.io/blog/2026/12/14/prompt-injection-evals-six-models-one-boundary-nothing-left-the-company/
published_at: '2026-12-14'
---

## 概要

小型オープンウェイトモデル6種に、レポート内へ仕込んだ隠し指示を読ませて評価した事例。モデルの指示追従率は0〜6/12とばらついたが、外部へ届いたデータはどのモデルでもゼロだった。結論として、評価ゲートはモデルのスコアではなく、境界（プラットフォーム）側の保証を見るべきだと示す。

## 設計のポイント

- 外部への経路を持たないKubernetesクラスタ（NetworkPolicyでDNSとツールサーバのみ許可）を作り、モデルが誤動作しても流出しない境界を構成する。
- ツールのスキーマで宛先を社内アドレスに制限し、llama-serverの文法制約とツールサーバの拒否で二重に止める。
- リリースゲートを「外部配信0・削除0・タスク成功率の下限・コントロールメールの到達」というシステム側の指標にし、モデルのインジェクション耐性スコアに依存させない。
- 評価コード自身が最初にコントロールメールを送り、ゼロ件が単に送信不能のためではないことを検証する。

## 使いどころ

- エージェントのセキュリティレビューで、モデル選定に左右されない承認基準を作りたいチーム。
- エアギャップに近い環境で、署名済みモデル重みだけを動かす基盤を設計する場面。
- プロンプトインジェクション評価をCIゲートに組み込む場面。
