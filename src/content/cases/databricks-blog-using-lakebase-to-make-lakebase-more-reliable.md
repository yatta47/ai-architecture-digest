---
type: case
title: 可用性低下をエージェントが自動調査し修正PRを出す信頼性ファクトリー
title_original: Using Lakebase to make Lakebase more reliable
company: Databricks
industry: cross-industry
cloud:
- multi-cloud
patterns:
- multi-agent-orchestration
- root-cause-analysis
- human-in-the-loop
- ai-agent
components:
- Lakebase Postgres
- Neon
- Databricks Apps
- Lakehouse
outcome:
  type: reliability
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/using-lakebase-make-lakebase-more-reliable
published_at: '2026-12-18'
---

## 概要

Databricksは本番テレメトリから可用性の低下を1時間ごとに検出し、エージェントが原因調査と相互検証を行って修正PRを作る仕組み（SLAyer）を構築した。調査の状態はPostgresに永続化し、PRの承認は必ずエンジニアが行う。

## 設計のポイント

- エージェントの状態はDBに永続化し、セッションが落ちても次の段階が引き継げるようにする。
- 予算や書き込み検証などのルールはコード（CLI）が持ち、エージェントには範囲を限った推論だけを任せる。
- 原因を別のエージェントに反証させ、繰り返し確認された原因はコードで判定できるシグネチャに昇格させる。

## 使いどころ

- ページングに至らない小さな可用性低下の調査に追われるSREチーム。
- 長時間動くエージェント群を再開可能かつ監査可能に運用したい場面。
