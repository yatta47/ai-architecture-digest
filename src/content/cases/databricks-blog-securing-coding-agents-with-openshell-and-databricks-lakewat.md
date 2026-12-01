---
type: guidance
title: コーディングエージェントをサンドボックス・データ権限・検知の三層で守る参照構成
title_original: Securing coding agents with OpenShell and Databricks Lakewatch
company: Databricks
industry: cross-industry
cloud: []
patterns:
- ai-agent
- defense-in-depth
- guardrails
- llm-gateway
components:
- OpenShell
- Unity Catalog
- Unity AI Gateway
- Databricks Lakewatch
- Genie
- Databricks AI/BI
outcome:
  type: risk-compliance
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/securing-coding-agents-with-openshell-and-databricks-lakewatch
published_at: '2026-12-01'
---

## 概要

ローカルのコーディングエージェントをOpenShellで隔離し、データアクセスはUnity Catalogの権限で、モデル呼び出しはAI Gatewayの記録で追跡する参照ワークフロー。各層の拒否イベントをLakewatchに集約し、プロンプトインジェクションによる一連の挙動を検知・調査する。

## 設計のポイント

- 実行環境の制御とデータ側の権限を別々の強制点にして、片方をすり抜けても他方で止める。
- モデルへの全プロンプトと応答をゲートウェイで記録し、注入された指示の最初の証拠にする。
- 単発の拒否ではなく、短時間に連続する拒否の組み合わせを攻撃経路として検知する。
- アラートに担当者・サンドボックス・時系列の根拠とランブックを付けて調査を始められるようにする。

## 使いどころ

- 社内データに触れるコーディングエージェントの導入を安全に進めたいセキュリティ部門。
- エージェントの挙動を監査・インシデント対応できる形で残したい基盤チーム。
