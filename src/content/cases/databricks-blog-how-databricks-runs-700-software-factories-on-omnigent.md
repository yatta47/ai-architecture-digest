---
type: case
title: Databricksが700超の「ソフトウェアファクトリー」をOmnigentで運用
title_original: How Databricks runs 700+ software factories on Omnigent
company: Databricks
industry: cross-industry
cloud: []
patterns:
- multi-agent-orchestration
- ai-agent
- human-in-the-loop
- ci-cd
components:
- Omnigent
- Claude Code
- Codex
- Jira
- Slack
- PagerDuty
outcome:
  type: productivity
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/how-databricks-runs-700-software-factories-omnigent
published_at: '2026-12-17'
---

## 概要

仕事の発見、実行、検証、人の承認、改善までを自動で回すエージェント基盤を社内で700以上構築し、先月46,000件のPRをマージした事例。性能改善、移行、オンコール、サポート対応などに適用している。

## 設計のポイント

- 手順をワークフローとして固定し、エージェントが検証を飛ばせないようにする。
- 仕事の性質に応じてオーケストレーター型、並列競争型、常駐スペシャリスト型を使い分ける。
- 各ワーカーはサンドボックスやworktreeで隔離し、出荷の判断は人が承認する。
- ハーネスをまたぐ記憶に学びを書き戻し、次のタスクの前に読み込む。

## 使いどころ

- 移行やアラート対応など繰り返し発生する開発業務を自動化したい組織に向く。
- 複数のコーディングエージェントを併用する基盤チームの設計に参考になる。
