---
type: case
title: ランタイム脅威アラートから検証済みMRを作るFalco×Kyverno×AIエージェント
title_original: 'From runtime alert to merge request: an AI agent that mitigates Kubernetes threats with Falco and Kyverno'
company: Software Mind
industry: cross-industry
cloud:
- azure
patterns:
- ai-agent
- human-in-the-loop
- policy-as-code
- root-cause-analysis
components:
- Falco
- Falcosidekick
- Kyverno
- Kubernetes
- FastAPI
- LangGraph
- Azure OpenAI
- PostgreSQL
- GitLab
outcome:
  type: speed
source_id: cncf-blog
source_name: CNCF Blog
source_url: https://www.cncf.io/blog/2026/11/30/from-runtime-alert-to-merge-request-an-ai-agent-that-mitigates-kubernetes-threats-with-falco-and-kyverno/
published_at: '2026-11-30'
---

## 概要

Falcoの検知をLangGraphのエージェントがKubernetesの文脈で評価し、Kyvernoポリシーと堅牢化マニフェストを起案してGitLabのマージリクエストにする構成。AIが提案し、決定的なコードが検証し、人が承認する。

## 設計のポイント

- エージェントのサービスアカウントは読み取り専用にし、変更は必ずGit・人の承認・CIを経由させる。
- 各判断の担当を、誤った場合のコストと自動検証の可否でコード・AI・人に割り振る。
- 提案は人に見せる前にKyverno CLIで実クラスタに対して検証する。
- Pod単体の修正で終わらせず、受付制御ポリシーにして同じ設定の再デプロイを防ぐ。

## 使いどころ

- アラート疲れとMTTRに悩むDevSecOpsチーム。
- GitOps運用を崩さずにAIの対応支援を入れたい、NIS2やDORAで記録が必要な組織。
