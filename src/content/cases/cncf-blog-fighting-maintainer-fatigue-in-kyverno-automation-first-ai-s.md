---
type: case
title: 自動化を先、AIを後に据えOpenShellで隔離したKyvernoのメンテナ支援
title_original: 'Fighting maintainer fatigue in Kyverno: automation first, AI second, and an OpenShell sandbox around it all'
company: Kyverno
industry: cross-industry
cloud: []
patterns:
- ai-agent
- ci-cd
- defense-in-depth
- context-engineering
components:
- CodeRabbit
- GitHub Copilot
- GitHub Actions
- GitHub Agentic Workflows
- Hermes
- OpenShell
- AGENTS.md
outcome:
  type: productivity
source_id: cncf-blog
source_name: CNCF Blog
source_url: https://www.cncf.io/blog/2026/12/23/fighting-maintainer-fatigue-in-kyverno-automation-first-ai-second-and-an-openshell-sandbox-around-it-all/
published_at: '2026-12-23'
---

## 概要

CNCFのKyvernoが、PR・Issueの急増に対しAIレビュー、決定的なCI自動化、サンドボックス内のアシスタントという3層で対応した。状態判定はAIなしで自動化し、エージェントには事前計算した文脈と最小限の権限だけを与える。

## 設計のポイント

- ラベル付けや催促などの定型処理はモデルもシークレットも使わないGitHub Actionsで行う。
- 決定的なジョブが関連情報を先に収集し、エージェントはシェルなし・読み取り専用で分類だけを担う。
- 公開IssueやPRを読むエージェントはプロンプトインジェクションを前提に、ポリシー適用プロキシを持つサンドボックスで隔離する。

## 使いどころ

- PRとIssueの滞留に悩むOSSメンテナや開発チーム。
- 外部入力を読むエージェントを開発者端末で安全に動かしたい場合。
