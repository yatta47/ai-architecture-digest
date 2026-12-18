---
type: case
title: Lakebase Postgresの書き込みを止めずにPaxos構成員を入れ替える仕組み
title_original: How we swap the Paxos quorum behind every Lakebase Postgres commit
ai_relevant: false
company: Databricks
industry: cross-industry
cloud: []
patterns: []
components: []
outcome:
  type: reliability
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/how-we-swap-paxos-quorum-behind-every-lakebase-postgres-commit
published_at: '2026-12-17'
---

## 概要

Lakebase PostgresはWALを3つのAZのsafekeeperに書き、故障や保守時はjoint consensusとバージョン付きメンバーシップで構成員を入れ替える。移行は外部のStorage Controllerが主導し、DBの再起動やゼロスケール中のDBの起動を伴わない。
